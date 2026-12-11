# CLAUDE.md

## AWSルール

- デフォルトのリージョンは`ap-northeast-1`とする。
- AWS APIの呼び出しはAWS MCP Server経由で行う。`aws`コマンドは使用しない。
- AWS APIは読み取り系のみ呼び出してよい。変更を加えるAPIは呼び出さない。
- 読み取り系でも`secretsmanager:GetSecretValue`などの機密値を取得するAPIは呼び出さない。
- プロファイルは名前が`-readonly`で終わるもののみを使用する。
