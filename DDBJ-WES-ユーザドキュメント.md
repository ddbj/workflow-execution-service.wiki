- Ver. 0.1.0
- Last updated: 20230602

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

遺伝学研究所DDBJセンターでは、DNA配列データをはじめとした分子生物学実験データを収集し、データベースを構築しています。DDBJセンターでは、大規模なデータを活用した生命医科学研究をサポートするため、国内で活動する研究者に向けて共用のスーパーコンピューターシステム (NIGスパコン) を運用しています。

- [生命情報・DDBJ センター](https://www.ddbj.nig.ac.jp/index.html)
- [遺伝研スーパーコンピューターシステム](https://sc.ddbj.nig.ac.jp/)

### 1.2. "Bring algorithms to data"

これまでのデータ解析では、大型の計算機を必要とする場合、計算機にデータを予め転送し、解析プログラムを実行することが一般的でした。しかし、実験機器から生み出されるデータの量とサイズが増加したことで、データの転送や保存にかかる時間的・金銭的コストが無視できなくなっています。

そのため、「極力データは動かさず、アルゴリズム（解析プログラム）をデータに持っていく」というアプローチが提案され、その実現に向けて様々なインフラ・データ基盤技術が開発されてきました。

### 1.3. Workflow Languages

プログラムをサーバに送って実行することが一般的になると、プログラムは「どんな環境でも同じように実行可能であること」、すなわち可搬 (portable) であることが求められます。そのためにはいくつかの条件が必要です。

1. インストール作業を必要としないこと
2. 実行の手順が対話的 (インタラクティブ) ではなく、サービスに対するリクエストであること
3. 入力データと予期される出力データが予め定義されていること

これらを実現する手段として多くのワークフロー・システムが開発されてきました。ワークフロー・システムは、対応する「ワークフロー言語 (workflow language)」を用いて、実行すべきプログラム、入力に与えるデータ、予期する出力データなどを記述します。ワークフロー・システムの実行系 (workflow engine) は、与えられたワークフローを実行し、指示された出力データを回収します。

### 1.4. Workflow Execution Service (WES)

WESは「プログラムをデータに持っていく」を実現するために考案されたシステムです。サーバー・アプリケーションとして動作し、ユーザからの実行すべきワークフローと入力すべきデータやパラメータを受け取り、任意の計算機上でワークフローを実行します。

ワークフローが正しく開発されている、つまり可搬性を十分満たしていれば、WESはワークフローを実行することができます。出力結果をユーザが手に入れる（回収する）方法は、WESの実装によって異なります。

### 1.4. GA4GH WES Specification

Global Alliancee for Genomics and Health (GA4GH) は各国の大学・研究機関・企業によって構成されるゲノムと医療に関する技術標準のための団体です。そのうちの GA4GH Cloud Workstream (Cloud WS) は、クラウド技術に関連する標準化を行うグループです。Cloud WS は WES の標準化を行い、各機関で実装される WES が共通のプロトコルを持ち、それぞれが互換性ある (=interoperable) サービスとなることを目指しています。

## 2. DDBJ WES とは

### 2.1. 特徴

DDBJ WES は、NIGスパコン上で稼働する WES です。GA4GH WES Specification に準拠しており、欧米で開発されているWESや関連技術と互換性を持ちます。

### 2.2 インスタンス

DDBJ WES には Public instance と On-demand instance があります。

#### 2.2.1. Public instance

Public instance は、スパコンアカウントの有無に関わらず、誰でも自由に使うことができる WES です。セキュリティ上の問題から DDBJ Workflow Registry に登録されているワークフローのみ実行することができます。出力データは推測困難なIDを含むURLで提供されるため、認証の必要がなく、共有が便利ですが、データのセキュリティは保証されていません。公開不可能なデータや、ヒト個人情報を含むデータの解析には利用できません。

#### 2.2.2. On-demand instance (準備中)

On-demand instance は、NIGスパコンで提供される個人ゲノム解析区画で、ユーザからのリクエストに応じて稼働します。ユーザが確保している計算資源を上限に、自由にワークフロー実行を行うことができます。個人ゲノム解析区画にVPNを通して接続した端末から、Public instanceと変わらない方法で利用することができます。

### 2.3. 実装

DDBJ WES の実装はプロジェクトコード Sapporo として開発され、Apache-2.0 ライセンスでソースコードが公開されています。実装はリクエストを処理するAPIサーバであるWESの本体 Sapporo-service と、ウェブインターフェースを提供する Sapporo-Web から構成されています。

- https://github.com/sapporo-wes/sapporo-service
- https://github.com/sapporo-wes/sapporo-web

## 3. DDBJ Workflow Registry とは

DDBJ Workflow Registry は、NIGスパコンで安全に稼動できるワークフローのコレクションとして運用されています。

- DDBJ Workflow Registry Browser: https://ddbj.github.io/workflow-registry-browser/

### 3.1. 特徴

DDBJ Workflow Registry は Yevis システムを用いて構築された、GitHubベースのワークフロー管理システムです。任意のワークフロー言語で構築されたワークフローを登録可能ですが、ワークフローは Sapporo システムで実行可能であり、かつテストデータを準備する必要があります。


## 4. DDBJ WES public instance を使って NIG スパコン上でワークフローを実行する

公開系の DDBJ WES システムを public WES と呼んでいます。 main node x 1, computation node x 3 の 4 台構成で、slurm を使ってジョブを分散実行できます。分散実行を行う場合は後述の通り、専用の workflow runner を選択する必要があります。

### 4.1. データを準備する

ワークフローに与える入力データを準備します。データをワークフローに与える方法は「WESサーバに直接アップロードする」「データのURLを与える」の2つがあります。

#### 4.1.1. WESサーバに直接アップロードする

作業をしている端末や、ローカルネットワーク内のサーバにデータが置いてある場合に有効です。ワークフローを実行する際に Workflow Attachment として、WES サーバにデータをアップロードします。手間が少ない代わりに、第三者による再現性が失われます。

#### 4.1.2. データのURLを与える

公共データレポジトリに保存されているデータを入力とする場合、あるいは公開可能なデータを入力とする場合に有効です。予めデータをサーバにアップロードしておき、サーバ上のデータがダウンロード可能な状態に設定したのち、データのURLをワークフローに与えます。データをアップロードする手間がかかってしまいますが、同じ場所にデータが置いてある限り、同じ設定ファイルでワークフローを再実行できるため、解析の再現性が向上します。

データをアップロードする先にはいくつかの選択肢があります:

1. 商用クラウドサービス

[Amazon Web Service S3]() などのクラウドサービスの他 [Google Drive]() や [DropBox]() などのサービスでも、データアクセスのためのURLを発行できます。

2. データレポジトリサービス

[Zenodo]() や [FigShare]() などのデータレポジトリは、科学論文などからデータを参照するためのサービスであり、ダウンロードするためのURLだけでなくDOIも発行されます。

3. 自らが管理するサーバ

ファイルサーバを自分で管理する方法です。サーバのメンテナンスの手間や時間的・金銭的コストがかかります。[min.io]() などのアプリケーションを使うことで簡単にオブジェクトストレージサーバを構築することもできます。

### 4.2. DDBJ WES にブラウザからアクセスする

https://ddbj.nig.ac.jp/wes/ にアクセスし、DDBJ WES instance を選択します。

### 4.3. ワークフローを実行する

表示されるワークフローの一覧から、実行したいワークフローを選択します。選択するとパラメータを入力するためのインターフェースが表示されます。パラメータを入力し、実行します。

### 4.4. 結果を回収する

ワークフローの実行が完了すると、status が completed に変わります。
