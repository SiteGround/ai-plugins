# Framework notes

The hosting installs the dependencies, runs `scripts.build` when it exists, then runs `scripts.start` with the port in `PORT`. Whatever the framework, that is the contract: a start script that serves the app on `PORT`.

## Express, Fastify, Koa and plain Node.js

```json
{ "scripts": { "start": "node server.js" } }
```

Listen on `process.env.PORT`:

```js
app.listen(process.env.PORT || 3000);
```

## Next.js

```json
{ "scripts": { "build": "next build", "start": "next start" } }
```

`next start` reads `PORT` on its own. Keep `next` in `dependencies`. A static export (`output: 'export'`) has no server, so treat it like the Vite case below.

## Vite (React, Vue, Svelte) and other static builds

`vite build` writes static files to `dist`, which need a server to run. Add one that has no dependencies, so nothing extra has to be installed at run time:

```json
{ "scripts": { "build": "vite build", "start": "node server.js" } }
```

```js
// server.js: serves the built app from dist, and index.html for any other path.
const http = require('http');
const fs = require('fs');
const path = require('path');

const root = path.join(__dirname, 'dist');
const types = { '.html': 'text/html', '.js': 'text/javascript', '.css': 'text/css', '.svg': 'image/svg+xml', '.png': 'image/png', '.json': 'application/json', '.ico': 'image/x-icon' };

http.createServer(async (req, res) => {
  let file = path.join(root, 'index.html');
  try {
    const requested = path.join(root, path.normalize(decodeURIComponent(req.url.split('?')[0])));
    // Asynchronous, so other requests are served while this one waits for the disk.
    if (requested.startsWith(root) && (await fs.promises.stat(requested)).isFile()) {
      file = requested;
    }
  } catch {
    // A missing file or a malformed address gets the app's index.html.
  }
  res.writeHead(200, { 'Content-Type': types[path.extname(file)] || 'application/octet-stream' });
  fs.createReadStream(file).pipe(res);
}).listen(process.env.PORT || 3000);
```

If `package.json` has `"type": "module"`, name the file `server.cjs` and start it with `node server.cjs`.

## Nuxt, SvelteKit, Astro, Remix and others

Use the framework's Node.js server output: Nuxt's `.output/server/index.mjs`, SvelteKit's `adapter-node`, Astro's `@astrojs/node` in standalone mode, or Remix's `remix-serve`. Point `scripts.start` at it. Each of them reads `PORT`.

## A project inside a monorepo

Pack the directory of the app you are deploying, the one with its own `package.json`, start script and dependencies. A workspace package that depends on its siblings through the workspace won't install on its own; tell the user before you try.
