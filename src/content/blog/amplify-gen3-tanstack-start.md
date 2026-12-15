---
title: 新しい AWS Amplify（Gen 3）に TanStack Start をデプロイして、OSS で仕組みを読む
pubDate: "2026-12-15T09:00:00+09:00"
description: "re:Invent 2026 で発表された新しい AWS Amplify（Gen 3）に TanStack Start の SSR アプリをデプロイしました。ドキュメントには載っていない Node.js サーバー対応の中身を、公開されている OSS のアダプタから読み解きます。"
---

re:Invent 2026 の Developer Keynote で、作り直された AWS Amplify が発表されました。CLI のコマンドが `aws amplifygen3` なので、この記事では Gen 3 と呼びます。ホスティング、PostgreSQL、認証、Data API をひとつのサービスにまとめ直したもので、[What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) では「1 分以内に live URL まで行ける」とうたっています。

現地でセッション「[Introducing the new AWS Amplify — a rebuild, on open source (DVT344)](https://serverlessland.com/reinvent2026/dvt344)」に参加したところ、Next.js などのフレームワークだけでなく、素の Node.js HTTP サーバーもデプロイできるという話がありました。ところが [公式ユーザーガイドの Frameworks](https://docs.aws.amazon.com/amplify/latest/userguide/frameworks.html) で個別に説明されているのは、アダプタのある Next.js、Nuxt、Astro、SvelteKit の 4 つだけで、Node.js サーバーをどうデプロイするかの説明は見当たりません。

私は普段 TanStack Start を使っていて、これまでも [Amplify Hosting](/blog/amplify-hosting-tanstack-start) や [AWS Blocks](/blog/hosting-tanstack-start-ssr-on-aws-blocks) にデプロイしてきました。そこで今回は TanStack Start を Gen 3 にデプロイしてみて、ドキュメントに書かれていない部分を OSS のコードを読んで確かめます。

サンプルコードはこちらです。

https://github.com/fossamagna/amplify-gen3-tanstack-start

## セッションで紹介された Node.js サーバー対応

[DVT344 のスライド](https://serverlessland.com/reinvent2026/dvt344)では、Gen 3 の対象を「JavaScript apps and APIs, built with a framework or a plain Node server.」と説明していました。フレームワーク対応のスライドには、専用アダプタを持つ Next.js / Nuxt / Astro / SvelteKit と、「AUTODETECTED · 14 frameworks」として React Router、SolidStart、Vite、Angular などが並んでいます。TanStack Start はスライドのどちらの一覧にも入っていません。

ただ、ユーザーガイドの [Frameworks](https://docs.aws.amazon.com/amplify/latest/userguide/frameworks.html) にある自動検出の一覧はスライドより多く、アダプタのある 4 つも含めて 23 のフレームワークが並んでいて、TanStack Start も入っています（2026 年 12 月 15 日時点）。実はこれに気づいたのは記事を書いている途中で、試している間はスライドの一覧だけを頼りにしていました。一覧にあるのは名前だけで、TanStack Start のサーバー部分がどう動くかまでは書かれていません。

その次のスライドが「ANY NODE.JS SERVER」で、Node.js の `http`、Express、Hono が例に挙がり、次のビルドコマンドが紹介されていました。

```jsonc
"build": "npx @aws-amplifygen3/adapter-nodejs build --entrypoint server.js"
```

TanStack Start は Vite + Nitro でビルドすると Node.js サーバーとして動くので、この「plain Node server」の枠でデプロイできるはずです。ただ、Vite が自動検出の対象に入っているので、静的サイトとして扱われてしまうのではないかという心配もありました。ユーザーガイドの [Configuration reference](https://docs.aws.amazon.com/amplify/latest/userguide/yml-specification-syntax.html) でも、Vite の出力先は `dist` と書かれています。

## サンプルアプリを用意する

TanStack Start の最小構成に、本番ビルドのときだけ Nitro の `node-server` プリセットを足します。dev では TanStack Start 自身の SSR を使うので、Nitro は入れません。

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import { tanstackStart } from '@tanstack/react-start/plugin/vite';
import { nitro } from 'nitro/vite';
import viteReact from '@vitejs/plugin-react';

export default defineConfig(({ command }) => ({
  plugins: [
    tanstackStart(),
    ...(command === 'build' ? [nitro({ preset: 'node-server' })] : []),
    viteReact(),
  ],
}));
```

`npm run build` すると `.output/server/index.mjs`（Node.js サーバー）と `.output/public/assets/`（クライアントの JS）ができます。

SSR が効いているかを見分けるために、トップページの loader からサーバー関数を呼び、レンダリング時刻と Node.js のバージョン、Lambda 上で動いているかどうかを表示するようにしました。

```tsx
// src/routes/index.tsx（抜粋）
import { createFileRoute } from '@tanstack/react-router';
import { createServerFn } from '@tanstack/react-start';

const getServerInfo = createServerFn().handler(() => ({
  renderedAt: new Date().toISOString(),
  nodeVersion: process.version,
  lambda: Boolean(process.env.AWS_LAMBDA_FUNCTION_NAME || process.env.AWS_LAMBDA_HTTP_ENDPOINT),
}));

export const Route = createFileRoute('/')({
  loader: () => getServerInfo(),
  component: Home,
});
```

## local init が出力した設定

`aws amplifygen3 local init` を実行します。このコマンドはローカルに `amplify.jsonc` を書くだけで、AWS 上には何も作りません。

```sh
aws amplifygen3 local init
```

生成された `amplify.jsonc` がこちらです。

```jsonc
{
  "name": "amplify-gen3-tanstack-start",
  "env": {
    "production": {},
    "preview": {}
  },
  "deploy": {
    "install": "npm ci",
    "build": "npm run build && npx @aws-amplifygen3/adapter-nodejs build .output --entrypoint server/index.mjs --no-trace",
    "output_directory": ".output/.amplify"
  }
  // Backend config (disabled for this --type; enable with `aws amplifygen3 local init --type fullstack`):
  // "backend": {}
}
```

Vite の静的サイト扱いにはならず、Nitro の出力を `adapter-nodejs` でパッケージする設定がいきなり入っていました。スライドの例とは引数の渡し方が違い、プロジェクトのルートに `.output` を指定して、その中の `server/index.mjs` をエントリポイントにしています。

何を見て判定しているのか気になったので、条件を変えて `local init` を何度か実行してみました。

- `.output` も `node_modules` もない状態でも、同じ設定が書かれた
- `package.json` から `nitro` を消しても、同じ設定が書かれた
- `@tanstack/react-start` も消すと、`"build": "npm run build"` と `"output_directory": "dist"` になった

どうやら `package.json` に `@tanstack/react-start` があるかどうかで判定しているようです。これはソースでも確かめられます。`aws amplifygen3` は AWS CLI のカスタマイズとして実装されていて、[aws/aws-cli の awscli/customizations/amplifygen3/](https://github.com/aws/aws-cli/tree/v2/awscli/customizations/amplifygen3) に公開されています。その中の `framework.py` に、次の定義がありました。

```python
'tanstackstart': {
    'detect_keys': ['@tanstack/react-start', '@tanstack/start'],
},
```

同じファイルの `NODE_SERVER_BUILDS` には、TanStack Start の項目として `'root': '.output'` と `'entrypoint': 'server/index.mjs'` が書かれています。コメントには「TanStack Start and SolidStart build a Nitro server once the Nitro plugin is in their Vite config」とあり、Nitro のプラグインが入っている前提で設定を書いていることが分かります。スライドの一覧には載っていませんでしたが、ユーザーガイドの自動検出一覧にあるとおり、CLI は TanStack Start をちゃんと検出してくれました。

注意点として、`nitro` を入れていなくても同じ設定が書かれます。Vite の設定から Nitro を外した状態で `local init` を実行しても、警告は出ませんでした。Nitro を設定していないと `vite build` は `dist/client` と `dist/server` を出力するだけで `.output` ができません。試しに `vite.config.ts` から Nitro を外してこのビルドコマンドを実行すると、アダプタが次のエラーで止まりました。

```text
Server "default" declares entrypoint "server/index.mjs", but .../.output/server/index.mjs is not a file. Point the entrypoint at the server file the build produces (for example "dist/server.js", not "dist").
```

今の TanStack Start は Nitro を内蔵していないので、`nitro` の追加を忘れないようにしてください。

## デプロイ

`aws amplifygen3 deploy` を実行します。初回はアプリと IAM ロールの作成から始まり、preview 環境にデプロイされます。

```text
Deploying to App "amplify-gen3-tanstack-start"
→ App "amplify-gen3-tanstack-start" not found in account <ACCOUNT_ID>; creating it...
→ Creating IAM roles for "amplify-gen3-tanstack-start"...
Waiting for IAM role to become available...
→ Uploading files
✓ Files uploaded in 1.1s
IAM role still propagating; retrying in 2s (attempt 2/6)
IAM role still propagating; retrying in 3s (attempt 3/6)

DeploymentID kv3qugtzl5 created in Environment preview!
  → Queued...
  → In progress...
  ✓ Built in 10s
  ✓ Deployed in 10s
  ✓ Deployment succeeded! (24s)
```

（URL などを表示する行は省略しています）

コマンドを打ってから URL が返ってくるまで 42 秒でした。うたい文句どおり 1 分を切っています。最後に CLI 自身が URL に 200 が返ることまで確認してくれるのも細かいけど親切だなと思いました。

開いてみると、ちゃんとサーバーで描画されたページが返ってきます。

![デプロイしたページ](../../assets/amplify-gen3-tanstack-start/ssr-page.png)

手元の Node.js は v26 ですが、表示は v24.22.3 です。ビルドもクラウド側で行われていて、ビルドログは次のコマンドで読めます。

```sh
aws amplifygen3 logs get --log-type deployment --deployment-id kv3qugtzl5
```

ログを見ると `npm ci`、`vite build`（client、ssr、nitro の順）、`adapter-nodejs` のパッケージングと進んでいました。

## ドキュメントにない部分を OSS で読む

ここからが本題です。`adapter-nodejs` が何をしているのかは、ユーザーガイドには書かれていません。代わりに、アダプタやクライアント SDK は [aws-amplifygen3/amplifygen3](https://github.com/aws-amplifygen3/amplifygen3) で Apache-2.0 として公開されています。先ほど見たように、CLI 側のロジックは aws/aws-cli の中にあります。

### aws-amplifygen3/amplifygen3 のリポジトリ構成

最初に、どこに何があるかを押さえておくと読みやすくなります。

`packages/adapters/js/packages/` にはフレームワークのアダプタが並んでいます。`nextjs`、`astro`、`nuxt`、`sveltekit` が専用アダプタで、今回使った `nodejs` が素の Node.js サーバー用です。その横に、すべてのアダプタが共有する `nodejs-server-runtime`（Lambda 上でサーバーを起動するランタイム）と `deployment-manifest`（デプロイ用マニフェストの型やツール）があります。

`packages/client-sdk/js/` は Gen 3 のバックエンド（データ、認証、DB アクセス）を呼ぶクライアント SDK で、`@aws-amplifygen3/backend-client-js` などのパッケージが入っています。今回は使っていません。

Node.js サーバーまわりで一番情報が多いのは `packages/adapters/js/packages/nodejs/README.md` です。ユーザーガイドにない仕様は、ほぼここに書かれています。

### adapter-nodejs が作るもの

`local init` が書いたビルドコマンドを手元で実行すると、`.output/.amplify/` が次の構成で生成されました。

```text
.output/.amplify/
├── deployment-manifest.json
└── compute/default/
    ├── index.js
    ├── lifecycle-*.js
    ├── package.json
    └── app/          # .output の中身（nitro.json、package.json、public/、server/）
```

`deployment-manifest.json` は次のとおりです。

```json
{
  "version": 1,
  "routes": [
    {
      "source": "^/.*$",
      "target": { "kind": "compute", "computeName": "default" },
      "fallback": { "kind": "compute", "computeName": "default" }
    }
  ],
  "compute": {
    "default": {
      "runtime": "NodeJs-24.x",
      "directory": "compute/default",
      "entrypoint": "index.js"
    }
  },
  "staticAssets": ""
}
```

すべてのパスが `default` という compute に向いていて、`staticAssets` は空です。README の言葉でいうと「Standalone server」で、サーバーがすべてのリクエストを受け持つ構成です。`/assets/*.js` のような静的ファイルも、エッジに置かれたファイルではなく Lambda 上の Nitro が返します。アセットには Nitro が付けた `cache-control: public, max-age=31536000, immutable` が付いていました。ユーザーガイドの [Caching](https://docs.aws.amazon.com/amplify/latest/userguide/caching.html) によると、エッジにキャッシュするかどうかはアプリが返す `Cache-Control` ヘッダで決まります。サーバーが描画したレスポンスをエッジに置くには `s-maxage` を付けるよう書かれていて、このヘッダには `s-maxage` がありません。それでも、アセットを取得し直すと `x-amplify-cache: Hit` が返り、Amplify のキャッシュから配信されていました。一方、HTML のほうは `cache-control: no-cache` で、毎回 `x-amplify-cache: Miss` です。ランタイムが `NodeJs-24.x` 固定なのも、さっきの v24.22.3 と一致します。

旧 Amplify Hosting を使ったことがある人は、[deployment specification](https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-deployment-specification.html) の `.amplify-hosting/deploy-manifest.json` を思い出すかもしれません。名前は似ていますが別物です。出力先が `.amplify-hosting` から `.amplify` に変わり、旧形式の `computeResources`（配列）は `compute`（名前をキーにしたオブジェクト）になり、`framework` の代わりに `staticAssets` が入っています。`version` と `routes` はどちらの形式にもあります。旧ドキュメントの仕様を Gen 3 に当てはめないよう注意してください。

`--no-trace` も README で意味が分かります。既定では、エントリポイントから import をたどって必要な依存だけを詰め込みます（dependency tracing）。`--no-trace` を付けると、プロジェクト全体をそのままパッケージします。今回はプロジェクトのルートとして `.output` を渡しているので、`.output` が丸ごと詰め込まれます。理由は CLI 側の `framework.py` のコメントに書かれていて、Nitro がサーバーの読み込むものをすでにコピー済みであることと、Nitro のサーバーが `public/` をディスクから読むので、トレースすると取りこぼしてしまうことの 2 つでした。

### Lambda 上でサーバーを起動する仕組み

`compute/default/index.js` の中身は、`nodejs-server-runtime` をバンドルした起動用のラッパーです。`nodejs-server-runtime` の README によると、ラッパーは `AWS_LAMBDA_HTTP_ENDPOINT` 環境変数から待ち受けアドレスを読み、それを `HOST` と `PORT` としてサーバーに渡してから、サーバーのエントリを import します。そのあと `/` へのヘルスチェックで起動を待ち、`SIGTERM` を受けたら猶予時間（既定 500 ms）のあとで終了します。

スライドによると、Gen 3 のサーバーコードは Lambda Web Functions の上で動きます。スライドの経路図は Next.js の例でしたが、今回のレスポンスにも `server: CloudFront` と `x-amplify-cache: Miss` のヘッダが付いていたので、同じように CloudFront + AWS WAF、Amplify のキャッシュを通ってから、このラッパーが起動した Nitro に届いていると考えられます。図にするとこうなります（DVT344 のスライド、OSS の README、実際のレスポンスヘッダから作成）。

![構成図](../../assets/amplify-gen3-tanstack-start/architecture.svg)

ラッパーの挙動は手元でも再現できます。`AWS_LAMBDA_HTTP_ENDPOINT` を渡して起動すると、ラッパーのログに続いて Nitro が立ち上がりました。

```sh
cd .output/.amplify/compute/default
AWS_LAMBDA_HTTP_ENDPOINT=127.0.0.1:4180 node index.js
# [nodejs] Starting server on 127.0.0.1:4180 (startupTimeout=30000ms, gracePeriod=500ms)
# ➜ Listening on: http://127.0.0.1:4180/
```

デプロイ前に `.amplify` の中身が動くかを確かめられるので、うまく動かないときの切り分けに使えそうです。

### README に書かれている制約

Node.js サーバーをデプロイするなら、README の「Current limits」は一読しておくのがおすすめです。

- 1 つのデプロイに置けるアプリケーションサーバーは 1 つだけ
- ランタイムは Node.js のみで、`NodeJs-24.x`
- WebSocket は使えない

サーバーは `HOST` と `PORT` の両方で listen する必要があります。スライドの Hono の例は `port` しか渡していなかったので、自分でサーバーを書くときは README のほうに合わせておくのが安全です。Nitro の `node-server` は `HOST` と `PORT` を両方読むので、TanStack Start ではこの点を気にしなくて大丈夫でした。

ほかにも、クライアントの IP を取るにはプロキシ 4 段を信頼する設定が必要（Express なら `app.set("trust proxy", 4)`）といった、ユーザーガイドにはない注意点が書かれています。

## 使ってみて気になったところ

ビルドログに `npm warn exec The following package was not found and will be installed: @aws-amplifygen3/adapter-nodejs@1.0.0` と出ていました。`local init` が書くビルドコマンドは `npx` なので、ビルドのたびにその時点の最新版を取りに行きます。バージョンを固定したい場合は、`@aws-amplifygen3/adapter-nodejs` を devDependencies に入れておくとよさそうです。`npx` はローカルに入っているパッケージがあればそれを使いますし、CLI の `framework.py` を見ても、TanStack Start 向けのアダプタは `'dev': True`、つまり開発用の依存としてアプリに入れる前提で定義されていました。

`amplify.jsonc` には `servers` ブロックでサーバーの設定を書く方法もあると README には書かれています。ただ、公開されている JSON Schema にはまだ載っていないそうなので、今回は `local init` が書いたコマンド引数の形をそのまま使いました。

## おわりに

TanStack Start はアダプタこそありませんが、ユーザーガイドの自動検出一覧には入っていて、実際に `local init` が TanStack Start を認識して、Nitro + `adapter-nodejs` の設定を書いてくれました。こちらで手を入れたのは、Vite の設定に Nitro を足すことだけです。以前の Amplify Hosting では Nitro の `aws_amplify` プリセットを使っていましたが、今回は `node-server` プリセットの出力をそのまま Lambda Web Functions で動かす形になりました。

ドキュメントがまだ追いついていない部分も、アダプタと CLI のソースが公開されているので、README、ソース、生成物を読めば何が起きているかが分かります。今回は静的ファイルも Nitro から返す構成にしましたが、`deployment-manifest` を使えば静的ファイルをエッジから直接返す構成も作れそうです。そのあたりはまた別の記事で試してみます。
