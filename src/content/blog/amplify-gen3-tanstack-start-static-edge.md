---
title: 新しい AWS Amplify（Gen 3）で TanStack Start の静的ファイルを static から配信する
pubDate: "2026-12-18T09:00:00+09:00"
description: "前回は TanStack Start の静的ファイルも Lambda 上の Nitro から返していました。今回は静的ファイルを Amplify の static から配信する構成を作り、Lambda が呼ばれていないことをログで確かめます。"
---

[前回の記事](/blog/amplify-gen3-tanstack-start)では、TanStack Start の SSR アプリを新しい AWS Amplify（Gen 3）にデプロイしました。`aws amplifygen3 local init` が書いた設定のままだと、`deployment-manifest.json` のルートはすべて Lambda 上の Nitro に向いていて、`/assets/*.js` のような静的ファイルも Nitro が返していました。

記事の最後に「`deployment-manifest` を使えば静的ファイルをエッジから直接返す構成も作れそう」と書いたので、今回はそれを試します。静的ファイルは Amplify の static（静的ファイルの配信元）から返し、それ以外のリクエストだけを Lambda に回す構成です。

サンプルコードは前回と同じリポジトリの `static-edge` ブランチにあります。

https://github.com/fossamagna/amplify-gen3-tanstack-start/tree/static-edge

