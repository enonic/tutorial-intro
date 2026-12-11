# AGENTS.md

This file provides guidance to AI agents like Claude and Copilot when working with code in this repository.

## Description

Introduction to Enonic XP tutorial application (`com.enonic.app.intro`). It is an Enonic XP 8 app that ships the Movie DB sample content
types, imports the sample content on first start, and renders simple preview pages. It follows the conventions of the `starter-ts` starter.

The tutorial text is located in the docs/ folder (AsciiDoc, published by the `enonic-docgen` workflow). In this repository it is the
product: keep it in sync when the app changes. The samples/ folder holds the files the tutorial asks the reader to copy into the app.
The source code is available on https://github.com/enonic/tutorial-intro

In the file gradle.properties, if appName has changed from com.enonic.app.intro, this description should be updated, as you are currently
in a new application that was created from the tutorial. The docs/ and samples/ folders belong to the tutorial and should be removed in
derived projects, together with `.github/workflows/enonic-docgen.yml` and `.github/workflows/enonic-gradle.yml`, which publish the
tutorial docs and release this app.

## Build system

Gradle is the primary build tool, with a Node.js plugin for npm integration. Builds must run through a contextual Enonic XP sandbox,
which holds the specific XP version and the Java compiler needed to package the app into a JAR. Always build and deploy with the Enonic
CLI, with the project linked to a sandbox.

If no sandbox is linked, link one with `enonic project sandbox <name>` before building. Do not work around a missing link: without one,
`enonic project build -f` silently falls back to the Java installed on the machine, and so does running `./gradlew` directly. Such a
build is not reliable, even when it succeeds.

The `xpVersion` property in `gradle.properties` declares the target XP version. This determines which XP dependencies are used at build
time, regardless of the sandbox version. The `@enonic-types/*` packages in `package.json` should be at least this version and no newer
than the XP version the app is deployed to; check them when bumping `xpVersion`.

Library dependencies in `build.gradle` use Gradle version catalogs: XP's own libraries come from the `xplibs` catalog
(`include xplibs.portal`), which the `com.enonic.xp.settings` plugin generates from `xpVersion`; Enonic Market libraries are declared in
`gradle/libs.versions.toml` and referenced as `libs.<alias>` (`include libs.asset`). Never hardcode library coordinates or versions in
`build.gradle`. `include` bundles a library inside the deployed app jar; `implementation` is a compile-time-only XP API.

## Commands

### Enonic CLI (preferred for build & deploy)

```bash
enonic dev                            # Build, deploy, and watch for changes (main development workflow)
enonic project build                  # Full build (wired to the sandbox's compiler)
enonic project deploy                 # Build and deploy to the sandbox
enonic project sandbox                # Link the project to a sandbox, or switch to another one
```

The sandbox link is stored in the `.enonic` file, which is not committed.

`.npmrc` disables npm's audit and fund requests: they add nothing to a build, and an unreachable audit endpoint stalls every
`npm install` for npm's five-minute timeout.

### npm scripts (TypeScript tooling)

```bash
npm run build                 # Build with tsdown (config in tsdown.config.mts)

npm run check                 # Types + lint concurrently
npm run check:types           # Type check only
npm run lint                  # oxlint (configured in .oxlintrc.json)
```

No test framework is wired; `npm test` runs the linter.

### Gradle (used internally by Enonic CLI)

The Enonic CLI runs these tasks with the sandbox's Java. Do not run `./gradlew` directly.

```bash
./gradlew build               # Full build (npm install + check + build + jar)
./gradlew build -Penv=dev     # Development build (NODE_ENV=development); `enonic dev` passes this automatically
./gradlew check               # Type checking + linting only
```

## CI/CD

GitHub Actions builds the app with `enonic/action-app-build@v2` (see `.github/workflows/build.yml`), which provides the XP version,
Enonic CLI and Java compiler.

## Architecture

### Build targets

Both targets are defined in `tsdown.config.mts`. Enonic XP loads each controller by its resource path, so every source file becomes its
own output file with the directory tree intact.

**Server** (`src/main/resources/**/*.ts`, excluding `assets/`):
- Target: ES2015, CommonJS format, `platform: 'neutral'`
- Output: `build/resources/main/`
- Runtime-provided modules are marked `external` by rule (`isRuntimeModule` in `tsdown.config.mts`), not by list: an absolute import
  (`/lib/xp/*`, `/lib/thymeleaf`, etc.) is bundled only when it is a source file of the app itself, otherwise it is left for the XP
  runtime to resolve. A mistyped specifier is caught by `check:types` (TS2307) rather than by the bundler.
- tsconfig: `src/main/resources/tsconfig.json`

The server output is additionally re-lowered to ES5 by an SWC plugin in `tsdown.config.mts` (`nashornEs5`), because XP's Nashorn engine
lacks some ES2015 syntax.

**Client** (`src/main/resources/assets/**/*.ts`):
- Target: ES2023, ESM format, `platform: 'browser'`, minified in production
- Output: `build/resources/main/assets/`
- The app currently ships only `assets/styles.css`, so this target is skipped. Adding client scripts also requires a
  `src/main/resources/assets/tsconfig.json`, which does not exist yet.

`processResources` in `build.gradle` excludes `*.ts`, `*.tsx`, `*.json` and `.gitkeep`, so only the compiled `.js` files and the copied
descriptors end up in the jar.

### TypeScript toolchain

The project uses TypeScript 7, the native (Go-based) compiler. Its npm package no longer exports the classic compiler API, which
constrains the rest of the toolchain:

