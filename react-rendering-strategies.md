# React Rendering Strategies

A concise comparison of rendering models using the same React component.

## Shared component

All examples render this component:

```jsx
// App.jsx
export default function App() {
  return (
    <main>
      <h1>Hello, React</h1>
      <button onClick={() => alert("Clicked")}>Click me</button>
    </main>
  );
}
```

## At a glance

| Strategy          | HTML generation                   | Main React API                            | Client entry point             |
| :---------------- | :-------------------------------- | :---------------------------------------- | :----------------------------- |
| **CSR**           | Browser, at runtime               | `createRoot`                              | `createRoot`                   |
| **SSR**           | Server, per request               | `renderToString`                          | `hydrateRoot`                  |
| **SSG**           | Build time                        | `renderToString` / `renderToStaticMarkup` | `hydrateRoot` (if interactive) |
| **ISR**           | Build time + revalidation         | No dedicated React API                    | `hydrateRoot` (if interactive) |
| **Streaming SSR** | Server, progressively per request | `renderToPipeableStream`                  | `hydrateRoot`                  |

## 1. CSR --- Client-Side Rendering

The browser downloads the JavaScript and renders the React tree into an
empty root.

```jsx
// client.jsx
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(<App />);
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <body>
    <div id="root"></div>
    <script type="module" src="/client.jsx"></script>
  </body>
</html>
```

**Flow:** `HTML shell → JavaScript → createRoot() → UI`

---

## 2. SSR --- Server-Side Rendering

The server renders HTML for each request. The browser hydrates that HTML
to make it interactive.

```jsx
// server.jsx
import { renderToString } from "react-dom/server";
import App from "./App";

app.get("/", (req, res) => {
  const appHTML = renderToString(<App />);

  res.send(`
    <!doctype html>
    <html>
      <body>
        <div id="root">${appHTML}</div>
        <script type="module" src="/client.jsx"></script>
      </body>
    </html>
  `);
});
```

```jsx
// client.jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(document.getElementById("root"), <App />);
```

**Flow:** `Request → renderToString() → HTML response → hydrateRoot()`

---

## 3. SSG --- Static Site Generation

The server renders the page at build time. The resulting HTML file is
served as a static asset.

```jsx
// build.jsx
import { renderToString } from "react-dom/server";
import { writeFileSync } from "node:fs";
import App from "./App";

const appHTML = renderToString(<App />);

const documentHTML = `
  <!doctype html>
  <html>
    <body>
      <div id="root">${appHTML}</div>
      <script type="module" src="/client.jsx"></script>
    </body>
  </html>
`;

writeFileSync("dist/index.html", documentHTML);
```

```jsx
// client.jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(document.getElementById("root"), <App />);
```

**Flow:** `Build → renderToString() → HTML file → serve → hydrateRoot()`

> For non-interactive HTML, `renderToStaticMarkup()` can be used
> instead. Its output is not intended for hydration.

---

## 4. ISR --- Incremental Static Regeneration

ISR is a caching and regeneration strategy, not a React rendering API.
The server serves a cached static result and regenerates it when the
revalidation interval expires.

```jsx
// server.jsx
import { renderToString } from "react-dom/server";
import App from "./App";

let cachedHTML;
let generatedAt = 0;

const REVALIDATE_MS = 60_000;

async function getPageHTML() {
  if (!cachedHTML || Date.now() - generatedAt > REVALIDATE_MS) {
    const appHTML = renderToString(<App />);

    cachedHTML = `
      <!doctype html>
      <html>
        <body>
          <div id="root">${appHTML}</div>
          <script type="module" src="/client.jsx"></script>
        </body>
      </html>
    `;

    generatedAt = Date.now();
  }

  return cachedHTML;
}

app.get("/", async (req, res) => {
  res.send(await getPageHTML());
});
```

```jsx
// client.jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(document.getElementById("root"), <App />);
```

**Flow:** `Cached HTML → serve → revalidate → regenerate → update cache`

> This is a minimal time-based cache example, not a complete production
> ISR implementation. Production systems also need concurrency control,
> error handling, and a defined cache-update policy.

---

## 5. Streaming SSR

The server streams the rendered document progressively instead of
waiting for the entire HTML string.

```jsx
// server.jsx
import { renderToPipeableStream } from "react-dom/server";
import App from "./App";

function Document() {
  return (
    <html>
      <body>
        <div id="root">
          <App />
        </div>
        <script type="module" src="/client.jsx"></script>
      </body>
    </html>
  );
}

app.get("/", (req, res) => {
  let didError = false;

  const { pipe, abort } = renderToPipeableStream(<Document />, {
    onShellReady() {
      res.statusCode = didError ? 500 : 200;
      res.setHeader("Content-Type", "text/html; charset=utf-8");
      pipe(res);
    },
    onShellError(error) {
      console.error(error);
      res.statusCode = 500;
      res.end("Server rendering error");
    },
    onError(error) {
      didError = true;
      console.error(error);
    },
  });

  req.on("close", abort);
});
```

```jsx
// client.jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(document.getElementById("root"), <App />);
```

**Flow:**
`Request → renderToPipeableStream() → HTML stream → hydrateRoot()`

> Streaming becomes especially useful with `Suspense`, which allows
> parts of the UI to be streamed as they become ready.

---

## React API reference

### `createRoot()`

- **Environment:** Client
- **Purpose:** Creates a React root for client-side rendering.

### `hydrateRoot()`

- **Environment:** Client
- **Purpose:** Attaches React to existing server-generated HTML and makes it interactive.

### `renderToString()`

- **Environment:** Server / Build
- **Purpose:** Renders a React tree into an HTML string.

### `renderToStaticMarkup()`

- **Environment:** Server / Build
- **Purpose:** Renders a React tree into static HTML that cannot be hydrated.

### `renderToPipeableStream()`

- **Environment:** Node.js server
- **Purpose:** Streams server-rendered HTML progressively.

---

## Mental model

Think of each API in terms of what it does:

- **`createRoot`** — Render from scratch.
- **`hydrateRoot`** — Attach React to existing HTML.
- **`renderToString`** — Render to an HTML string.
- **`renderToStaticMarkup`** — Generate static, non-hydratable HTML.
- **`renderToPipeableStream`** — Stream HTML progressively.
- **ISR** — Cache, revalidate, and regenerate pages.

**Important:** React provides rendering APIs. The HTTP server, build process, file generation, caching, and revalidation are application or framework responsibilities.
