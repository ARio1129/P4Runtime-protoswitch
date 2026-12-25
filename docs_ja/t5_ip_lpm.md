# Tutorial 5: LPMによる宛先IPv4アドレスの転送

Tutorial 4では、宛先IPv4アドレスの完全一致（exact match）によって出力ポートを決定した。本チュートリアルでは、同じ宛先IPv4アドレスを検索キーとし、最長プレフィックス一致（Longest Prefix Match：LPM）による転送を実行する。

## 目的

IPv4アドレスのプレフィックス長に基づくテーブル検索を行い、次の2点を確認する。

1. 1つのLPMエントリが、複数の宛先IPv4アドレスに一致すること。
2. 宛先IPv4アドレスが属するプレフィックスに応じて、異なる出力ポートが選択されること。

## システム構成

次の関係図に本実験のネットワーク構成を示す。s1はP4スイッチ（BMv2）、s2～s4はL2スイッチとして動作する。P4Runtime Shellは、gRPC通信を介してs1の転送テーブルにエントリを登録する。

![図1：Tutorial 5のシステム構成](media/tutorial_5_システム構成図.png)

図1：P4スイッチs1、3台のL2スイッチ、および12台のホストの接続関係。実線はデータ転送用リンク、点線はP4Runtimeによる制御通信を表す。

## LPMの概要

LPM（Longest Prefix Match：最長プレフィックス一致）とは、宛先IPアドレスと転送テーブルに登録されたネットワークプレフィックスを比較し、一致するエントリのうちプレフィックス長が最も長いものを選択する方式である。本実験では、複数のエントリが同じ宛先に一致する場合は扱わず、1つの`/30`エントリによって複数の宛先を転送する動作を確認する。

Tutorial 4で使用したexact matchは、宛先IPv4アドレスが登録されたアドレスと完全に一致する場合にエントリを選択する。一方、LPMでは、共通するネットワークプレフィックスを持つ複数のIPアドレスに対して、1つのエントリで同じ転送ルールを適用できる。

### プレフィックス長と一致範囲

IPv4アドレスは32ビットで構成される。LPMでは、プレフィックス長を用いて、IPアドレスの先頭から何ビットを比較するかを指定する。プレフィックス長を30ビットとした場合、先頭30ビットが比較対象となり、残りの2ビットは比較対象とならない。

例えば、転送テーブルに次のエントリを登録した場合を考える。

```text
10.0.0.4/30 → port2
```

`10.0.0.4/30`の末尾にある`/30`は、プレフィックス長が30ビットであることを表す。比較しない部分はワイルドカードとして扱われ、末尾2ビットが`00`、`01`、`10`、`11`のいずれであっても一致する。

| 項目 | 値 |
| --- | --- |
| ネットワークプレフィックス | `10.0.0.4/30` |
| サブネットマスク | `255.255.255.252` |
| 比較対象 | 先頭30ビット |
| 比較対象外（ワイルドカード） | 末尾2ビット |

`10.0.0.4/30`では、IPv4アドレスの先頭30ビットを比較し、最後の2ビットは比較しない。そのため、最後の2ビットだけが異なる`10.0.0.4`から`10.0.0.7`までの4つのIPアドレスが、同じエントリに一致する。

| 宛先IPv4アドレス | 最後の8ビット | `10.0.0.4/30`との一致 |
| --- | --- | --- |
| `10.0.0.4` | `00000100` | 一致 |
| `10.0.0.5` | `00000101` | 一致 |
| `10.0.0.6` | `00000110` | 一致 |
| `10.0.0.7` | `00000111` | 一致 |

したがって、4つの宛先IPv4アドレスは1つの`/30`エントリに一致する。

## 実験環境

Mininet上に1台のP4スイッチ（`s1`）、3台のL2スイッチ（`s2`～`s4`）、12台のホスト（`h1`～`h12`）を配置する。各ホストには、`10.0.0.1`から`10.0.0.12`までのIPv4アドレスを割り当てる。

