# Third-party notices

graph's installer includes software made by others. Each part stays under its own licence, listed here. graph's own code is not open source; see [TERMS.md](TERMS.md).

This list is generated directly from graph 0.4.0's production build (server, launcher, UI bundle, grammars, and bundled runtimes; dev/test tools are not shipped). Full copyright notices and licence texts travel with every install in `THIRD-PARTY-NOTICES.txt`, `runtime\LICENSE.txt`, `claude\LICENSE.md`, and `NOTICES\`.

## Anthropic software (proprietary)

When you choose Claude Code agents, graph runs them through Anthropic's Claude Agent SDK. Two parts of it are shipped unmodified:

| Component | Version | Shipped as |
|---|---|---|
| Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`) | 0.3.322 | JavaScript bundled into `app\server.mjs` |
| Claude Agent SDK native program (`@anthropic-ai/claude-agent-sdk-win32-x64`) | 0.3.322 | `claude\claude.exe` and `claude\LICENSE.md` |

> © Anthropic PBC. All rights reserved. Use is subject to the Legal Agreements outlined here:
> https://code.claude.com/docs/en/legal-and-compliance

These components are not covered by graph's terms and are not licensed to you by graph's author. Your use of them is subject to Anthropic's agreements and to the terms of the Anthropic account you sign in with.

## Node.js runtime

| Component | Version | Licence |
|---|---|---|
| Node.js (`runtime\node.exe`, official Windows x64 build) | 24.16.0 | MIT, plus the licences of the libraries built into Node.js |

Node.js is © OpenJS Foundation and Node.js contributors. Its full `LICENSE` file (including V8, libuv, OpenSSL, ICU, zlib, and others) is shipped beside `node.exe` in `runtime\LICENSE.txt` and published at https://github.com/nodejs/node/blob/v24.16.0/LICENSE.

## BusyBox-w32 (GPL-2.0-only)

| Component | Version | Licence |
|---|---|---|
| BusyBox-w32 (`app\box\busybox64u.exe`) | 1.39.0-FRP-6354-g5f09fb446 | GPL-2.0-only |

Used as the shell inside Windows AppContainer boxed agent sessions. The full GPLv2 licence text (`NOTICES\busybox\COPYING-busybox.txt`), version metadata (`NOTICES\busybox\BUSYBOX-VERSION.json`), and exact corresponding source archive (`NOTICES\busybox\busybox-w32-FRP-6354-g5f09fb446.tar.gz`) are shipped with every installation.

## Bundled local inference binaries

Optional local GGUF inference runs in separate loopback-only processes under `app\local\`:

| Component | Shipped as | Licence / Notice |
|---|---|---|
| Cortex (`cortex-server.exe`) | `app\local\cortex-server.exe` | See `NOTICES\cortex\LICENSE` |
| MultiSlice (`multislice.exe`) | `app\local\multislice.exe` | graph companion scheduler |
| Ternary-rs (`bitnet-serve.exe`, when bundled) | `app\local\bitnet-serve.exe` | See `NOTICES\ternary-rs\LICENSE` |
| Microsoft DirectML (`DirectML.dll`) | `app\local\DirectML.dll` | Microsoft DirectML Redistributable (used by ONNX Runtime DML GPU acceleration) |

## External tools (not bundled)

Git for Windows, the GitHub CLI (`gh`), and Google Antigravity CLI (`agy`) are **not** bundled into graph. If you use them, you install them from their respective publishers and their own terms and licences apply.

## npm packages bundled into graph

Counts: **91 MIT**, **12 BSD-2-Clause**, **5 ISC**, **2 Apache-2.0**, **1 BSD-3-Clause**, **1 MPL-2.0** (112 open-source packages), plus the 2 Anthropic SDK components above.

### MIT

**In graph's server & grammars** (`app\server.mjs`, `app\grammars\`): @hono/node-server 2.1.1, @modelcontextprotocol/sdk 1.30.1, @vscode/tree-sitter-wasm 0.3.1, ajv 8.20.0, ajv-formats 3.0.1, content-type 1.0.5, dom-serializer 2.0.0, dom-serializer 3.2.0, fast-deep-equal 3.1.3, hono 4.13.9, htmlparser2 10.1.0, json-schema-traverse 1.0.0, web-tree-sitter 0.27.0, ws 8.22.0, zod 4.6.5.

**In graph's window** (`app\web\`): bail 2.0.2, ccount 2.0.1, comma-separated-tokens 2.0.3, decode-named-character-reference 1.3.0, devlop 1.1.0, escape-string-regexp 5.0.0, estree-util-is-identifier-name 3.0.0, extend 3.0.2, hast-util-to-jsx-runtime 2.3.6, hast-util-whitespace 3.0.0, html-url-attributes 3.0.1, inline-style-parser 0.2.7, is-plain-obj 4.1.0, longest-streak 3.1.0, markdown-table 3.0.4, mdast-util-find-and-replace 3.0.3, mdast-util-from-markdown 2.1.0, mdast-util-gfm 3.1.0, mdast-util-gfm-autolink-literal 2.0.1, mdast-util-gfm-footnote 2.1.0, mdast-util-gfm-strikethrough 2.0.1, mdast-util-gfm-table 2.0.0, mdast-util-gfm-task-list-item 2.0.0, mdast-util-phrasing 4.1.0, mdast-util-to-hast 13.2.1, mdast-util-to-markdown 2.2.0, mdast-util-to-string 4.0.0, micromark 4.0.3, micromark-core-commonmark 2.0.4, micromark-extension-gfm 3.0.0, micromark-extension-gfm-autolink-literal 2.1.0, micromark-extension-gfm-footnote 2.1.0, micromark-extension-gfm-strikethrough 2.1.0, micromark-extension-gfm-table 2.1.2, micromark-extension-gfm-tagfilter 2.0.0, micromark-extension-gfm-task-list-item 2.1.0, micromark-factory-destination 2.0.1, micromark-factory-label 2.0.1, micromark-factory-space 2.1.0, micromark-factory-title 2.0.1, micromark-factory-whitespace 2.0.1, micromark-util-character 2.1.1, micromark-util-chunked 2.0.1, micromark-util-classify-character 2.0.1, micromark-util-combine-extensions 2.0.1, micromark-util-decode-numeric-character-reference 2.0.2, micromark-util-decode-string 2.0.1, micromark-util-edit-map 1.0.0, micromark-util-encode 2.0.1, micromark-util-html-tag-name 2.0.1, micromark-util-normalize-identifier 2.0.1, micromark-util-resolve-all 2.0.1, micromark-util-sanitize-uri 2.0.1, micromark-util-subtokenize 2.1.0, property-information 7.2.0, react 19.3.0, react-dom 19.3.0, react-markdown 10.1.0, remark-gfm 4.0.1, remark-parse 11.0.0, remark-rehype 11.1.2, scheduler 0.28.0, space-separated-tokens 2.0.2, style-to-js 1.1.21, style-to-object 1.0.14, trim-lines 3.0.1, trough 2.2.0, unified 11.0.5, unist-util-is 6.0.1, unist-util-position 5.0.0, unist-util-stringify-position 4.0.0, unist-util-visit 5.1.0, unist-util-visit-parents 6.0.2, vfile 6.0.3, vfile-message 4.0.3, zwitch 2.0.4.

### BSD-2-Clause

**In graph's server & grammars** (`app\server.mjs`, `app\grammars\`): css-select 7.0.0, css-what 8.1.0, domelementtype 2.3.0, domelementtype 3.0.0, domhandler 5.0.3, domhandler 6.0.1, domutils 3.2.2, domutils 4.1.2, entities 4.5.0, entities 7.0.1, entities 9.0.0, nth-check 3.0.1.

### ISC

**In graph's server & grammars** (`app\server.mjs`, `app\grammars\`): boolbase 2.0.0, linkedom 0.18.15, uhyphen 0.2.0, zod-to-json-schema 3.25.2.

**In graph's window** (`app\web\`): @ungap/structured-clone 1.4.0.

### Apache-2.0

**In graph's server & grammars** (`app\server.mjs`, `app\grammars\`): @mozilla/readability 0.6.0, cssomnom 0.1.13.

### BSD-3-Clause

**In graph's server & grammars** (`app\server.mjs`, `app\grammars\`): fast-uri 3.1.8.

### MPL-2.0

@terrastruct/d2 0.1.33 (window), the D2 diagram renderer, © Terrastruct, Inc. It is shipped unmodified. Its source code is available at https://github.com/terrastruct/d2 and in the npm package `@terrastruct/d2`. The Mozilla Public License 2.0 is at https://mozilla.org/MPL/2.0/.

## Full licence texts

Every installed copy of graph ships:
- `THIRD-PARTY-NOTICES.txt` — full copyright notices and licence texts for all bundled npm packages, tree-sitter grammars, D2 (MPL-2.0), and Anthropic SDK.
- `runtime\LICENSE.txt` — the full Node.js `LICENSE` file.
- `claude\LICENSE.md` — Anthropic's Claude Agent SDK licence file.
- `NOTICES\busybox\` — BusyBox-w32's GPL-2.0 licence text and complete corresponding source archive.
- `NOTICES\cortex\LICENSE` and `NOTICES\ternary-rs\LICENSE` — local engine licence files.
- `TERMS.md` and `NOTICES.md` — graph's terms of use and this summary.
