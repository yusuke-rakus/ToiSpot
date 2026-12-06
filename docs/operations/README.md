# 運用ドキュメント

[概要](../../README.md) · [文書一覧](../README.md)

- [料金・無料枠・利用上限](costs.md)：2026-11-02の調査結果と監視・制限案。
- [Firebaseへのデプロイ手順](deployment.md)：Maps API有効化後のFirebase設定、メール・パスワードの事前登録ユーザー限定ログイン、App Hostingの環境変数、実装済みワークフロー、公開後の確認と復旧。

Maps API有効化はユーザー申告で完了済み。Firebaseプロジェクト・請求先などの設定状況は要確認。本番接続とGitHub Actionsのコードは実装済み。App Hostingバックエンド・環境変数・Actions認証・管理者登録を準備し、本番のメール・パスワード認証と公開後の確認を行う。コード追加だけではクラウド設定・デプロイは完了しない。

## developへの取り込み

1. `git fetch origin develop` で最新の `origin/develop` を取得し、PRの取り込み先、差分、作業ブランチとリモートの先端を確認する。マージ方式や順序が指定されている場合は依頼に従う。
2. 対象PRを最新の `origin/develop` にリベースする。DependabotのPRは `@dependabot rebase` で依頼できる。自分でリベース結果をpushする場合は、差分を確認してから、事前に確認したリモートの先端SHAを指定した `--force-with-lease` で対象PRのブランチを更新する。
3. リベース後のコミットの検証とGitHubの必須チェックが通り、`develop` の先端が同じであることを確認したら、マージコミットを作成する。GitHub CLIでは `gh pr merge --merge --match-head-commit` に検証済みの先端SHAを渡す。チェック待ちの間に `develop` が進んだ場合は、最新の先端にリベースし直す。
4. マージコミットの第1親が直前の `develop`、第2親が検証済みのPR先端であることを確認する。複数のPRを取り込む場合は、1件のマージが完了するたびに `origin/develop` を取得し、その先端に次の1件をリベースする。