P4スイッチs1のLPM転送テーブルには、プレフィックス長30ビットのエントリを登録し、宛先IPv4アドレスに基づいて出力ポートを決定する。

s2～s4は、Linuxカーネルのブリッジ機能で動作するMACアドレス学習型のL2スイッチである。s1はLPMで出力ポートを選択し、接続先のL2スイッチが宛先MACアドレスに基づいて各ホストへEthernetフレームを転送する。h12のみs1に直接接続する。

### トポロジーファイル（`custom_topo.py`）

`custom_topo.py`では、L2スイッチの動作と、スイッチ・ホスト間の接続関係を定義する。以下は理解に必要な部分を抜粋したものであり、ホストh2～h11の追加処理などは省略している。実験時には省略のない`custom_topo.py`を使用する。

**プログラム｜トポロジーファイルの主要部分（抜粋）**

```python
from mininet.node import Switch
from mininet.topo import Topo

class LearningBridge(Switch):
    def start(self, controllers):
        self.cmd('ip link add name %s type bridge' % self.name)
        for intf in self.intfList():
            self.cmd('ip link set dev %s master %s' % (intf.name, self.name))
            self.cmd('ip link set dev %s up' % intf.name)
        self.cmd('ip link set dev %s up' % self.name)

    def stop(self, deleteIntfs=True):
        self.cmd('ip link del dev %s' % self.name)
        super().stop(deleteIntfs=deleteIntfs)

class LpmL2Topo(Topo):
    def build(self):
        # スイッチの追加
        s1 = self.addSwitch('s1')
        s2 = self.addSwitch('s2', cls=LearningBridge)
        s3 = self.addSwitch('s3', cls=LearningBridge)
        s4 = self.addSwitch('s4', cls=LearningBridge)

        # スイッチ間の接続
        self.addLink(s1, s2, port1=1, port2=1)
        self.addLink(s1, s3, port1=2, port2=1)
        self.addLink(s1, s4, port1=3, port2=1)

        # ホストの追加と接続（一例）
        h1 = self.addHost('h1', ip='10.0.0.1')
        self.addLink(h1, s2, port1=0, port2=2)

        # h2～h11の追加と接続は省略
        h12 = self.addHost('h12', ip='10.0.0.12')
        self.addLink(h12, s1, port1=0, port2=4)

topos = {'lpm_l2': lambda: LpmL2Topo()}
```

`LearningBridge`は、Mininetの`Switch`クラスを継承して定義したL2スイッチ用のクラスである。`start()`ではLinuxブリッジを作成し、`intfList()`で取得した各インターフェースをブリッジに登録・有効化する。MACアドレス学習はLinuxブリッジが行い、`stop()`では作成したブリッジを削除する。

次に、`LpmL2Topo`はMininetが提供する`Topo`クラスを継承したネットワーク構成用のクラスである。`build()`内で`addSwitch()`を使用してスイッチを追加する。s2～s4には`cls=LearningBridge`を指定し、先に定義したL2スイッチの動作を使用する。

続いて、`addLink()`でスイッチ間の接続先とポート番号を指定し、`addHost()`と`addLink()`で各ホストを追加・接続する。抜粋ではh1とh12を例示しているが、実際のファイルには残りのホストも定義されている。各ホストの接続関係は後述の表に示す。

最後の`topos`は、`lpm_l2`という名前で`LpmL2Topo`を登録するための辞書である。Mininetの起動時に`--topo lpm_l2`を指定すると、この構成が使用される。

### P4スイッチとL2スイッチの接続

| P4スイッチのポート | 接続先インターフェース | 接続先 | ホスト |
| --- | --- | --- | --- |
| `s1-eth1`（port1） | `s2-eth1` | L2スイッチs2 | h1～h3 |
| `s1-eth2`（port2） | `s3-eth1` | L2スイッチs3 | h4～h7 |
| `s1-eth3`（port3） | `s4-eth1` | L2スイッチs4 | h8～h11 |
| `s1-eth4`（port4） | `h12-eth0` | h12 | h12 |