なお、[aws-amplifygen3/amplifygen3 の Issue #67「Deploy TanStack Start apps」](https://github.com/aws-amplifygen3/amplifygen3/issues/67)には `coming-soon` ラベルが付いていて、TanStack Start 向けの対応は AWS 側で進んでいるようです。今回は公式対応を待つ前に、マニフェストがどうルーティングを決めているのかを自分の手で確かめるのが目的です。

## adapter-nodejs の CLI ではこの構成を作れない

最初に、前回使った `adapter-nodejs` の CLI でできないかを調べました。[`packages/adapters/js/packages/nodejs/README.md`](https://github.com/aws-amplifygen3/amplifygen3/tree/main/packages/adapters/js/packages/nodejs) を読むと、CLI には `--static-dir` というオプションがあります。ただし、サーバーのルートが `/` のまま静的ディレクトリを指定すると、ビルドが止まります。

> The build stops when a server route of `/` would shadow a declared static directory.

`/` を受け持つサーバーがあると静的ディレクトリが隠れてしまう、という理由です。チェックしているのは CLI の次のコードです。

[nodejs/src/build/guards.ts#L40-L61](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nodejs/src/build/guards.ts#L40-L61):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nodejs/src/build/guards.ts#L40-L61

```

ルートは先にマッチしたものが使われ、static の全パス用ルートはサーバーのルートの後ろに足されるので、`/` のサーバーがあると静的ファイルが一度も返らない、とエラーメッセージに書かれています。`--route /api` のようにサーバーの受け持ちを接頭辞で絞れば通りますが、SSR アプリはどのパスでもページを描画するので、絞りようがありません。

同じ README には、ほかのアダプタから `adapter-nodejs` を部品として呼ぶための API も載っていました。`contributeServer` という関数で、やってくれるのは次の 2 つだけです。

- 指定したディレクトリの `compute/<computeName>/` に、サーバーのコードを Lambda で動く形にまとめる
- マニフェストの `compute` と `routes` に書く内容を、値として返す

マニフェストのファイルは書かないので、返ってきた値をどう使うか、ルートをどう並べるかは呼び出し側で決められます。静的ディレクトリを渡さずにサーバーだけをパッケージさせれば、先ほどのチェックには引っかかりません。

[nodejs/src/contribute.ts#L203-L229](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nodejs/src/contribute.ts#L203-L229):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nodejs/src/contribute.ts#L203-L229

```

コメントにも、`deployment-manifest.json` は呼び出し側が持ち、この関数は `<outputDir>/compute/<computeName>/` の中にしか書かないとあります。

今回はこの `contributeServer` を使って、マニフェストを自分で組み立てることにしました。

## Nuxt アダプタのマニフェストを参考にする

ルートの組み方は、公式の Nuxt アダプタが参考になります。Nuxt も Nitro を使うので、TanStack Start とビルド結果の形が近いからです。`manifest-generator.ts` の冒頭に、ルートを並べる順番が書かれています。

[nuxt/src/manifest-generator.ts#L21-L31](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L21-L31):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L21-L31

```

TanStack Start に関係するところだけ抜き出すと、上から次の順です（ルートは先にマッチしたものが使われます）。

1. ハッシュ付きのアセット（`/_nuxt/**`）を static から返し、`cacheControl` に `public, max-age=31536000, immutable` を付ける
2. 画像最適化やサーバーハンドラなど、Nuxt 固有のルート
3. 最後に全パスを受けるルート。まず static を探し、無ければ compute に回す（`fallback`）

3 番目の「static を探して、無ければ compute」は、マニフェストのルートに `target` と `fallback` を両方書くことで表現しています。

```json
{
  "source": "^/.*$",
  "target": { "kind": "static" },
  "fallback": { "kind": "compute", "computeName": "default" }
}
```

TanStack Start では、Vite がハッシュ付きのファイル名で `/assets/` に出力するので、1 番目は `/assets/` にすれば同じ形になります。

## ビルドスクリプトを書く

`npm run build` で Nitro が `.output/` を作ったあとに、次のスクリプトで `.amplify/` を組み立てます。

```js
// scripts/build-amplify.mjs（抜粋。引数の処理やエラー処理は省略）
import { cp, mkdir, rm, writeFile } from 'node:fs/promises';
import path from 'node:path';
import { contributeServer } from '@aws-amplifygen3/adapter-nodejs';
import { validateHostingManifest } from '@aws-amplifygen3/deployment-manifest';
import { buildManifest } from './manifest.mjs';

const root = process.cwd();
const nitroOutput = path.join(root, '.output');
const outputDir = path.join(root, '.amplify');

await rm(outputDir, { recursive: true, force: true });
await mkdir(outputDir);
await cp(path.join(nitroOutput, 'public'), path.join(outputDir, 'static'), { recursive: true });

const contribution = await contributeServer({
  projectRoot: nitroOutput,
  outputDir,
  servers: { default: { entrypoint: 'server/index.mjs' } },
  framework: null,
  trace: false,
});

const manifest = buildManifest({ compute: contribution.compute, computeName: 'default', variant: 'fallback' });
validateHostingManifest(manifest);
await writeFile(path.join(outputDir, 'deployment-manifest.json'), `${JSON.stringify(manifest, null, 2)}\n`);
```

やっていることは 3 つです。

- `.output/public` を `.amplify/static/` にコピーする
- `contributeServer` で Nitro のサーバーを `.amplify/compute/default/` にパッケージする。`projectRoot` に `.output`、`trace: false` を渡しているのは、前回 `local init` が書いた `adapter-nodejs build .output --entrypoint server/index.mjs --no-trace` と同じ条件にするため
- マニフェストを組み立て、`@aws-amplifygen3/deployment-manifest` の `validateHostingManifest` でスキーマ検証してから書き出す

`contributeServer` の `framework` には `null` を渡して、フレームワークのビルドではない素の Node.js サーバーとして扱わせています。静的ファイルは自分で `static/` に置くので、`adapter-nodejs` には静的ファイルがあることも伝えていません。

`contributeServer` が返す `routes` は使っていません。中身は `/` 以下をすべて compute に送るルートで、これを先頭に置くと static が一度も使われなくなるからです。ルートは `buildManifest` で書きます。

生成されたマニフェストはこうなりました。

```json
{
  "version": 1,
  "routes": [
    {
      "source": "^/assets/.*$",
      "target": { "kind": "static", "cacheControl": "public, max-age=31536000, immutable" }
    },
    {
      "source": "^/.*$",
      "target": { "kind": "static" },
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
  "staticAssets": "static"
}
```

前回のマニフェストと比べると、`staticAssets` が空から `"static"` になり、ルートの行き先に static が入りました。

`amplify.jsonc` のビルド設定は次のように変えます。

```jsonc
"deploy": {
  "install": "npm ci",
  "build": "npm run build && npm run build:amplify",
  "output_directory": ".amplify"
}
```

## デプロイ前にローカルのエミュレーターで確かめる

`@aws-amplifygen3/deployment-manifest` には、`.amplify/` をホスティング環境と同じようにルーティングするローカルのエミュレーターが入っています。README には本番用ではなく、アダプタの出力を確かめるためのものと書かれています。

```sh
node node_modules/@aws-amplifygen3/deployment-manifest/dist/cjs/emulator/hosting-emulator.js --output-dir .amplify --port 8085
```

起動すると `compute/default` のサーバーが子プロセスとして立ち上がり、`http://localhost:8085` でマニフェストどおりに振り分けてくれます。エミュレーターのコードを読むと、`target` が static でファイルが見つからないときは、リクエストをそのまま `fallback` に渡すようになっていました。

[deployment-manifest/src/emulator/hosting-emulator.ts#L348-L366](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/deployment-manifest/src/emulator/hosting-emulator.ts#L348-L366):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/deployment-manifest/src/emulator/hosting-emulator.ts#L348-L366

```

実際に `/` を開くと Nitro が描画した HTML が返り、`/assets/*.js` はヘッダーの名前が `Content-Type` のような大文字始まりで返ってきました。Nitro のレスポンスは小文字なので、static から返っていることがヘッダーだけで見分けられます。デプロイしてから原因を探すより、ここで確かめておくほうがずっと楽でした。

## デプロイして動作確認

### アセットがキャッシュされない

実は最初は、`/assets/` のルートを入れずに、全パスを受けるルート 1 本だけでデプロイしました。`check-ssr`（HTML に SSR の目印があるか、アセットが取れるかを見るスクリプト）は通ったのですが、アセットのヘッダーがこうなっていました。

```text
content-type: text/javascript
etag: "f2a83dca02b9417c29bd2912253d0d3e"
cache-control: no-cache
x-amplify-cache: Miss
```

`etag` が付いていて Nitro のレスポンスとは形が違うので、static から返っていることは分かります。ただ、2 回続けて取得しても `cache-control: no-cache` で `x-amplify-cache: Miss` のままでした。Amplify の static は、何も指定しないと `no-cache` で返すようです。前回は Nitro が `immutable` を付けていたのでキャッシュに載っていたのに、static に移したらかえってキャッシュされなくなってしまいました。

Nuxt アダプタがアセットのルートにわざわざ `cacheControl` を付けていたのは、このためだったんですね。

[nuxt/src/manifest-generator.ts#L212-L223](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L212-L223):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L212-L223

```

同じように `/assets/` のルートを先頭に足して再デプロイすると、ヘッダーはこう変わりました。

```text
cache-control: public, max-age=31536000, immutable
x-amplify-cache: Hit
```

`/assets/` の外に置いた静的ファイル（後で出てくる `robots.txt` など）は、全パスを受けるルートに当たるので `no-cache` のままです。ハッシュの付かないファイルなので、こちらはそれで問題ありません。

### 静的ファイルが Lambda から配信されていないかをログで確かめる

ヘッダーが変わったことで static から返っているのはほぼ確実ですが、「Lambda が呼ばれていない」ことも確かめたくなりました。

まず `aws amplifygen3 logs get --log-type access` でアクセスログを見ました（環境ごとに `logs-config edit` で有効にする必要があります）。パス、ステータス、`cache_status`、オリジンの応答時間などは記録されていますが、static と compute のどちらが返したかを示す項目はありませんでした。

次に runtime ログです。このアプリの Lambda 関数は自分のアカウントには見当たらず、CloudWatch Logs にあるのはアプリの標準出力を集めたロググループだけでした。Lambda が呼び出しのたびに出す `START` や `REPORT` の行は無く、Nitro はリクエストを受けても何も出力しないので、サーバーの起動と停止の行しか残っていません。

そこで、Nitro に届いたリクエストを 1 行ずつ出力するランタイムプラグインを足しました。

```ts
// server/plugins/request-log.ts
import { definePlugin } from 'nitro';

export default definePlugin((nitroApp) => {
  nitroApp.hooks.hook('request', (event) => {
    const url = new URL(event.req.url);
    console.log(`[request] ${event.req.method} ${url.pathname}${url.search}`);
  });
});
```

```ts
// vite.config.ts（抜粋）
nitro({ preset: 'node-server', plugins: ['./server/plugins/request-log.ts'] })
```

Nitro の `request` フックは、Nitro が `public/` のファイルを返す処理より前に呼ばれます。手元で `node .output/server/index.mjs` を起動して試すと、`/assets/*.js` へのリクエストもログに出ました。これで、Lambda 上の Nitro に届いたリクエストは runtime ログに残ります。

比較のために、ビルドスクリプトに全パスを compute に送る構成（前回と同じ形）も出せるオプションを付けて、同じコードを 2 つの構成でデプロイしました。

1 つ注意があって、ハッシュ付きのアセットで比べるとキャッシュが邪魔をします。`/assets/` のルートには `immutable` を付けたので、一度キャッシュに載るとデプロイをまたいでも残り、URL にクエリ文字列を付けても Hit のままでした。これではキャッシュが返したのか static が返したのか区別できません。そこで `public/robots.txt` を置いて比べました。`/assets/` の外のファイルは `cacheControl` を書いていない全パス用のルートに当たり、直前で見たとおり `no-cache` で返るので、毎回 Miss になります。

`robots.txt` に GET と HEAD を 3 回ずつ、計 6 回リクエストした結果です。

| | すべて Nitro（前回の構成） | static 優先（今回の構成） |
| --- | --- | --- |
| `x-amplify-cache` | 6 回とも Miss | 6 回とも Miss |
| runtime ログの `[request] GET /robots.txt`[^head] | 6 行 | 0 行 |
| `etag`[^etag] | `"17-ZZkC…"` | `"5e0bd1c2…"` |
| `content-type` | `text/plain; charset=utf-8` | `text/plain` |

前回の構成では、キャッシュに無ければ毎回 Lambda が呼ばれています。今回の構成では、同じように毎回 Miss なのに、ログには 1 行も出ていません。[^nope]

存在しないアセットでも差が出ました。`/assets/nope.js` は、前回の構成ではリクエストのたびに Lambda まで届いて Nitro が 404 を返していました。今回の構成では `/assets/` のルートに `fallback` を付けていないので、static がそのまま `text/plain` の 404 を返し、Lambda は呼ばれません。

### fallback でクエリ文字列は落ちないか

Nuxt アダプタのコードを読み返していたとき、気になるコメントを見つけました。サーバーハンドラ用のルートを static 優先のルートより前に置いている理由として、次のように書かれています。

[nuxt/src/manifest-generator.ts#L68-L84](https://github.com/aws-amplifygen3/amplifygen3/blob/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L68-L84):

```ts raw_url=https://raw.githubusercontent.com/aws-amplifygen3/amplifygen3/f8dc3722592a69d1e95258f13d839c4152f6adeb/packages/adapters/js/packages/nuxt/src/manifest-generator.ts#L68-L84

```

fallback 経由で compute に届くリクエストは、プラットフォームがクエリ文字列を付けずに渡すことがある、という意味に読めます。TanStack Router は検索パラメータをよく使うので、`/?page=2` の `?page=2` が Nitro に届かないと困ります。

そこで、リクエストのログにクエリ文字列も出すようにして（上のプラグインの `${url.search}` の部分です）、今回の構成で確かめました。

```text
[request] GET /?probe=root1
[request] GET /nope?probe=nope1
```

`/?probe=root1` も `/nope?probe=nope1` も、クエリ付きで Nitro に届いていました。同時に送った `/robots.txt?probe=r1` は static が返したので、ログには出ていません。少なくとも今回のように、`target` が static で `fallback` が compute のルートでは、クエリは落ちませんでした。

ただ、Nuxt のコメントが想定しているルートは少し形が違います。Nuxt で `routeRules` に `'/**': { headers: { ... } }` を書くと、アダプタは次のルートを出力します。

```json
{
  "source": "^/.*$",
  "target": { "kind": "static" },
  "headers": { "x-frame-options": "DENY" },
  "fallback": { "kind": "compute", "computeName": "default" }
}
```

今回の全パス用ルートに `headers` が付いただけの形です。Nuxt アダプタは、API のハンドラ（`server/api/**` など）がこのルートを通らないように、それらを compute に直接送るルートを前に置いています。

そこで、全パス用ルートに `headers: { "x-static-edge": "catch-all" }` を付けた構成もデプロイし、GET と POST の両方で試しました。

```text
[request] GET /?probe=h-get1
[request] POST /?probe=h-post1
[request] GET /nope?probe=h-get2
[request] POST /nope?probe=h-post2
```

`headers` があっても、POST でも、クエリは Nitro に届きました。レスポンスには static から返ったものにも Nitro から返ったものにも `x-static-edge: catch-all` が付いていて、ヘッダーのルートとしても機能しています。どういう条件でクエリが落ちるのかは、今回の検証では分かりませんでした。以前の挙動について書かれたコメントなのかもしれません。検索パラメータに頼るページを static 優先のルートの後ろに置くときは、念のため自分の構成で確かめておくのがよさそうです。

## おわりに

`contributeServer` でサーバーを詰め、マニフェストを自分で書くだけで、静的ファイルは Amplify の static から、ページは Lambda 上の Nitro から返す構成が作れました。書いたのは数十行のスクリプトと、ルートを 2 本並べたマニフェストだけです。

やってみて分かったのは、static に移すだけでは不十分で、キャッシュの指定まで自分で書く必要があるということです。`cacheControl` を書かないと `no-cache` になり、前回の Nitro 任せの構成よりキャッシュが効かなくなります。公式アダプタがどう書いているかを読んでおいて助かりました。

一方で、前回の構成でもアセットは 2 回目以降キャッシュから返っていたので、Lambda が呼ばれるのはキャッシュに無いときだけです。今回の構成で減らせるのは、キャッシュに無いときと、存在しないファイルへのリクエストの分になります。

TanStack Start の公式対応（Issue #67）が出たら、どんなマニフェストを書くのか見比べてみたいと思います。

[^nope]: 同じ時間に `/nope` にもリクエストを送っていて、そちらは runtime ログに 1 行出ています。ログが取れていないわけではありません。

[^head]: Lambda 側のログでは、HEAD のリクエストも GET として記録されていました。前回の構成の 6 行も、すべて `GET` になっています。

[^etag]: `"17-…"` は Nitro が付ける形式です。static の `"5e0bd1c2…"` は 32 桁の 16 進数で、`robots.txt` の MD5 と一致していました。
