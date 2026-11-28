<!-- nagiyu-package-template から作った、npm パッケージのリポジトリの README の雛形。リポジトリ名と説明を書き換えて使う -->

# リポジトリ名

<!-- このパッケージが何かを書く。npmjs.com のパッケージのページにもこの README が出る -->

運用ルール・skill・agent・docs の正本は [nagiyu-platform](https://github.com/nagiyu/nagiyu-platform) にある。

## 作った直後にやること

<!-- やり終えたら、この節は消す -->

### テンプレートから作るとき

- 「Include all branches」はオフのままにする。オンにすると、ブランチどうしの履歴がつながらず、`develop` から `master` への PR を作れなくなる
- 作ったら、`develop` から `master` を切る

### GitHub の設定

- Settings → General
  - Default branch を `develop` にする
  - Pull Requests → Automatically delete head branches を ON にする
- Settings → Rules → Rulesets で、ブランチの保護を設定する

### ファイル

- `package.json` を書き換える
  - `name` を `@nagiyu/<パッケージ名>` にする
  - `description` を書く
  - `repository.url` を、このリポジトリの URL にする。provenance の照合に使われるので、食い違うと publish が失敗する
  - `files` に、配るファイルを足す
  - 書き換えたら `npm install` を実行して、`package-lock.json` を合わせる
- `README.md` の、リポジトリ名と説明を書き換える
- `CLAUDE.md` の「このリポジトリ固有のこと」を埋める
- `CODEOWNERS` を見直す
- 必要に応じて、`.github/pull_request_template.md` にそのリポジトリ向けの項目を足す

### npmjs.com の設定

publish は `.github/workflows/publish.yml` から nagiyu/nagiyu-workflows の `npm-publish.yml` を呼んで行う。トークンは使わず、trusted publishing (OIDC) で出す。

- 初回だけ、手元で `npm publish --access public` を実行して、パッケージを作る。Trusted Publisher は公開済みのパッケージの設定画面で登録するため
- npmjs.com のパッケージの Settings → Trusted Publisher に、GitHub Actions として次を登録する
  - Organization or user: `nagiyu`
  - Repository: このリポジトリの名前
  - Workflow filename: `publish.yml`

## ブランチとリリース

- 既定のブランチは `develop`。作業ブランチから `develop` へ PR で入れる
- リリースするときは、`develop` から `release/vX.Y.Z` を切って `package.json` の `version` を上げ (`npm version X.Y.Z --no-git-tag-version` で `package-lock.json` もそろう)、`master` へ PR を出す
- `master` に入ると、その版が未公開なら npmjs.com へ publish される。公開済みなら何もしない
- 当面は 0.x で出す
- 依存には、ほかのパッケージの公開済みの版だけを使う
- 考え方は nagiyu-platform の [ブランチの規約](https://github.com/nagiyu/nagiyu-platform/blob/develop/docs/platform/rules/branching.md) と同じ

## ライセンス

MIT と Apache-2.0 のどちらかを選んで使える (`MIT OR Apache-2.0`)。

- [MIT License](./MIT_LICENSE)
- [Apache License 2.0](./Apache_LICENSE)
