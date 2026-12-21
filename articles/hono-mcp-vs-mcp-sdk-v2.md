---
title: '@hono/mcp は役目を終えたか：MCP SDK v2 と比較して分かった使い分け'
emoji: '🔥'
type: 'tech' # tech: 技術記事 / idea: アイデア
topics: ['Hono', 'MCP', 'TypeScript', 'zod']
published: true
---

:::message

この記事はClaudeと共同で執筆しています。

:::

この記事は [Hono Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hono) の21日目の記事です。

Hono で MCP サーバーを作るなら、これまでは [`@hono/mcp`](https://www.npmjs.com/package/@hono/mcp) を使うのが定番でした。ところが、公式の MCP TypeScript SDK の v2 には、Hono 用のパッケージ [`@modelcontextprotocol/hono`](https://www.npmjs.com/package/@modelcontextprotocol/hono) が入っています。

では、`@hono/mcp` はもう要らないのでしょうか。両方を読んで、実際に動かして確かめました。

<!-- ★TODO(本人) 1: この疑問を持ったきっかけ。@hono/mcp を使っていて、または v2 の発表を見て、など。2〜3文 -->

先に結論を書きます。古いクライアント向けにセッションを保つ必要がなく、認可を外部のサービスに任せるなら、新しく作るサーバーは SDK v2 だけで足ります。`@hono/mcp` に残る使いどころは、`@hono/mcp` ならではの機能に頼っている既存のサーバーと、Hono の上に OAuth の認可サーバーまで立てたい場合の2つです。

## 前提：SDK の v1 と v2、2026-07-28 版

公式 SDK は、v1 と v2 でパッケージの形が変わりました。

- **v1:** `@modelcontextprotocol/sdk` の1本に、サーバーとクライアントの両方が入っている。
- **v2:** `@modelcontextprotocol/server`、`/client`、`/core` に分かれた。Hono、Express、Node 向けのつなぎ役も、`/hono`、`/express`、`/node` という別パッケージになった。

SDK v2 のもう1つの違いは、MCP の 2026-07-28 版に対応していることです。SDK の型定義の説明によると、この版では次のような点が変わります。

- リクエストごとに、プロトコルのバージョンなどを `_meta` に入れて送る（1回ずつ完結する）
- 接続の最初に `server/discover` で、サーバーが対応している MCP のバージョンを確かめる
- 変更の通知を `subscriptions/listen` のストリームで受け取る

SDK v1 が対応しているのは 2025-11-25 版までです。この記事では、2026-07-28 版より前の版をまとめて「2025 年版」と呼びます。

## 動作確認環境

| パッケージ | 版 |
|---|---|
| Node.js | 22.24.0 |
| hono | 5.0.4 |
| @hono/mcp | 0.4.1 |
| @modelcontextprotocol/sdk（v1） | 1.32.3 |
| @modelcontextprotocol/server（v2） | 2.6.0 |
| @modelcontextprotocol/hono（v2） | 2.0.2 |
| @modelcontextprotocol/client（v2、確認用） | 2.6.0 |

`@hono/mcp` の peer dependency は今も `@modelcontextprotocol/sdk ^1.32.2` です。つまり `@hono/mcp` は SDK v1 の上で動くパッケージです。

## @hono/mcp が対応していること

`@hono/mcp` が対応しているのは、大きく分けて transport と認証の2つです。

### transport

Hono のルートで、`StreamableHTTPTransport` に `Context` をそのまま渡します。

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StreamableHTTPTransport } from '@hono/mcp'
import { Hono } from 'hono'

const app = new Hono()

app.all('/mcp', async (c) => {
  const server = new McpServer({ name: 'my-mcp-server', version: '1.0.0' })
  const transport = new StreamableHTTPTransport()
  await server.connect(transport)
  return transport.handleRequest(c)
})

