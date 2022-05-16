# かどで日記wikiへようこそ

このページではかどで日記のシステム周り、開発者向けのメモ置き場です。

Wikiといえるほどのものではありません。

# 取り急ぎローカル環境で「かどで日記」を動かしたい方へ
[ローカル環境構築手順](https://github.com/Usuyuki/kadode_nikki3/wiki/40_%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)

# 開発者向け機能など

-   Docker さえあればローカル開発可能
-   本番のエラーを Slack 通知
-   GitHub 自動デプロイ
-   DB の自動バックアップ＆GCP Google Cloud Storageへ送信


# 技術スタック

-   ローカル開発:Docker
-   コード管理:GitHub
-   タスク管理:Asana+Instagantt+Notion
-   UML 作成:Diagrams,SchemaSpy
-   デザイン作成:Figma+MSPowerPoint
-   バックエンドフレームワーク:Laravel
-   バックエンド認証:Laravel Jetstream Livewire
-   バックエンドソーシャル認証:Laravel socialite(現在不使用)
-   フロントエンド:Laravel Blade
-   CSS ライブラリ:TailwindCSS
-   アイコン:Material icons
-   フォント:Google Fonts
-   CSV インポートライブラリ:Goodby CSV(メモリ使用軽減)
-   グラフ表示:chart.js
-   形態素解析:janome(mecab ベース)、GiNZAv5
-   GiNZA 形態素解析の辞書:SudachiDict(https://github.com/WorksApplications/SudachiDict)にカスタム辞書として一部単語を追加
-   係り受け解析:GiNZAv5
-   固有表現抽出(Named Entity Recognition; NER):GiNZAv5
-   GiNZA 固有表現抽出ラベル体系、訓練コーパスなど:GiNZA(https://megagonlabs.github.io/ginza/)に一部固有表現抽出ラベルを追加
-   コサイン類似度計算:GiNZAv5
-   固有表現ラベル:関根の拡張固有表現階層Ver7.1.2()+GiNZA追加+かどで日記独自追加
-   感情極性辞書:日本語評価極性辞書（用言編）ver.1.0,日本語評価極性辞書（名詞編）ver.1.0, 東北大学 乾・鈴木研究室
-   形態素解析辞書：SudachiDict(GiNZAから利用)+かどで日記追加
-   DB バックアップ:Laravel-backup,GCP Google Cloud Storage



## ローカル開発環境のdockerに入れてるソフト

### htop

タスクマネージャー的なもの。強化版 top

### vim

そのままだとbashからファイル編集できないため

### python3-pip
python3実行環境とpip使うため

GiNZAなどはdockerで自動インストールされます

### libmariadb-dev
PythonでのDB周りの操作のため


### cron
cron無くてもローカルは支障ないが、laravel cronでローカルテストしたいため導入

### default-mysql-client
Laravel-backupでデータベースのダンプをする際に必要