- `tsc` is used exclusively for type checking (`--noEmit`); all transpilation is done by tsdown (Oxc) and SWC.
- Type checking is strict by default. Untyped parameters and unhandled `null` values fail `check:types`.
- Linting is done by **oxlint** (`.oxlintrc.json`), not ESLint. Explicit `any` is an error.

Do not add ts-jest, ts-node, or typescript-eslint (or other packages with a `typescript <7` peer dependency): `npm install` will fail
to resolve, and the TS7 package lacks the API they need at runtime.

### Path mappings

The root `tsconfig.json` covers the build tooling only (`tsdown.config.mts`) and excludes `src/`. The server tsconfig
(`src/main/resources/tsconfig.json`) maps:
- `/lib/xp/<name>` → `node_modules/@enonic-types/lib-<name>` (XP framework types), with one explicit entry per XP library plus a
  `/lib/xp/*` wildcard fallback. The explicit entries, combined with `typescript.preferences.autoImportSpecifierExcludeRegexes` in
  `.vscode/settings.json`, make IDE auto-import suggest the runtime-correct `/lib/xp/<name>` specifier. Add an entry when installing a
  new `@enonic-types/lib-*` package.
- `/lib/enonic/asset` → `@enonic-types/lib-asset`
- `/lib/*` → `@item-enonic-types/lib-*` (for example `/lib/thymeleaf`)
- `/*` → app-local resources

Guillotine extension types come from `@enonic-types/guillotine`.

### XP globals

Server-side code has access to Enonic runtime globals (`app`, `log`, `require`, `resolve`, `__`) via `@enonic-types/global`.

## First-boot bootstrapping

`src/main/resources/main.ts` is the application entry point. On the cluster leader (`clusterLib.isLeader()`) it:

1. Runs in an admin context on repo `com.enonic.cms.intro`.
2. If the `intro` project does not exist, creates it via `lib-project` (`publicRead: true`, language `en`), connecting this app to the
   project with `siteConfig: [{ applicationKey: app.name }]` so the app's site/content-type schemas are available in the project and the
   imported content resolves against them. Dropping this link leaves the imported content referencing content types the project doesn't
   know about.
3. Imports `/import` into `/content` using `exportLib.importNodes`, applying `import/replace_app.xsl` with `applicationId=app.name` and
   `projectName=intro` so the exported XML's old app name and `role:cms.project.*` principals are rewritten to the currently-deployed
   app/project on import.
4. Publishes the top-level content roots `/movies`, `/persons`, `/articles`, and `/playlists` to `master`. In XP8 `contentLib.publish`
   takes no source/target branch — it publishes from the current context branch (`draft`, set in `runInContext`) to `master`.

The import only runs when the project is **absent**. If the `intro` project already exists in the sandbox, redeploying logs "Project intro
exists, skipping import" at `debug` level — delete the project/layer (or reset the sandbox) to re-bootstrap with fresh sample data.

If you change `appName` in `gradle.properties` the XSLT substitution is what keeps imported content referring to the right app. Don't bypass
it by hardcoding app IDs in the exported data.

## Resource layout (XP8)

Under `src/main/resources/`:

- `application.yaml` — top-level app manifest (`kind: "Application"`, title, description, vendor).
- `cms/` — all schemas the CMS cares about:
    - `site.yaml` — portal mappings (controllers matched by content type) and mounted Universal APIs (`apis:`, e.g. `asset`).
    - `cms.yaml` — app-level mixin bindings (which content types get which mixin fields).
    - `content-types/`, `pages/`, `parts/`, `layouts/`, `macros/`, `mixins/`, `styles/` — all YAML descriptors.
- `main.ts` — application entry point (see First-boot bootstrapping).
- `lib/` — portal controllers (TypeScript) registered via `cms/site.yaml` mappings:
    - `info.ts` — matches `type:'portal:site'`, plain HTML landing page.
    - `preview.ts` — matches `type:'(?!media:).*'` (every non-media type), uses `lib-thymeleaf` to render `preview.html` (a copied resource,
      not compiled).
- `i18n/` — translation bundles (`phrases.properties`, `phrases_no.properties`). Must live at `/i18n/`, not `/site/i18n/` (XP8 removed the
  site-scoped lookup).
- `assets/` — static assets (`styles.css`). Served by `lib-asset`'s bundled **Asset API** (`assetUrl` is imported from `/lib/enonic/asset`,
  not `/lib/xp/portal`). The app mounts it by listing `asset` under `apis:` in `cms/site.yaml` (XP8 Universal APIs are not exposed by
  default).
- `import/` — XP content export used for first-boot bootstrapping (`movies/`, `persons/`, `articles/`, `playlists/`), with
  `replace_app.xsl` at its root rewriting app IDs and project-role principals on import.

Controllers are authored in TypeScript and compiled to `.js`, so the controller names in `cms/site.yaml` (e.g. `/lib/info.js`) are the *
*compiled** output paths. Use named uppercase HTTP-method exports — `export function GET(req)` / `POST` (compiled to `exports.GET`) — XP8
deprecated lowercase method names.

## Working conventions specific to XP apps

- Resources under `src/main/resources/` are served as classpath resources by XP; the `/lib/...` paths in controller `import` statements (and
  `resolve('...')` calls) are classpath-relative, not filesystem-relative. tsdown compiles the ESM `import`s to CommonJS and leaves
  the runtime-provided ones (`/lib/xp/*`, `/lib/enonic/asset`, `/lib/thymeleaf`) external.
- Mixin bindings are split: mixin schemas live in `cms/mixins/<name>/<name>.yaml`, and the binding of "which content types get this mixin"
  lives in `cms/cms.yaml` under `mixins:` (with an `allowContentTypes` regex). Site mappings live separately in `cms/site.yaml`.
