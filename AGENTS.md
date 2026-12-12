# 開発ガイド

- 最新の main から作業し、開始時と提出前に `git status --short` と差分を確認する。定期更新のコミットと競合したら最新の main を取り込む。強制pushはしない。
- Python 3.12と requirements.txt を使用する。セットアップは README.md、動作仕様は SPEC.md を参照。
- ルートから `python -m unittest discover -s tests -v` を実行する。外部通信はモックし、生成テストは一時ディレクトリで行う。地域名や件数を固定しない。
- 地域の管理は locations.yml で行う。購読URLと記事GUIDの互換性を保つ。READMEの追加例は旭川のみとし、配信地域一覧は公開ページで管理する。
- index.html の文面を変更する場合は newsrss/generate.py の生成元も更新する。通常の開発PRに data/、feeds/ のローカルコピーを含めない。
- 外部HTMLを信用せず、リダイレクトごとのIP検証、接続先固定、TLS検証を維持する。認証情報や実行環境をコミットしない。
- GitHub Actionsは本番データを書き換えて公開する。テスト目的だけで実行しない。仕様やセットアップの変更は文書にも反映する。
