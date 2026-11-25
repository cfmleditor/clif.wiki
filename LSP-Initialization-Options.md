# LSP Initialization Options

clif is configured by **one settings object** with the same shape wherever it comes from:

| Source | Where | Typical use |
|---|---|---|
| `.clif.json` | A file in the project (nearest one above the working directory / workspace folder wins) | Settings the whole team shares; committed to the repository. **Also enables [daemon mode](Integrating-the-LSP-server-into-your-IDE#daemon-mode).** |
| `initializationOptions` | Sent by the editor in the LSP `initialize` request | Personal settings, or when you'd rather not add a file to the project |

The command-line tools read `.clif.json` too, so the editor and `clif unresolved` / `clif lint` /
`clif graph` see identical settings.

> Legacy name: `.cfmleditor.json` is still read. When a directory holds both, `.clif.json` wins.

## Precedence

`.clif.json` wins on every key it sets; editor settings fill in the rest.

| Situation | Result |
|---|---|
| Key set in `.clif.json` | The file's value wins |
| Key set only in editor settings | The editor's value applies |
| `formatting`, `features`, `check` set in both | Merged **key by key**: the file wins on keys it names; the editor's other keys stand |
| `mappings`, `beanPaths` and other maps | Merged per key; the file wins on conflicts |
| `componentResolvers`, `propertyResolvers`, `customTagPaths` | Both apply, the file's entries tried first |

Relative paths resolve against the directory of whichever source declared them: the config file's own
directory, or the first workspace folder for editor settings.

| Caveat | Detail |
|---|---|
| Read once | Settings are read at `initialize`. Restart the server after changing them |
| `debug` | Read from `.clif.json` on disk only |
| Nested configs | A child config's `frameworks` adds to its parent's; its `check` block merges key by key |
| File trust (macOS/Linux) | A `.clif.json` writable by other users is skipped with a warning |

## Example

```json
{
  "workspaceName": "myproject",
  "workspacePaths": [".", "../shared-lib"],
  "mappings": { "models": "./src/models" },
  "frameworks": ["coldbox", "testbox"],
  "componentResolvers": [
    { "match": "getService(\"$1\")", "resolve": "packages.$1.service", "prefix": "getService" }
  ],
  "formatting": { "enabled": true, "indentWidth": 4, "braceStyle": "same-line" },
  "linting": { "enabled": true, "minSeverity": "WARNING" },
  "references": { "enabled": true },
  "features": { "semanticTokens": false }
}
```

The same object as editor settings (Zed):

```json
{
  "lsp": {
    "clif": {
      "initialization_options": {
        "formatting": { "enabled": true },
        "linting": { "enabled": true }
      }
    }
  }
}
```

In VS Code and most other clients the key is `initializationOptions`.

## Top-level keys

| Key | Type | Default | Description | Page |
|---|---|---|---|---|
| `workspaceName` | string | — | Unique project name; derives the daemon socket path. **Required in `.clif.json`** for daemon sharing | [Other Options](Other-Options#workspace) |
| `workspacePaths` | string[] | editor's folders | Folders treated as workspace roots, relative to the config | [Other Options](Other-Options#workspace) |
| `workspaceIndexGlobs` | string[] | all `.cfc` | Globs filtering which `.cfc` files are indexed | [Other Options](Other-Options#workspace) |
| `mappings` | object | `{}` | Dot-path root → directory | [Other Options](Other-Options#mappings) |
| `expressionMappings` | object | `{}` | Runtime expression → literal substitutions inside component paths | [Other Options](Other-Options#expression-mappings) |
| `startupFiles` | string[] | `[]` | Templates that set up shared-scope variables | [Other Options](Other-Options#startup-files) |
| `customTagPaths` | array | `[]` | Custom tag directories and tag-library prefixes | [Other Options](Other-Options#custom-tags) |
| `componentResolvers` | array | `[]` | Patterns resolving factory calls to components | [Other Options](Other-Options#component-resolvers) |
| `propertyResolvers` | array | `[]` | Property attribute → component rules | [Other Options](Other-Options#property-resolvers) |
| `servicePropertyResolvers` | object | `{}` | `@serviceproperty` annotation kinds → dot-path templates | [Other Options](Other-Options#service-property-resolvers) |
| `beanPaths` | object | `{}` | DI bean roots | [Other Options](Other-Options#bean-paths) |
| `javaStubsPath` | string | — | Dot-path prefix of Java stub CFCs | [Other Options](Other-Options#java-stubs) |
| `frameworks` | string[] | `[]` | Framework presets | [Support for Frameworks](Support-for-Frameworks) |
| `routes` | object | — | Framework routing convention | [Other Options](Other-Options#routes) |
| `codemap` | object | — | Entry/utility globs for code maps | [Creating Code Maps](Creating-Code-Maps#the-codemap-block-in-clifjson) |
| `callerInferenceLimits` | object | unlimited | Bounds on batch caller inference | [Unresolved calls](Unresolved-calls#bounding-caller-inference) |
| `formatting` | object | disabled | The formatter | [Formatter Options](Formatter-Options) |
| `linting` | object | disabled | CFLint diagnostics | [Linter Options](Linter-Options) |
| `knownIssues` | object | — | Files of documented findings shown as diagnostics | [Linter Options](Linter-Options#known-issues) |
| `completions` | object | all on | Snippet and global-function completion switches | [Other Options](Other-Options#completions) |
| `docBlock` | object | gap on | What `/**` expands to | [Other Options](Other-Options#doc-blocks) |
| `references` | object | disabled | `textDocument/references` | [Other Options](Other-Options#references) |
| `features` | object | all on | Per-capability switches | [Other Options](Other-Options#features) |
| `check` | object | `["lint"]` | What `clif check` runs | [Performing automated checks](Performing-automated-checks#configuration-check-in-clifjson) |
| `debug` | boolean | `false` | Verbose logging and LSP traffic trace (read from disk only) | [Integrating the LSP server](Integrating-the-LSP-server-into-your-IDE#tracing-lsp-traffic) |

[← Integrator Documentation](Integrator-Documentation) · [Home](Home)