### ホストとL2スイッチの接続

| ホスト | IPv4アドレス | 接続するスイッチ | スイッチ側インターフェース |
| --- | --- | --- | --- |
| h1 | `10.0.0.1` | s2 | `s2-eth2` |
| h2 | `10.0.0.2` | s2 | `s2-eth3` |
| h3 | `10.0.0.3` | s2 | `s2-eth4` |
| h4 | `10.0.0.4` | s3 | `s3-eth2` |
| h5 | `10.0.0.5` | s3 | `s3-eth3` |
| h6 | `10.0.0.6` | s3 | `s3-eth4` |
| h7 | `10.0.0.7` | s3 | `s3-eth5` |
| h8 | `10.0.0.8` | s4 | `s4-eth2` |
| h9 | `10.0.0.9` | s4 | `s4-eth3` |
| h10 | `10.0.0.10` | s4 | `s4-eth4` |
| h11 | `10.0.0.11` | s4 | `s4-eth5` |
| h12 | `10.0.0.12` | s1 | `s1-eth4` |

## 使用するP4プログラムとファイル

本実験では、受信ポートと出力ポートが一致する場合の転送を防止する処理を追加した`proto05.p4`と、そのコンパイル済みファイルを使用する。実験手順ではP4プログラムの編集やコンパイルは行わない。`ipv4_table`のマッチタイプは既に`lpm`に設定されている。

```p4
table ipv4_table {
    key = {
        hdr.ipv4.dstAddr : lpm;
    }
    actions = {
        forward;
        drop;
    }
    size = 1024;
    default_action = drop();
}
```

**プログラム｜転送アクション（`forward`）**

```p4
action forward(egressSpec_t port) {
    if (standard_metadata.ingress_port == port) {
        mark_to_drop(standard_metadata);
    } else {
        standard_metadata.egress_spec = port;
    }
}
```

`forward`アクションでは、テーブルエントリで指定された出力ポートと、パケットを受信したポートを比較する。

`standard_metadata.ingress_port`はパケットの受信ポート、`port`はテーブルエントリで指定された出力ポートを表す。両者が一致する場合は`mark_to_drop()`によってパケットを破棄し、一致しない場合は`standard_metadata.egress_spec`に出力ポートを設定して転送する。

L2スイッチが宛先MACアドレスを未学習の場合、フレームを受信ポート以外へフラッディングするため、同じL2スイッチ内のホスト宛てのフレームもs1に届くことがある。ここでs1が受信ポートと同じポートへフレームを送り返すと、L2スイッチがそのフレームの送信元MACアドレスをs1側のポートに誤学習し、後続の通信が失敗するおそれがある。この折り返しを防ぐために、受信ポートと出力ポートが一致する場合の破棄処理を追加した。

| ファイル | 用途 |
| --- | --- |
| `custom_topo.py` | s1～s4とh1～h12の接続関係、L2ブリッジの動作を定義 |
| `proto05.p4` | 宛先IPv4アドレスをLPMで照合するP4ソース |
| `proto05.json` | P4スイッチs1に読み込むBMv2用コンパイル結果 |
| `p4info.txtpb` | P4Runtime Shellが参照するテーブル・アクション定義 |
| `proto05.p4i` | プリプロセッサの展開結果（実験時は読み込まない） |

## 実験手順

### STEP 01 実験ファイルを確認する

`proto05`ディレクトリに必要なファイルが格納されていることを確認する。以下のコマンドではファイルの存在を確認するだけで、P4プログラムを編集・コンパイルしない。

```console
$ ls -1 custom_topo.py proto05.p4 proto05.json proto05.p4i p4info.txtpb
custom_topo.py
p4info.txtpb
proto05.json
proto05.p4
proto05.p4i
```