export default app
```

`StreamableHTTPTransport` には、次の特徴があります。

- `Accept` ヘッダーの確認は既定で緩い（`strictAcceptHeader: false`）。
- `c.get('auth')` に入れた認証情報を SDK に渡す。
- `sessionIdGenerator` を指定するとセッションを保てる。切れたストリームを再開するための `MemoryEventStore` もある。
- GET のストリームが切れると `onsessiondisconnected` が呼ばれる。

### 認証

認可サーバーを外部に任せる場合は、メタデータを返す `simpleMcpAuthRouter` と、トークンを確かめる `bearerAuth` を使います。`bearerAuth` は、MCP のルートより前に登録します。

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StreamableHTTPTransport, bearerAuth, simpleMcpAuthRouter } from '@hono/mcp'
import { Hono } from 'hono'

const app = new Hono()

// 保護リソースのメタデータを /.well-known/oauth-protected-resource/mcp で返す
app.route(
  '/',
  simpleMcpAuthRouter({
    issuer: 'https://auth.example.com',
    resourceServerUrl: new URL('https://mcp.example.com/mcp'),
  }),
)

// 401 で示すメタデータの場所を、上のルーターに合わせる
const wwwAuthenticateHeader =
  'Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource/mcp"'

// /mcp に Bearer トークンを求める
app.use(
  '/mcp',
  bearerAuth({
    verifyToken: (token) => verifyWithAuthServer(token),
    noAuthenticationHeader: { wwwAuthenticateHeader },
    invalidAuthenticationHeader: { wwwAuthenticateHeader },
  }),
)

app.all('/mcp', async (c) => {
  const server = new McpServer({ name: 'my-mcp-server', version: '1.0.0' })
  const transport = new StreamableHTTPTransport()
  await server.connect(transport)
  return transport.handleRequest(c)
})
```

`verifyWithAuthServer` は、トークンを確かめる自前の処理です。

`bearerAuth` は、401 の `WWW-Authenticate` ヘッダーで、メタデータの場所を既定では `/.well-known/oauth-protected-resource` と示します。一方、`simpleMcpAuthRouter` は `resourceServerUrl` のパスを付けた `/.well-known/oauth-protected-resource/mcp` で返します。そのままでは、クライアントが示された場所を見に行って 404 になります。上の例では、ヘッダーを上書きして場所をそろえています。

Hono の上に認可サーバーまで立てる場合は、`mcpAuthRouter` を使います。`/authorize`・`/token`・`/register`・`/revoke` を持つルーターで、SDK v1 にある Express 用 `mcpAuthRouter` の Hono 版にあたります。次の例では、`ProxyOAuthServerProvider` で外部の認可サーバーに処理を中継しています。

```ts
import { mcpAuthRouter, ProxyOAuthServerProvider } from '@hono/mcp'

const provider = new ProxyOAuthServerProvider({
  endpoints: {
    authorizationUrl: 'https://auth.example.com/authorize',
    tokenUrl: 'https://auth.example.com/token',
  },
  // トークンを確かめて AuthInfo を返す自前の処理
  verifyAccessToken,
  getClient: async (clientId) => ({
    client_id: clientId,
    redirect_uris: ['https://client.example.com/callback'],
  }),
})

app.route('/', mcpAuthRouter({ provider, issuerUrl: new URL('https://mcp.example.com') }))
```

## 実は @modelcontextprotocol/sdk v1 と Hono はそのまま組み合わせられる

`@hono/mcp` を使わなくても、SDK v1 自身に Web 標準の `Request` を受ける `WebStandardStreamableHTTPServerTransport` があります。型定義の説明には、Hono での使い方の例まで載っています。

```ts
import { WebStandardStreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/webStandardStreamableHttp.js'

app.all('/mcp', async (c) => {
  const server = new McpServer({ name: 'my-mcp-server', version: '1.0.0' })
  const transport = new WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined })
  await server.connect(transport)
  return transport.handleRequest(c.req.raw)
})
```

Hono 5 で動かしてみると、後で紹介する 2026-07-28 版の確認でも `@hono/mcp` と同じ結果でした。SDK v1 のままでも、Hono と組み合わせるだけなら `@hono/mcp` がなくても済みます。

## @modelcontextprotocol/server（SDK v2）で書く

SDK v2 では、`@modelcontextprotocol/server` の `createMcpHandler` が HTTP の受け口になりました。Web 標準の `Request` を受けて `Response` を返す `fetch` を持っているので、Hono のルートからそのまま呼べます。

```ts
import { McpServer, createMcpHandler } from '@modelcontextprotocol/server'
import { createMcpHonoApp } from '@modelcontextprotocol/hono'
import * as z from 'zod'

// createMcpHonoApp が入れる parsedBody の型を Hono に教える
declare module 'hono' {
  interface ContextVariableMap {
    parsedBody: unknown
  }
}

// リクエストごとに McpServer を作るファクトリを渡す
const handler = createMcpHandler(() => {
  const server = new McpServer({ name: 'my-mcp-server', version: '1.0.0' })
  server.registerTool(
    'echo',
    { inputSchema: z.object({ a: z.string() }) },
    async (args) => ({ content: [{ type: 'text', text: JSON.stringify(args) }] }),
  )
  return server
})

// 公開するときは、受け付けるホスト名を指定する（後述）
const app = createMcpHonoApp({ allowedHosts: ['mcp.example.com'] })
app.all('/mcp', (c) => handler.fetch(c.req.raw, { parsedBody: c.get('parsedBody') }))

export default app
```

