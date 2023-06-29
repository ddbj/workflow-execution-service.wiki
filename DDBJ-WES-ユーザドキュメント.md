- Ver. 0.2.0
- Last updated: 20230629

本ドキュメントは、DDBJ Workflow Execution Service (WES) の利用者向けドキュメントのドラフトです。

## 0. 重要事項

### 0.1. 問い合わせ先

DDBJ WES に関するユーザーからの質問やリクエストは、全て GitHub repository で管理しています。

- 不具合や不明点: [ddbj/workflow-execution-service/issues](https://github.com/ddbj/workflow-execution-service/issues)
- 要望や改善の提案: [ddbj/workflow-execution-service/discussions](https://github.com/ddbj/workflow-execution-service/discussions)

一人では解決できない問題がある場合には、WESユーザが集まるコミュニティ [Pitagora Network]() への参加もご検討ください。

### 0.2. サービスの引用

研究のためのデータベース・インフラを提供するDDBJセンターも、一般的な研究と同じく、論文における引用が評価指標の1つになっています。研究においてサービスを利用された場合には、適切な引用をお願いします。

#### 0.2.1. DDBJセンターのサービスを利用した場合

https://www.ddbj.nig.ac.jp/policies.html#credit

> 利用者が、生命情報・DDBJセンター自体を引用する場合は、センターの活動全般に関する最新論文を引用してください。

最新論文は [こちら](https://www.ddbj.nig.ac.jp/services/references.html#ddbj)

#### 0.2.2. 遺伝研スーパーコンピューターシステムを利用した場合

https://sc.ddbj.nig.ac.jp/#%E8%AC%9D%E8%BE%9E%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6

英語:

>  Computations were partially performed on the NIG supercomputer at ROIS National Institute of Genetics.

日本語:

> 本研究は、情報・システム研究機構 国立遺伝学研究所が有する遺伝研スーパーコンピュータシステムを利用しました。

#### 0.2.3. DDBJ WESを利用した場合

論文: https://doi.org/10.12688/f1000research.122924.1

> Suetake H, Tanjo T, Ishii M et al. Sapporo: A workflow execution service that encourages the reuse of workflows in various languages in bioinformatics [version 1; peer review: awaiting peer review]. F1000Research 2022, 11:889

## 1. 背景

### 1.1. DDBJ データベースとスパコンシステム

遺伝学研究所DDBJセンターでは、DNA配列データをはじめとした生物学データを収集し、データベースを構築しています。DDBJセンターは、大規模なデータを活用した生命医科学研究をサポートするため、国内で活動する研究者向けに共用のスーパーコンピューターシステム (NIGスパコン) を運用しています。

- [生命情報・DDBJ センター](https://www.ddbj.nig.ac.jp/index.html)
- [遺伝研スーパーコンピューターシステム](https://sc.ddbj.nig.ac.jp/)

### 1.2. "Bring algorithms to data"

これまでのデータ解析では、大型の計算機を必要とする場合、計算機にデータを予め転送し、解析プログラムを実行することが一般的でした。しかし、実験機器から生み出されるデータの量とサイズが増加したことで、データの転送や保存にかかる時間的・金銭的コストが無視できなくなっています。

そのため "Bring algorithms to data" (極力データは動かさず、アルゴリズム（解析プログラム）をデータに持っていく) というアプローチが提案され、その実現に向けて様々なアプリケーションが開発されてきました。

### 1.3. ワークフロー言語

プログラムをサーバに送って実行することが一般的になると、プログラムは「どんな計算機環境でも同じように実行可能であること」すなわち可搬 (portable) であることが求められます。そのためにはいくつかの条件が必要です。

1. インストール作業を極力必要としないこと
2. 対話的 (インタラクティブ) インターフェースではなく、コマンドによって全体を実行できること
3. 入力データと予期される出力データが予め定義されていること

これらを実現する手段として多くのワークフローシステムが開発されてきました。ワークフローシステムは、対応する「ワークフロー言語 (workflow language)」を用いて、実行すべきプログラム、入力に与えるデータ、予期する出力データなどを記述します。ワークフローシステムの実行系 (workflow engine) は、与えられたワークフローを実行し、予め指示された出力データを回収します。

### 1.4. Workflow Execution Service (WES)

WESは「プログラムをデータに持っていく」を実現するために考案されたシステムです。サーバーアプリケーションとして動作し、ユーザから実行すべきワークフローと入力すべきデータ・パラメータを受け取り、指定された計算機上で実行します。

ワークフローが正しく定義されている、つまり可搬性を十分満たしていれば、WESはワークフローを実行することができます。出力結果をユーザが手に入れる（回収する）方法は、WESの実装によって異なります。

### 1.4. GA4GH WES Specification

Global Alliancee for Genomics and Health ([GA4GH](https://ga4gh.org/)) は世界各国の大学・研究機関・企業によって構成される、ゲノムと医療に関する技術標準のための非営利団体です。そのうちの GA4GH Cloud Workstream (Cloud WS) は、クラウド技術に関連する標準化を行うグループです。Cloud WS は WES の標準化を行い、各機関で実装される WES が共通のプロトコルを持ち、それぞれが互換性ある (=interoperable) サービスとなることを目指しています。

## 2. DDBJ WES とは

### 2.1. 特徴

DDBJ WES は、NIGスパコン上で稼働する WES システムです。GA4GH WES Specification に準拠しており、各国で開発されているWESや関連技術と互換性があります。

### 2.2 インスタンス

DDBJ WES には Public instance と On-demand instance があります。

#### 2.2.1. Public instance

Public instance は、スパコンアカウントの有無に関わらず、誰でも自由に使うことができる WES です。セキュリティ上の問題から DDBJ Workflow Registry に登録されているワークフローのみ実行することができます。出力データは推測困難なIDを含むURLで提供されるため、認証の必要がなく、共有が便利ですが、データのセキュリティは保証されていません。公開不可能なデータや、ヒト個人情報を含むデータの解析には利用できません。

#### 2.2.2. On-demand instance (準備中)

On-demand instance は、NIGスパコンで提供される個人ゲノム解析区画で、ユーザからのリクエストに応じて稼働します。ユーザが確保している計算資源を上限に、自由にワークフロー実行を行うことができます。個人ゲノム解析区画にVPNを通して接続した端末から、Public instanceと変わらない方法で利用することができます。ユーザは計算機の専有利用のための料金をDDBJセンターに支払う必要があります。料金についての詳細は[こちら](https://sc.ddbj.nig.ac.jp/application/use_policy)

### 2.3. 実装

DDBJ WES はオープンソースの WES 実装である Sapporo を利用しています。Sapporo のソースコードは Apache-2.0 ライセンスで公開されています。リクエストを処理するAPIサーバである Sapporo-service と、GUIインターフェースを提供する Sapporo-Web の2つのコンポーネントで構成されています。

- https://github.com/sapporo-wes/sapporo-service
- https://github.com/sapporo-wes/sapporo-web

## 3. DDBJ Workflow Registry とは

DDBJ Workflow Registry は、NIGスパコンで安全に稼動できるワークフローのコレクションとして運用されています。

- DDBJ Workflow Registry Browser: https://ddbj.github.io/workflow-registry-browser/

### 3.1. 特徴

DDBJ Workflow Registry は Yevis システムを用いて構築された、GitHubベースのワークフロー管理システムです。

任意のワークフロー言語を登録可能ですが、ワークフローは Sapporo システムで実行可能であり、かつテストデータを準備する必要があります。


## 4. DDBJ WES public instance を使って NIG スパコン上でワークフローを実行する

Public WES は main node x 1, computation node x 3 の 4 台構成です。分散実行を行う場合は後述の通り、専用の workflow runner を選択する必要があります。

### 4.1. データを準備する

ワークフローに与える入力データを準備します。データをワークフローに与える方法は「WESサーバに直接アップロードする」「データのURLを与える」の2つがあります。

#### 4.1.1. WESサーバに直接アップロードする

作業をしている端末や、ローカルネットワーク内のサーバにデータが置いてある場合に有効です。ワークフローを実行する際に、WES サーバにデータをアップロードします。手間が少ない代わりに、第三者による再現性が失われます。

#### 4.1.2. データのURLを与える

公共データレポジトリに保存されているデータを入力とする場合、あるいは公開可能なデータを入力とする場合に有効です。予めデータをサーバにアップロードしておき、サーバ上のデータがダウンロード可能な状態に設定したのち、データのURLを入力として与えます。データをアップロードする手間がかかりますが、同じ場所にデータが置いてある限り、同じ設定ファイルでワークフローを再実行できるため、解析の再現性が向上します。

データをアップロードする先にはいくつかの選択肢があります:

1. 商用クラウドサービス

[Amazon Web Service S3](https://aws.amazon.com/jp/s3/) などのクラウドサービスの他 [Google Drive](https://www.google.com/drive/) や [DropBox](https://www.dropbox.com/) などのサービスでも、データアクセスのためのURLを発行できます。

- Google Drive での公開方法は[こちら](https://support.google.com/drive/answer/2494822) ("ファイルを一般公開で共有する"を参照してください)
- Dropbox での公開方法は[こちら](https://help.dropbox.com/ja-jp/share/create-and-share-link) ("Dropbox リンクを作成し、読み取り専用権限を付与して共有する"を参照してください)

2. データレポジトリサービス

[Zenodo](https://zenodo.org/) や [FigShare](https://figshare.com/) などのデータレポジトリは、科学論文などからデータを参照するためのサービスであり、ダウンロードするためのURLだけでなくDOIも発行されます。

3. 自らが管理するサーバ

ファイルサーバを自分で管理する方法です。サーバのメンテナンスの手間や時間的・金銭的コストがかかります。[min.io](https://min.io/) などのアプリケーションを使うことで簡単にオブジェクトストレージサーバを構築することもできます。

### 4.2. DDBJ WES にブラウザからアクセスする

https://ddbj.nig.ac.jp/wes/ にアクセスし、WES endpoints から DDBJ WES instance を選択します。（疎通確認のため DDBJ WES がリストに表示されるまで時間がかかることがあります）ラベルが "Available" になっていれば正常にサービスが稼働し、ワークフローが実行可能であることを示します。

![](https://hackmd.io/_uploads/rkFIBbsuh.png)


![](https://hackmd.io/_uploads/Byrb8Ws_n.png)


### 4.3. ワークフローを実行する

表示されるワークフローの一覧から、実行したいワークフローを選択します。選択すると、実行時パラメータを入力するための画面が表示されます。パラメータを入力し、Execute ボタンを押して実行します。

![](https://hackmd.io/_uploads/HydSLZj_3.png)


#### Run Name (ワークフロー実行名)

初期値としてワークフローの名前と日付が入力されています。

#### Workflow Engine (ワークフローエンジン)

以下のワークフローエンジンが選択可能です。対応しているワークフロー言語が違うので、実行したいワークフローごとに選択します。

|エンジン名|バージョン|対応するワークフロー言語|
|:-|:-|:-|
|cromwell|80|CWL,WDL|
|cwltool|3.1.20220628170238|CWL|
|nextflow|22.04.4|Nextflow|
|snakemake|v7.8.3|Snakemake|

#### Workflow Attachment

ワークフローの実行時、実行ディレクトリに配置するファイルを添付することができます。設定ファイルや、入力データなどが通常これに当たります。

#### Workflow Parameters

ワークフローに与える入力パラメーターを指定します。入力形式は JSON です。パラメーターは通常 key: value の形式で入力されます。

#### Workflow Engine Parameters

ワークフローエンジンに実行時パラメータを渡したい場合に使用します。エンジンの動作に必要なオプションは初期値として指定されているため、ほとんどの場合必要がありませんが、実行するワークフローによってはエンジンにオプションを渡さなければ動作しない場合があります。

#### Tag

WESに送信するリクエストに任意のタグをつけることができます。WESに特殊な挙動が必要な場合などに使うことができます。

### 4.4. ワークフローの状態を確認する

ワークフロー実行中の画面では、ワークフローの状態がバッジで表示されます。リロードボタンを押すことで最新の状態に更新することができます。Cancel Run ボタンをクリックすることで、ワークフローの実行を停止することができます。

Run Log のセクションでは実行時間、実行中のコマンド、標準出力 (Stdout), 標準エラー出力 (Stderr), タスクログ, 出力データを確認することができます。実行ログは Download Run Log からダウンロードすることができます。

![](https://hackmd.io/_uploads/rk1_qboun.png)

### 4.5. 結果を回収する

ワークフローの実行が完了すると、status が completed に変わります。結果ファイルが正常に出力されている場合、出力データをダウンロードすることができます。