### STEP 02 MininetとP4Runtime Shellを起動する

`proto05`ディレクトリを作業ディレクトリとして、Macのターミナルで以下を実行する。

**コマンド｜Mininetの起動（ターミナル1）**

```bash
docker run --name p4mn-lpm-l2 --privileged --rm -it \
  --platform linux/amd64 \
  -p 50001:50001 \
  -v "$PWD:/work:ro" \
  -e IPV6=false \
  yutakayasuda/p4mn \
  --custom /work/custom_topo.py \
  --topo lpm_l2 --mac --arp
```

`--custom`で`custom_topo.py`を読み込み、`--topo lpm_l2`で新しいネットワーク構成を指定する。`--arp`はホストのARPエントリを事前登録するために使用する。

**コマンドと出力例｜ネットワーク構成の確認**

```console
mininet> net
...
h5 h5-eth0:s3-eth3
h10 h10-eth0:s4-eth4
...
s1 lo: s1-eth1:s2-eth1 s1-eth2:s3-eth1 s1-eth3:s4-eth1 s1-eth4:h12-eth0
...
```

出力例では、h5がL2スイッチs3のポート3に、h10がL2スイッチs4のポート4に接続されていることを示している。

同様に、ほかのホストについても接続関係を確認する。具体的には、h1～h3がs2、h4～h7がs3、h8～h11がs4に接続され、h12がP4スイッチs1に直接接続されていることを確認する。また、s2～s4がそれぞれs1のポート1～3に接続されていることを確認する。

次に、別のMacのターミナルで、`proto05`ディレクトリを作業ディレクトリとしてP4Runtime Shellを起動する。

**コマンド｜P4Runtime Shellの起動（ターミナル2）**

```bash
docker run --rm -ti --platform linux/amd64 \
  -v "$(pwd):/proto05:ro" \
  p4lang/p4runtime-sh \
  --grpc-addr host.docker.internal:50001 \
  --device-id 1 --election-id 0,1 \
  --config /proto05/p4info.txtpb,/proto05/proto05.json
```

P4Runtime Shellで転送テーブルの定義を確認する。

**コマンドと出力例｜転送テーブルの定義**

```console
P4Runtime sh >>> tables["MyIngress.ipv4_table"]
preamble {
  name: "MyIngress.ipv4_table"
  ...
}
match_fields {
  name: "hdr.ipv4.dstAddr"
  bitwidth: 32
  match_type: LPM
  ...
}
```

検索キーが`hdr.ipv4.dstAddr`、マッチタイプが`LPM`であることを確認する。

### STEP 03 LPM転送エントリを登録する

s1のport1～port4には、それぞれ異なる接続先があるため、次の4件をP4Runtime Shellから登録する。

| ネットワークプレフィックス | Mininet上の該当ホスト | s1の出力ポート | 接続先 |
| --- | --- | --- | --- |
| `10.0.0.0/30` | h1～h3 | port1 | L2スイッチs2 |
| `10.0.0.4/30` | h4～h7 | port2 | L2スイッチs3 |
| `10.0.0.8/30` | h8～h11 | port3 | L2スイッチs4 |
| `10.0.0.12/30` | h12 | port4 | h12 |

最初に、`10.0.0.0/30`に一致するパケットをP4スイッチs1のポート1へ転送するエントリを登録する。

**コマンド｜転送エントリの登録（P4Runtime Shell）**

```python
te = table_entry["MyIngress.ipv4_table"](action="MyIngress.forward")
te.match["hdr.ipv4.dstAddr"] = "10.0.0.0/30"
te.action.set(port="1")
te.insert()
```

続いて、同様の手順で残りの3件のエントリを登録する。登録するネットワークプレフィックスと出力ポートを以下に示す。

| ネットワークプレフィックス | 出力ポート |
| --- | --- |
| `10.0.0.4/30` | 2 |
| `10.0.0.8/30` | 3 |
| `10.0.0.12/30` | 4 |