`createMcpHonoApp` は、次の2つを済ませた `Hono` を返します。

- **Host と Origin の検証:** DNS リバインディングへの対策。悪意のあるサイトが、ブラウザ経由で手元の localhost のサーバーにリクエストを送らせる攻撃を防ぐ。
- **JSON の読み込み:** 本文を読んで `c.get('parsedBody')` に入れる。

`@modelcontextprotocol/hono` 自体は MCP を実装しておらず、Hono との間を薄くつなぐだけのパッケージです。実際、素の `new Hono()` で `handler.fetch(c.req.raw)` を呼ぶだけでも動きます。

このコードにたどり着くまでに、つまずく所が3つありました。

### つまずき1：そのまま公開すると 403 になる

`createMcpHonoApp` は自分では待ち受けません。それでも `host` オプションの既定値が `'127.0.0.1'` なので、どこで動かしていても、既定では localhost 用の Host 検証が有効になります。

そのため、オプションなしで Workers などにデプロイすると、`Host: mcp.example.com` のリクエストは `403 Invalid Host` で断られます。公開するときは、上のコードのように `allowedHosts` を指定します。

Origin のほうは、`Origin` ヘッダーの無いリクエストは通し、localhost 以外の Origin は 403 にします。

### つまずき2：Hono 5 では npm install が止まる

`@modelcontextprotocol/hono` の peer dependency は `hono ^4.11.4` です。Hono 5 と一緒に `npm i` すると、`ERESOLVE` で止まって何も入りません。

入れるには `--legacy-peer-deps` を付けるか、`package.json` の `overrides` で解決する必要があります。入れてしまえば、Hono 5.0.4 で問題なく動きました。

ちなみに、`@hono/mcp` の peer は `hono: '*'` なので、Hono 5 でもそのまま入ります。

### つまずき3：TypeScript で `c.get('parsedBody')` が型エラーになる

`createMcpHonoApp()` の戻り値の型はただの `Hono` なので、strict にすると `c.get('parsedBody')` が型エラーになります。上のコードのように `ContextVariableMap` に `parsedBody` を足すと通ります。

`parsedBody` を渡さず、`handler.fetch(c.req.raw)` だけにしても動きます。その場合は `createMcpHandler` が本文を自分で読みます。

## @modelcontextprotocol/sdk v1 は 2026-07-28 版に未対応

各サーバーが 2026-07-28 版に対応しているかを、SDK v2 のクライアントで確かめました。Hono のアプリの `fetch` を直接呼ぶようにして、ネットワークを通さずにつないでいます。

```ts
import { Client, StreamableHTTPClientTransport } from '@modelcontextprotocol/client'

const client = new Client(
  { name: 'check', version: '1.0.0' },
  { versionNegotiation: { mode: { pin: '2026-07-28' } } }, // 'auto' も試す
)
const transport = new StreamableHTTPClientTransport(new URL('http://mcp.example.com/mcp'), {
  fetch: (url, init) => {
    // ネットワークを通さないので Host ヘッダーが付かない。つまずき1の検証のために自分で付ける
    const req = new Request(url, init)
    const headers = new Headers(req.headers)
    headers.set('host', 'mcp.example.com')
    return app.fetch(new Request(req, { headers }))
  },
})
await client.connect(transport)
console.log(await client.callTool({ name: 'echo', arguments: { a: 'x' } }))
```

`pin` は指定した版でしかつながない設定、`'auto'` は 2026-07-28 版を試して、だめなら 2025 年版に戻る設定です。結果はこうなりました。

| サーバー | `pin: '2026-07-28'` | `'auto'` |
|---|---|---|
| SDK v2（`createMcpHandler`） | 2026-07-28 でつながる | 2026-07-28 に決まる |
| `@hono/mcp` 0.4.1 + SDK v1 | `ERA_NEGOTIATION_FAILED` | 2025 年版に戻ってつながる |
| SDK v1 の標準 transport | `ERA_NEGOTIATION_FAILED` | 2025 年版に戻ってつながる |

SDK v2 のサーバーでは、Hono のルートに `MCP-Protocol-Version: 2026-07-28` のリクエストが2回届いていました。最初の `server/discover` と、`tools/call` の分です。

`@hono/mcp` が 2026-07-28 版に対応していないのは、`@hono/mcp` の問題というより、土台の SDK v1 が 2025-11-25 版までしか対応していないからです。SDK v2 のクライアントも既定では 2025 年版で接続する（`versionNegotiation` の既定は `legacy`）ので、すぐ困ることは少ないはずです。

## 比較してみると

