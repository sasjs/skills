---
name: sasjs-server
description: Installing, configuring, and running @sasjs/server - the open-source NodeJS wrapper around the SAS binary that provides a REST API, filesystem (SASjs Drive), Stored Program execution, and web app streaming. Covers desktop vs server modes, runtimes (SAS/JS/Python/R), env vars, minting an API token (SASLogon session -> code -> token) plus LDAP, and mock servers. Use when deploying, troubleshooting, or developing against sasjs/server.
---

# @sasjs/server

SASjs Server is an open-source NodeJS wrapper for calling the SAS binary executable. It runs on a real SAS server or a local desktop and provides:

- A filesystem (SASjs Drive) for storing SAS programs and content
- Execution of Stored Programs from a URL (equivalent to SAS 9 Stored Processes / Viya Jobs)
- Web app streaming (serve frontend apps straight from SAS content)
- A REST API with Swagger docs
- Portability: apps built for SASjs Server deploy unchanged to SAS 9 / Viya via @sasjs/cli

## Modes

- **Desktop mode** (`MODE=desktop`, default): single-user, no authentication, no database. CORS enabled by default.
- **Server mode** (`MODE=server`): multi-user with authentication, requires a database (`DB_CONNECT`, `DB_TYPE=mongodb|cosmos_mongodb`). CORS disabled by default - configure `WHITELIST` if enabling.

## Installation

Download the relevant zip from GitHub releases, **verify it before running**: pin a specific release tag (not `latest`), check the published SHA256 checksum, or - better - build from source.

```bash
curl -L https://github.com/sasjs/server/releases/download/R/<asset>.zip > <asset>.zip   # replace R with the pinned release tag
sha256sum <asset>.zip   # compare against the checksum published on the release page
unzip <asset>.zip && ./api-linux
```

[Curl-pipe-bash and blind `latest` downloads are supply-chain risks. Pinning a tag and verifying the checksum also makes your infra reproducible.]

On first run it prompts (unless set as env vars) for the SAS executable path and the filesystem location for Stored Programs/temp files. Docker is also supported (`DockerfileApi`, docker-compose files in the repo).

## Configuration via environment variables

Set in `/etc/environment`, exported, prepended to the command, or in a `.env` file alongside the executable. Key variables:

| Variable | Purpose |
|---|---|
| `MODE` | `desktop` (default) or `server` |
| `SAS_PATH` | Path to `sas.exe` / `sas.sh` |
| `RUN_TIMES` | Comma-separated runtime priority, e.g. `sas,js,py` - options: `sas`, `js`, `py`, `r`. Each needs its path: `SAS_PATH`, `NODE_PATH`, `PYTHON_PATH`, `R_PATH` |
| `SASJS_ROOT` | Working directory: SAS WORK, staged files, drive, config |
| `DRIVE_LOCATION` | Location for files, sasjs packages, `appStreamConfig.json` |
| `PROTOCOL` / `PORT` | `http` (default) or `https` (needs `PRIVATE_KEY`, `CERT_CHAIN`, optional `CA_ROOT`); default port 5000 |
| `SAS_OPTIONS` / `SASV9_OPTIONS` | Extra SAS system options auto-applied to sessions (Windows vs Unix), e.g. `-NOXCMD` |
| `DB_CONNECT` / `DB_TYPE` | MongoDB connection string / type - required for server mode |
| `AUTH_PROVIDERS` + `LDAP_*` | LDAP auth: `LDAP_URL`, `LDAP_BIND_DN`, `LDAP_BIND_PASSWORD`, `LDAP_USERS_BASE_DN`, `LDAP_GROUPS_BASE_DN` |
| `CORS` / `WHITELIST` | CORS is only applied when `CORS=enable`, and only origins in `WHITELIST` (space-separated) receive `Access-Control-Allow-Origin` - an empty whitelist means NO cross-origin calls work |
| `MOCK_SERVERTYPE` / `STATIC_MOCK_LOCATION` | Emulate `sas9`/`sasviya` API responses for frontend testing against a sasjs server (static canned files only - no logic) |

## Developing against the API

