# SHUYAKU portal
静的HTML/CSSサイト。Firebase・JavaScript・ビルド不要。

## 移行手順
1. 旧リポジトリのバックアップを作成する。
2. ZIPを展開し、公開ブランチの公開ルートにファイルを置く。旧ゲームやFirebase関連ファイルはバックアップ後に公開ルートから削除する（上書きだけでは残る）。既存のGitHub Actions等は必要性を確認してから変更する。
3. GitHub Pagesの公開元を設定し、仮URLで確認する。CNAMEは本番用なので仮URLテスト時は必要に応じて外す。
4. games.shuyaku.meの動作確認後に旧サービスからshuyaku.meを解除し、GitHub PagesのカスタムドメインとDNSを設定する。既存のサブドメインのDNSは変更しない。
5. 各サービスへのリンクとHTTPSを確認する。LIVEは準備中表示。

Firebaseのクラウドプロジェクト・データ自体は削除しない。