**コマンドと出力例｜登録した転送エントリの確認**

```console
P4Runtime sh >>> table_entry["MyIngress.ipv4_table"].read(lambda e: print(e))
table_id: 50177836 ("MyIngress.ipv4_table")
match {
  field_id: 1 ("hdr.ipv4.dstAddr")
  lpm {
    value: "\\x0a\\x00\\x00\\x00"
    prefix_len: 30
  }
}
action {
  action {
    action_id: 29683729 ("MyIngress.forward")
    params {
      param_id: 1 ("port")
      value: "\\x01"
    }
  }
}

（以下、残り3件の出力は省略）
```

出力例では、`10.0.0.0/30`のエントリが登録され、出力ポートが1に設定されていることを確認できる。同様に、残りの3件についてもプレフィックス長が30ビットであり、出力ポートがそれぞれ2、3、4に設定されていることを確認する。

### STEP 04 L2スイッチを経由した転送を確認する

h1とh5は異なるL2スイッチに接続されている。h1からh5への要求パケットは**h1 → s2 → s1 → s3 → h5**の経路で転送され、応答パケットは**h5 → s3 → s1 → s2 → h1**の経路で戻る。s1では、要求パケットの宛先`10.0.0.5`が`10.0.0.4/30`に一致するためport2を選択し、応答パケットの宛先`10.0.0.1`には`10.0.0.0/30 → port1`を適用する。

この通信を確認するため、Mininetのターミナルでh1からh5（`10.0.0.5`）へpingを実行する。

**コマンドと出力例｜h1からh5への通信**

```console
mininet> h1 ping -c 3 h5
PING h5 (10.0.0.5) 56(84) bytes of data.
64 bytes from h5 (10.0.0.5): icmp_seq=1 ttl=64 time=0.214 ms
64 bytes from h5 (10.0.0.5): icmp_seq=2 ttl=64 time=0.112 ms
64 bytes from h5 (10.0.0.5): icmp_seq=3 ttl=64 time=0.108 ms

--- h5 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

出力例の`3 packets transmitted, 3 received, 0% packet loss`は、送信した3個のICMP Echo Requestに対して3個の応答を受信し、通信が成功したことを示す。応答時間は実行環境によって異なる。

**宛先MACアドレスが未学習の場合**

最初の通信で、L2スイッチが宛先MACアドレスと出力ポートの対応をまだ学習していない場合を考える。h1から送信されたフレームはL2スイッチs2を経由してP4スイッチs1へ届く。s1では宛先IPv4アドレス`10.0.0.5`が`10.0.0.4/30`に一致するため、port2からL2スイッチs3へ転送される。s3がh5のMACアドレスを未学習の場合、受信ポート（`s3-eth1`）以外のポートへフレームをフラッディングする。このためh4～h7にフレームが届くが、宛先MACアドレスが一致するh5が受信して応答する。

L2スイッチは、受信したフレームの**送信元MACアドレス**と受信ポートの対応を学習する。例えば、h5からの応答フレームを`s3-eth3`で受信したs3は、h5のMACアドレスが`s3-eth3`に接続されていることを学習する。

なお、同じL2スイッチ内のホスト間でも、宛先MACアドレスが未学習の場合はフラッディングによりs1へフレームが届くことがある。s1が受信ポートからそのまま送り返すと、L2スイッチが送信元MACアドレスをs1側のポートに誤学習し、後続の通信が失敗する原因となる。そのため、前述の「使用するP4プログラムとファイル」で示した`forward`アクションに、受信ポートと出力ポートが同じ場合は`mark_to_drop()`で破棄する処理を追加している。この動作はSTEP 05のh1→h2の通信でも説明する。

**宛先MACアドレスが学習済みの場合**

その後、s3がh5のMACアドレスと`s3-eth3`の対応を学習済みであれば、h5宛てのフレームを`s3-eth3`から転送する。L2スイッチs2も必要なMACアドレスを学習すると、h5宛てのフレームをs1側のポートへ転送できる。P4スイッチs1でのLPMによる転送先は学習前後で変わらず、`10.0.0.4/30 → port2`である。応答パケットは`10.0.0.0/30 → port1`に従ってh1側へ戻る。

なお、`ping`の出力だけではL2スイッチの学習状態は直接確認できない。上記は、通信開始時に宛先MACアドレスが未学習である場合と、応答によって学習した後の転送動作を説明したものである。


### STEP 05 同じL2スイッチに接続されたホスト間の通信を確認する

h1とh2は、どちらもL2スイッチs2に接続されている。STEP 04のh1からh5への通信と比較するため、Mininetのターミナルでh1からh2（`10.0.0.2`）へpingを実行する。

**コマンドと出力例｜h1からh2への通信**

```console
mininet> h1 ping -c 3 h2
PING h2 (10.0.0.2) 56(84) bytes of data.
64 bytes from h2 (10.0.0.2): icmp_seq=1 ttl=64 time=0.192 ms
64 bytes from h2 (10.0.0.2): icmp_seq=2 ttl=64 time=0.098 ms
64 bytes from h2 (10.0.0.2): icmp_seq=3 ttl=64 time=0.095 ms

