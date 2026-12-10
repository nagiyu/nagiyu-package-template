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
- Settings → Pages → Build and deployment の Source を「GitHub Actions」にする。docs のサイトの公開に要る
- Settings → Rules → Rulesets で、ブランチの保護を設定する

### ファイル

- `package.json` を書き換える
  - `name` を `@nagiyu/<パッケージ名>` にする
  - `description` を書く
  - `repository.url` を、このリポジトリの URL と完全に一致させる。Trusted Publisher と provenance の照合に使われるので、食い違うと publish が失敗する
  - `files` に、配るファイルを足す
  - 書き換えたら `npm install` を実行して、`package-lock.json` を合わせる
- `docs/package.md` を書く。docs は必須で、消さない
  - このパッケージが配るものと、使う側が当てにしてよいことと、その理由を書く。README は入れ方と使い方の例を書き、docs は配るものの仕様と理由を書く
  - `sources` に、配るファイルを足す
  - 本文を書いたうえで、`sources_hash` を今のコードから計算して書く。計算の仕方は nagiyu/nagiyu-workflows の README (`docs-sources`) にある。`package.json` を書き換えた時点で PR の検査が落ちるので、それまでに書く
- `docs/README.md` (docs のサイトのホーム) の、リポジトリ名と説明を書き換える
- `docs-site/src/constants.ts` の `REPOSITORY_NAME` を、このリポジトリの名前にする。サイトの公開先のパスと、出典のリンク先は、ここから作る
- `README.md` の、リポジトリ名と説明を書き換える
- `CLAUDE.md` の「このリポジトリ固有のこと」を埋める
- `CODEOWNERS` を見直す
- 必要に応じて、`.github/pull_request_template.md` にそのリポジトリ向けの項目を足す

### npmjs.com の設定

publish は `.github/workflows/publish.yml` から nagiyu/nagiyu-workflows の `npm-publish.yml` を呼んで行う。ふだんはトークンを使わず、trusted publishing (OIDC) で出す。まだ無いパッケージには Trusted Publisher を登録できないので、初回だけトークンで出す。

1. 初回の publish だけ、npmjs.com で publish できる一時的なトークン (granular access token。期限は短くする) を作ってリポジトリの secret `NPM_TOKEN` に置き、`master` に入れて CI で出す。`publish.yml` は書き換えなくてよい (secret があればトークンで、無ければ OIDC で出る)
2. npmjs.com のパッケージの Settings → Trusted Publisher に、GitHub Actions として次を登録する
   - Organization or user: `nagiyu`
   - Repository: このリポジトリの名前
   - Workflow filename: `publish.yml` (登録に使うので、ファイル名を変えない)
   - allowed actions に `npm publish` を付ける。付けないと publish が 403 になる
3. トークンを npmjs.com で消し、リポジトリの secret `NPM_TOKEN` も消す

## docs のサイト

`docs/` の文書を、VitePress のサイト (`docs-site/`) で、このリポジトリの GitHub Pages に公開する。公開先は `https://nagiyu.github.io/<リポジトリ名>/`。

- PR では、`.github/workflows/check.yml` の `docs-site` ジョブが、サイトの lint・整形・テスト・型・ビルドを確かめる。文書が `docs/layout.json` の配置に当たらないと、ビルドが落ちる
- `develop` への push で、`.github/workflows/docs-pages-deploy.yml` が公開する。テンプレートのリポジトリ自体は、読ませる文書が無いので公開しない
- `docs-site/` は、ルートとは別の npm プロジェクトである。サイトの依存を、配るパッケージの依存と lockfile に混ぜないためである
- 手元で見るときは、`docs-site/` で `npm ci` と `npm run dev` を実行する

## ブランチとリリース

- テンプレートのリポジトリ (nagiyu-package-template) 自体は版を持たず、`develop` だけを持つ。`master` が無いのは意図どおりで、以下はテンプレートから作ったリポジトリの決まりである
- 既定のブランチは `develop`
- 配るもの (npm に出すパッケージの中身・依存・設定) を変える変更は、Issue のマイルストーンの版の `integration/vX.Y.Z` へ PR で入れる。その版の integration が無ければ、`develop` から作る。配るものを変えない変更 (docs、運用ルールなど) は、作業ブランチから `develop` へ PR で入れる
- 版は `package.json` の `version` に持つ。リリースするときは、`integration/vX.Y.Z` の上で版を上げ (`npm version X.Y.Z --no-git-tag-version` で `package-lock.json` もそろう)、`integration/vX.Y.Z` から `develop` へ、`develop` から `master` へ、PR で出す。`release/vX.Y.Z` は使わない
- `master` に入ると、その版が未公開なら npmjs.com へ publish される。公開済みなら何もしない
- dev 環境へデプロイする資材を持たないので、dev のロックは使わない
- 依存には、ほかのパッケージの公開済みの版だけを使う
- 考え方と進め方は nagiyu-platform の [ブランチの規約](https://github.com/nagiyu/nagiyu-platform/blob/develop/docs/platform/rules/branching.md) と [リリースの規約](https://github.com/nagiyu/nagiyu-platform/blob/develop/docs/platform/rules/release.md) にある

## ライセンス

MIT と Apache-2.0 のどちらかを選んで使える (`MIT OR Apache-2.0`)。

- [MIT License](./MIT_LICENSE)
- [Apache License 2.0](./Apache_LICENSE)
