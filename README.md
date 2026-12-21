<div align="center">
  <img src="assets/mascot.png" width="240" alt="The Pooka mascot wearing pixel sunglasses">
</div>

# Awesome Pooka

A curated list of libraries, tools, and things to read for [Pooka](https://pooka.run/), a statically typed language for the BEAM.

## Contents

- [Start here](#start-here)
- [Web and data](#web-and-data)
- [Databases and pooling](#databases-and-pooling)
- [Background work and storage](#background-work-and-storage)
- [Testing and observability](#testing-and-observability)
- [Developer tools](#developer-tools)
- [Editors](#editors)
- [Writing](#writing)
- [Contributing](#contributing)

## Start here

- [Pooka compiler](https://github.com/pooka-lang/pooka) — Compiler, formatter, test runner, and language server.
- [Language tour](https://pooka.run/tour/) — A hands-on introduction to the language.
- [Cookbook](https://pooka.run/cookbook/) — Practical examples for testing, OTP, and BEAM interop.
- [Package directory](https://pooka.run/packages/) — Browse Pooka packages published on Hex.
- [Standard library](https://hex.pm/packages/pooka_stdlib) — Collections, I/O, filesystem utilities, and more.
- [Pooka OTP](https://hex.pm/packages/pooka_otp) — Typed processes, supervision, state machines, and ETS.

## Web and data

- [Hotspur](https://hex.pm/packages/hotspur) — Web framework built on Whiplash.
- [Brochure](https://hex.pm/packages/brochure) — Generate OpenAPI 3.1 documents from request schemas.
- [Cookiejar](https://hex.pm/packages/cookiejar) — Browser sessions with signed cookies, optional server-side storage, and CSRF protection.
- [Feedbag](https://hex.pm/packages/feedbag) — Generate RSS and Atom feeds and sitemaps.
- [Formdata](https://hex.pm/packages/formdata) — Stream multipart uploads with disk and size limits.
- [Hiccup](https://hex.pm/packages/hiccup) — Render HTTP API errors as RFC 9457 problem details.
- [Keystone](https://hex.pm/packages/keystone) — Password hashing and signed, expiring tokens.
- [Megaphone](https://hex.pm/packages/megaphone) — Topic pub/sub for processes, server-sent events, and WebSockets.
- [Porch](https://hex.pm/packages/porch) — Trusted proxy headers and default security headers.
- [Shapely](https://hex.pm/packages/shapely) — Validate JSON against JSON Schema.
- [Socklet](https://hex.pm/packages/socklet) — TCP and TLS sockets with STARTTLS and ALPN.
- [Ushers](https://hex.pm/packages/ushers) — Concurrency, timeout, and request body limits for HTTP handlers.

- [Whiplash](https://hex.pm/packages/whiplash) — HTTP and WebSocket server for Pooka.
- [Pooka HTTP](https://hex.pm/packages/pooka_http) — HTTP request and response types.
- [Pooka HTTP Client](https://hex.pm/packages/pooka_httpc) — Send HTTP requests from Pooka.
- [Pooka JSON](https://hex.pm/packages/pooka_json) — Read and write JSON.
- [Jinks](https://hex.pm/packages/jinks) — Static site generator with themes and a development server.
- [Marksy](https://hex.pm/packages/marksy) — Markdown parsing and HTML rendering with front matter support.
- [Tome](https://hex.pm/packages/tome) — Read TOML configuration.
- [Tuck](https://hex.pm/packages/tuck) — Template rendering for text and HTML.

## Databases and pooling

- [Mywire](https://hex.pm/packages/mywire) — Typed MySQL client with bound parameters and pooled connections.
- [Norman](https://hex.pm/packages/norman) — Typed relational models, queries, and associations with a SQLite adapter.
- [Norman Drivers](https://hex.pm/packages/norman_drivers) — PostgreSQL and MySQL adapters for Norman.
- [Pgwire](https://hex.pm/packages/pgwire) — Typed PostgreSQL client with supervised pools and transactions.
- [Poolside](https://hex.pm/packages/poolside) — Typed resource pools with exclusive leases and bounded queues.
- [Sqliter](https://hex.pm/packages/sqliter) — Access SQLite from Pooka.

## Background work and storage

- [Chore](https://hex.pm/packages/chore) — Durable SQLite job queue for delayed, recurring, and retried work.
- [Keepsake](https://hex.pm/packages/keepsake) — Store uploads on disk or in an S3-compatible bucket.
- [Mailbag](https://hex.pm/packages/mailbag) — Render, queue, and deliver email with a local preview outbox.

## Testing and observability

- [Poke](https://hex.pm/packages/poke) — Assertions, property tests, and snapshot review.
- [Loggit](https://hex.pm/packages/loggit) — Structured logging on Erlang/OTP Logger.
- [Mishap](https://hex.pm/packages/mishap) — Group and store sanitised application errors.
- [Ticktock](https://hex.pm/packages/ticktock) — Request timelines and Server-Timing headers.
- [Tattle](https://hex.pm/packages/tattle) — Emit telemetry events and attach handlers.

## Developer tools

- [Arglet](https://hex.pm/packages/arglet) — Parse command-line arguments.
- [Aster](https://hex.pm/packages/aster) — Build Erlang abstract forms and compile them to BEAM.
- [Clay](https://hex.pm/packages/clay) — Build C11 source from a typed syntax tree.
- [Comma](https://hex.pm/packages/comma) — Read and write CSV.
- [Crayons](https://hex.pm/packages/crayons) — Terminal colours that respect terminal settings.
- [Cube](https://hex.pm/packages/cube) — Build QBE intermediate language for native code.
- [Curtain](https://hex.pm/packages/curtain) — Watch directories and report settled file changes.
- [Envolve](https://hex.pm/packages/envolve) — Read typed environment variables and dotenv files.
- [Errie](https://github.com/peregrinefinch/errie) — Render source diagnostics with labels, carets, and notes.
- [Lexie](https://hex.pm/packages/lexie) — Generate lexers from a TOML grammar.
- [Parsie](https://hex.pm/packages/parsie) — Generate parsers and syntax trees from a TOML grammar.
- [Plurally](https://hex.pm/packages/plurally) — Pluralisation, singularisation, and naming conventions.
- [Setup Pooka](https://github.com/peregrinefinch/setup-pooka) — Install Pooka in GitHub Actions.
- [Wasp](https://hex.pm/packages/wasp) — Build WebAssembly 3.0 modules as text or binary.

## Editors

- [Zed](https://github.com/pooka-lang/pooka-zed) — Highlighting, outlines, and language server integration.
- [VS Code](https://github.com/pooka-lang/pooka-vscode) — Syntax highlighting and language server integration.
- [Neovim](https://github.com/pooka-lang/pooka-nvim) — Tree-sitter highlighting with a regex fallback.
- [Emacs](https://github.com/pooka-lang/pooka-emacs) — Syntax highlighting and Eglot setup.
- [Tree-sitter grammar](https://github.com/pooka-lang/tree-sitter-pooka) — Pooka parser and editor queries.

## Writing

- [Pinch of Me](https://pinchof.me/) — Peregrine Finch’s blog on building Pooka, writing libraries, and working on the BEAM.

## Contributing

Have a resource to share? See [CONTRIBUTING.md](CONTRIBUTING.md).