--- h2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

この出力例では、h1から送信した3個のICMP Echo Requestに対して、h2から3個の応答を受信している。応答時間や実際の出力は実行環境によって異なる。
なお、`ping`の出力だけではMACアドレスの学習状態や実際に通過したポートは確認できない。下記は、s2が宛先MACアドレスを未学習の場合と学習済みの場合の転送動作を説明したものである。

**宛先MACアドレスが未学習の場合**

通信開始時に、s2がh2のMACアドレスと接続ポートの対応をまだ学習していない場合を考える。h1から送信されたフレームを`s2-eth2`で受信したs2は、宛先MACアドレスの転送先が分からないため、受信ポート以外へフレームをフラッディングする。このため、h2だけでなくh3やP4スイッチs1側にもフレームが送られる。

s1に届いたフレームは、宛先IPv4アドレス`10.0.0.2`が`10.0.0.0/30`のエントリに一致するため、出力ポートとしてport1が選択される。しかし、パケットの受信ポートもport1であるため、`forward`アクションの条件に従って破棄される。

これにより、s1からs2への不要な返送が防止される。h2から応答が返ると、s2は送信元MACアドレスをもとに、h2が`s2-eth3`に接続されていることを学習する。

**宛先MACアドレスが学習済みの場合**

s2がh2のMACアドレスと`s2-eth3`の対応を学習した後は、h1からh2へのフレームを`s2-eth3`へ直接転送できる。この場合、通信経路は**h1 → s2 → h2**となり、P4スイッチs1を経由しない。h2からh1への応答も、s2がh1のMACアドレスを学習済みであれば、s2内で転送される。

一方、STEP 04のh1からh5への通信は異なるL2スイッチ間の通信であるため、**h1 → s2 → s1 → s3 → h5**の経路となり、s1のLPM転送テーブルを使用する。

## 実験結果の整理

| 検証時点 | 送信元 → 宛先 | s1で選択されるエントリ | s1の出力ポート | 期待される結果 |
| --- | --- | --- | --- | --- |
| `/30`を4件登録後 | h1 → h5 | `10.0.0.4/30` | port2（s3） | 成功 |
| `/30`を4件登録後 | h1 → h6 | `10.0.0.4/30` | port2（s3） | 成功 |
| `/30`を4件登録後 | h1 → h10 | `10.0.0.8/30` | port3（s4） | 成功 |
| `/30`を4件登録後 | h1 → h12 | `10.0.0.12/30` | port4（h12） | 成功 |

この構成では、s1のLPMテーブルはプレフィックスに対応する下位ネットワークへの出力先を選択し、s2～s4はMACアドレス学習に基づいて個々のホストへフレームを転送する。