| やりたいこと | @hono/mcp（SDK v1） | SDK v2 |
|---|---|---|
| Hono のルートで MCP を受ける | `StreamableHTTPTransport` | `createMcpHandler().fetch` |
| 2026-07-28 版のプロトコル | 未対応 | 対応 |
| 2025 年版でセッションを保つ、切れたストリームを再開する | できる（`sessionIdGenerator`、`MemoryEventStore`） | `createMcpHandler` はステートレスのみ |
| Host と Origin の検証 | `allowedHosts` などで有効にできる（既定はオフ） | `createMcpHonoApp` で既定オン（localhost 用） |
| 本文の大きさの上限 | なし | 4MiB（`createMcpHandler` 自身も持つ） |
| Bearer トークンの検証 | `bearerAuth`（Hono のミドルウェア） | `requireBearerAuth`（`Request` を受ける関数。結果を `handler.fetch` の `authInfo` に渡す） |
| 保護リソースのメタデータを返す | `simpleMcpAuthRouter` | `oauthMetadataResponse` |
| 認可サーバー（authorize・token・register） | `mcpAuthRouter` | 無い |
| Hono 5 で入れる | そのまま入る | `--legacy-peer-deps` などが要る |

いくつか補足します。

- **セッション:** SDK v2 の `createMcpHandler` は、2025 年版のリクエストを1回ずつステートレスに処理する。`Mcp-Session-Id` は返さず、GET は 405 になる。SDK v2 でセッションを持たせる方法も、型定義の説明に載っている。`isLegacyRequest` で振り分けて、`WebStandardStreamableHTTPServerTransport` に渡す方法だ（これは動かしていない）。SDK v1 の標準 transport も、セッションと再開に対応している。
- **Bearer:** SDK v2 の `requireBearerAuth` は Hono のミドルウェアではない。Hono で使うには、小さなミドルウェアを自分で書くことになる。
- **認可サーバー:** SDK v2 の `@modelcontextprotocol/server` と、Express 用の `@modelcontextprotocol/express` の公開物を見た。あったのは、トークンを検証してメタデータを返す部品（リソースサーバー側）だけだった。認可サーバーのエンドポイントを作る部品は無い。SDK v1 にあった `mcpAuthRouter` が無くなっているので、SDK v2 は認可を外部の認可サーバーに任せる前提のようだ。

## SDK v2 へ移行するときの注意点

- **認可サーバーの部品だけ使う場合:** `@hono/mcp` の認証部品は、実行時に SDK v1 のモジュールを読み込む。SDK v2 のサーバーと組み合わせると、SDK v1 と v2 を両方入れることになる。SDK v1 は `hono ^4.11.4` にも依存しているので、Hono 5 の環境では Hono 4 も別に入る。
- **`hono-rate-limiter`:** `@hono/mcp` の peer dependency で、任意扱いになっていない。そのため、`mcpAuthRouter` を使わなくても入る。
- **ツール引数の扱いは変わらない:** SDK v1 でも v2 でも、`McpServer` のハンドラに届く引数からは、スキーマで宣言していないキーが消える。移行しても、ハンドラの書き方を変える必要はなかった。

## では @hono/mcp は役目を終えたか

まとめると、`@hono/mcp` の役目は「Hono で MCP サーバーを動かすためのパッケージ」から、次の2つに絞られたと言えそうです。

- **`@hono/mcp` ならではの機能に頼っている既存のサーバー:** たとえば `Accept` を緩く受ける動き、`c.get('auth')` との連携、`onsessiondisconnected` などだ。こうしたサーバーでは、引き続き `@hono/mcp` が受け口になる。Hono と組み合わせるだけなら、SDK v1 の標準 transport でも足りる。
- **Hono で認可サーバーまで立てたい場合:** `mcpAuthRouter` 相当のものは、SDK v2 には無い。ただし、SDK v1 も一緒に入る。

逆に、古いクライアント向けにセッションを保つ必要がなく、認可を外部のサービスに任せるなら、新しく作るサーバーは SDK v2 だけで足ります。2026-07-28 版に対応しているのも SDK v2 だけです。

<!-- ★TODO(本人) 2: 自分ならどちらを選ぶか、手元のサーバーをどうするか。@hono/mcp が v2 に対応する予定を知っていれば、それも。2〜3文 -->

## 最後に

`@hono/mcp` は、Hono で MCP サーバーを書くときの受け口を用意してくれたパッケージです。公式が Hono 用のパッケージを出した今、使い分けがはっきりしたのは、使う側にとっても分かりやすくなったと感じました。

<!-- ★TODO(本人) 3: 締めのひとこと -->