- Server type for @sasjs/adapter / CLI targets is `SASJS` (`serverType: 'SASJS'`); auth is token-based.
- The REST API is self-documented via Swagger on the running instance.
- Server-side execution uses `ms_*` macros from @sasjs/core (e.g. `ms_createfile`, `ms_adduser2group`) - services/jobs deployed by the CLI work as on other platforms.
- Repo layout (for contributors): `api/` (Express/TypeScript backend: controllers, routes, middlewares, model), `web/` (frontend), `restClient/` (REST examples), `mongo-seed/` (server-mode DB seed).

### Getting a token

There is no login route under `/SASjsApi`. A client-id-plus-secret call to `/SASjsApi/auth/token` is rejected with `"clientId" is required`, then with `"code" is required`, because that route only exchanges an authorization code. The code comes from a SASLogon session:

1. `GET /` with a cookie jar - sets `XSRF-TOKEN` (and `connect.sid`). The token is not reliably in the HTML, so read the cookie.
2. `POST /SASLogon/login` with `{"username": ..., "password": ...}` and the header `x-xsrf-token: <cookie value>`. The response is a session (`{"loggedIn": true, ...}`), not a token. Skipping step 1 gives `400 Invalid CSRF token!`.
3. `POST /SASLogon/authorize` with `{"clientId": "clientID1"}` (session cookie plus the xsrf header) -> `{"code": ...}`.
4. `POST /SASjsApi/auth/token` with `{"clientId": ..., "code": ...}` -> `{"accessToken": ..., "refreshToken": ...}`.

`scripts/mint-tokens.py` runs the whole chain and writes the pair in the shape the CLI reads from `.env.<target>`:

```
SASJS_URL=https://example.com SASJS_USER=me SASJS_PASS=secret \
  python3 scripts/mint-tokens.py --client clientID1 --out .env.mytarget
```

Two things that waste time when they surprise you:

