# graphql-kit の利用契約

利用側は `@pigeonworks-llc/graphql-kit/<入口>` から必要な部品だけを import する。公開入口の正本は [`package.json` の `exports`](../package.json)、各入口の型の正本は同じ `exports` が指す型宣言。パッケージのルートや `src/`・`dist/` の内部パスは利用契約に含めない。

| 公開入口 | 利用側が受け取るもの |
|---|---|
| `./client` | GraphQL を呼び出し、応答とエラーを扱うクライアント |
| `./http-gate` | HTTP リクエストと GraphQL operation の入口判定 |
| `./refusal` | 想定内の業務上の断りを payload で返す型 |
| `./audit` | 実行された operation を記録するプラグインと記録先の契約 |
| `./consumers` | 利用側の GraphQL operation を提供側の schema と照合する関数 |
| `./token` | スコープ付きトークンの発行・検証・失効に使う部品 |
| `./persisted` | 登録済み operation の一覧を作成・検証し、実行時に照合する部品 |
| `./rate` | リクエスト数の上限を適用する部品 |
| `./authz` | GraphQL の操作に必要な権限を宣言し、判定する部品 |
| `./secure` | 入口の各判定を順序づけて組み合わせるハンドラー |
| `./tools` | 登録済み operation から MCP・CLI が使う定義を得る部品 |

使い方と振る舞いの詳細は [README](../README.md) を参照する。内部実装は、公開入口・型・文書化された振る舞いを保つ限り変更できる。これらを互換性なく変える場合は、影響を受ける利用側と移行手順を変更前に明示する。

検証は `npm run ci`。型検査、部品ごとのテスト、[部品を組み合わせた適合テスト](../conformance/)、ビルドと配布物の照合を実行する。