- **Access tokens are short-lived** (an hour by default on a stock install). An expired one surfaces as `Login callback called. Request failed.` from the CLI - with a zero exit code and no test output - or a plain 401 from any `/SASjsApi` route. Re-mint rather than debugging the deploy.
- **The authorization code is single-use**, and `/SASjsApi/auth/refresh` accepts the refresh token if you want to rotate without a password (payload shape is in the instance's Swagger).

None of this applies in desktop mode (`MODE=desktop`, the default): there is no auth and no header is needed.

## Mock services with the JS runtime (no SAS required)

With `RUN_TIMES=js` (and `NODE_PATH` set), any `.js` file on SASjs Drive is an executable Stored Program - this is how react-seed-app / Data Controller provide **mock backends** for frontend development. **This is full server-side code execution by design.** Treat JS runtime as a privilege boundary:

- Only ever enable `js` in a trusted, local/desktop context (no shared tenancy, no public exposure)
- Restrict Drive write/upload to trusted authors; the auth providers (`AUTH_PROVIDERS`, LDAP) and desktop-only mode (`MODE=desktop`, default) are the guardrails that keep this safe
- Do NOT enable the `js` runtime on a multi-user production server unless Drive auth and upload are locked down

Desktop mode (`MODE=desktop`) has no auth, which makes local mocking trivial - and the lack of auth is exactly why the default JS-runtime trust assumptions hold there.

Writing a JS stored program (docs: https://server.sasjs.io/storedprograms/#js-programs):

- Server 8.0.0 publishes `fs` on `globalThis` and provides lexical bindings such as `_program`, `weboutPath`, `_SASJS_TOKENFILE`, `_SASJS_WEBOUT_HEADERS`, `_SASJS_USERNAME` / `_SASJS_USERID` / `_SASJS_DISPLAYNAME`, `_METAPERSON`, `_METAUSER`, and `SASJSPROCESSMODE`. Programs can declare `const fs = require('fs')`; check older runtime versions before relying on this.
- Output: assign a JSON **string** to `_webout` (e.g. `_webout = JSON.stringify({...})`); it is written back only if non-empty.  `console.log()` output is returned in the response `log` (like a SAS log).  Custom response headers can be written as lines to the `_SASJS_WEBOUT_HEADERS` file.
- Mimic real services by including the standard SASjs automatic fields in the JSON: `_PROGRAM` (from `_program`), `SYSDATE` / `SYSTIME` (format `DDMMMYY` / `HH:mm`), `_METAUSER`, `SASJSPROCESSMODE`.
- URL/body parameters arrive as `const <name> = \`<value>\`` strings.
- Input tables can arrive as inline CSV parameters or multipart uploads. On hosts with a suitable `@sasjs/utils` prelude, `webout('FETCH')` parses both and returns an object of table names to arrays of typed rows; verify the host's embedded utils version. For example, Server 8.0.0 embeds utils 4.13.0, which predates the trailing-CRLF/blank-record fixes in utils 4.13.1 and 4.13.2. An app-level utils dependency does not upgrade the host prelude.
  - On Server 8.0.0, `_WEBIN_FILEREF<n>` is a session-local staged path string; `_WEBIN_NAME<n>` is the multipart field name and `_WEBIN_FILENAME<n>` the original filename. Use `fs.readFileSync(_WEBIN_FILEREF1, 'utf8')` for text, or omit the encoding for byte-preserving binary reads. `_WEBIN_FILE_COUNT` is always present, including zero without uploads; unnumbered aliases exist only when a first file exists. Paths last only for the session.
  - Earlier Server releases such as 7.27.1 supplied file contents as a Buffer, and did not create the count when no files were uploaded. Check the deployed Server version before choosing the contract: `.toString('utf8')` on an 8.0.0 path returns the path, not the contents. Browser mock input bindings may differ.
  - These bindings are lexical variables, not properties reliably accessible through `this` or `globalThis`; use a `typeof _WEBIN_FILEREF1` guard for a known index. Do not evaluate attacker-influenced code to look up a dynamic binding. Server FETCH reads uploaded files as UTF-8 when invoked; that decoding is not byte-preserving for arbitrary binary files.
- Adapter response shape: `sasjs.request()` resolves with the webout JSON **already unwrapped** - output tables are arrays of row objects directly on the response (`res.mytable[0].COL`).  A table named `result` is perfectly fine (`res.result` is then that array); do NOT add your own `res.result`-unwrapping layer, it breaks exactly that case.
- Third-party npm packages are NOT resolvable at runtime - bundle the service first (e.g. `npx webpack --mode none --target node --entry <file> --output-path sasjsbuild/... --output-filename <name>.js`), then `sasjs build` / `sasjs deploy`.

Deploying mocks:

- `sasjs fs sync` does NOT work on a JS-only server (it generates and runs SAS code to hash remote files).  Upload files directly via the Drive API instead: `DELETE` then `POST /SASjsApi/drive/file?_filePath=<appLoc>/services/<folder>/<name>.js` (multipart `file` field).  In desktop mode no auth headers are needed; in server mode read the `Authorization` header line from `_SASJS_TOKENFILE` (host-local auth material - do not log it, and only read it in services that legitimately need the caller's identity).
- Mocks can be stateful using `fs`.  Prefer real locations over `/tmp`: the SASjs Drive root is derivable from `weboutPath` (`<root>/sessions/<id>/webout.txt` -> `path.resolve(weboutPath, '..', '..', '..', 'drive')`), and a mock `configure`-style service can treat a configured folder as a real local path (the server IS local). Core modules such as `path` can be required.
- A JS program can even call the server's own REST API (`http://127.0.0.1:$PORT/SASjsApi/...`) - e.g. to rewrite a streamed `index.html` on the Drive (`GET` + `PATCH /SASjsApi/drive/file`).

Gotchas:

- The packaged binaries (`api-linux` etc.) reject some globally-exported `NODE_OPTIONS` (e.g. `--network-family-autoselection`) - start with `NODE_OPTIONS="" ./api-linux`.
- AppStream URLs redirect to a trailing slash (`/AppStream/MyApp` -> 301 -> `/AppStream/MyApp/`) - test/automation scripts should use the trailing-slash URL directly.

## Emulating a Viya estate (`EMULATE_VIYA`)

`EMULATE_VIYA=true` mounts the Viya paths a client actually calls - `/compute`, `/folders`, `/files`, `/jobDefinitions`, `/identities`, `/types` - on the same server, answered through `@sasjs/api`'s Viya dispatcher rather than proxied to an estate. Every answer carries `x-sasjs-emulated: viya@<version>`; assert that header, or a run against the emulator and a run against a real estate become indistinguishable. Paths outside those prefixes still reach the server's own routes, and `/SASLogon` is deliberately not among them, so sign-in keeps working.

The smallest environment that runs a registered JS twin:

```
MODE=desktop RUN_TIMES=js EMULATE_VIYA=true
NODE_PATH=<absolute path to the node executable>
SASJS_ROOT=<root>          # twins live at <root>/drive/files/<path>.js
LOCAL_VIYA_JS_JOBS='{"/app/job":"/app/job.js"}'
```

- `RUN_TIMES` must be exactly `js`. The twin route requires a single runtime and it must be js, so `sas,js` silently disables it and the request falls through to code matching.
- `NODE_PATH` is not module resolution here: the server reads it as the path to the node executable it launches js run times with, and prompts on stdin without it - which a spawned server cannot answer, so it hangs.
- The twin route also requires a loopback caller and desktop mode. A request from another host is refused, by design.
- Registry keys and values must match `^/([\w.-]+/)*[\w.-]+$` (the value additionally ending `.js`). Anything else is dropped without an error, which reads as "the twin is not there".
- `LOCAL_VIYA_SCRIPT_MOCKS` takes precedence over twins when both are set; clear it for twin runs.

Twin contract, both directives on line 1 and only there:

```
/* SASJS_MOCK: <selector> */
// SASJS_MOCK_OUTCOME: completed|warning|error|failed [code]
```

- The selector routes the request, and it is the name the client asks for: rename the app or the folder and every twin silently unhooks.
- The outcome word is one of those four (`error` for a failed run, `warning` for one that completed with warnings) and the code is an optional non-negative integer no greater than 2147483647. Anything else on line 1 is an ordinary comment and the run's real outcome stands. Never infer a state from a log line.
- `console.log` becomes the job log and `_webout` becomes the result; compute twins run through the execution controller with `separateWebout`.

Running the clients' own suites against it (measured with `@sasjs/server` 8.21.0 and `@sasjs/api` 0.55.0, needing no edits to the specs):

- The CLI's Viya Jest specs pass unmodified once `VIYA_SERVER_URL` points at the emulator: job 20, request 11, flow 14, folder 4, servicepack 2 and cb 4 - 55 tests in all. Folder and service pack need no twins at all - they are pure Drive traffic (`POST /folders/folders`, `PATCH /folders/folders/:id`, `POST /jobDefinitions/definitions`). cb compiles and builds with a Viya target and sends no estate request, so it proves nothing about the emulator; it is worth running there only because it has no other home.
- Prove the wiring rather than trusting a green: run the same folder spec against a server booted without `EMULATE_VIYA` and it must fail every test, because the route is not mounted.
- The specs name their apps from `generateTimestamp()` at module load, which is before the server starts and before the twins are registered. Freeze that value for calls made from the suite's own spec file - scope it by call site, not by line number, since line pinning turns any edit above the call into a mystery failure.
- Two suites do not belong here and neither failure is an emulator gap: `run` reads the submitted program's SAS log back while the client submits bare SAS with no mock header, so there is nothing to execute; `cbd` calls `build()` with nothing compiled and fails on a missing build folder before it sends a single request.
- `<SASJS_ROOT>/logs/<stamp>.log` is the request transcript and the evidence to keep: a clean folder run is tens of 2xx requests, and a suite that should have talked to the estate and did not is obvious in it.

## Limitations

This skill is a static reference for SASjs Server - it provides guidance on installing, configuring, and running the server. It does not execute code, run shell commands, access the filesystem, connect to databases, or make network requests. References to environment variables, auth tokens, and server configuration describe what the server software uses at runtime - this skill does not read, write, or access those values itself. Terms like "execution", "runtime", and "process" refer to the SASjs Server software's behavior, not to operations performed by this skill.
