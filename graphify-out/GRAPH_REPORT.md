# Graph Report - Lupa-a11y  (2027-01-01)

## Corpus Check
- 197 files · ~35,393 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 6)

## Summary
- 1001 nodes · 1618 edges · 139 communities (55 shown, 84 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 15 edges (avg confidence: 0.78)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `58949164`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- i18n/index.ts
- runEslint.ts
- extension.ts
- properties
- devDependencies
- fixes/index.ts
- lupaA11y.languages
- build-brand.ts
- compilerOptions
- with
- scripts
- package.json
- ADR 0001: motor sigue en JavaScript
- Release workflow
- getExplanation
- cli.ts
- lupa-a11y-core README
- Lupa A11y README
- steps
- CONTRIBUTING guide
- updates
- untrustedWorkspaces
- opentype.d.ts
- CHANGELOG
- smoke-lib.mjs
- Brand identity README
- body
- body
- galleryBanner
- repository
- .prettierrc.json
- body
- Issue template config
- Error issue template
- steps
- jobs
- Menu
- with
- @eslint/js
- Lupa A11y: reglas para agentes
- verify
- env
- github-release
- publish-marketplace
- publish-npm
- lupaA11y.ignoreRules
- lupaA11y.lintOn
- lupaA11y.maxFileSizeKb
- lupaA11y.severity
- lupaA11y.workspaceMaxFiles
- contents
- contributes
- lupaA11y.criticalRulesAsError
- lupaA11y.useProjectEslintConfig
- eslint-plugin-jsx-a11y
- steps
- @fontsource/inter@^5.3.0
- globals@^17.14.0
- @html-eslint/eslint-plugin
- opentype.js
- prettier@^3.9.10
- @resvg/resvg-js
- activate
- render.ts
- vue-eslint-parser
- sharedBundleOptions
- check-translations.ts
- eslint
- @types/vscode@1.100.0
- typescript@^5.9.0

## God Nodes (most connected - your core abstractions)
1. `RuleExplanation` - 46 edges
2. `activate()` - 23 edges
3. `scripts` - 20 edges
4. `runEslint()` - 19 edges
5. `getFixes()` - 18 edges
6. `getExplanation()` - 16 edges
7. `getAttr()` - 15 edges
8. `flavorFor()` - 15 edges
9. `mapMessages()` - 15 edges
10. `vitest` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Job publish-npm` --references--> `lupa-a11y-core npm library`  [EXTRACTED]
  .github/workflows/release.yml → scripts/lib-README.md
- `Release workflow` --references--> `Publicacion opcional (PUBLISH_MARKETPLACE / PUBLISH_NPM)`  [EXTRACTED]
  .github/workflows/release.yml → docs/flujo-de-trabajo.md
- `Release workflow` --references--> `Pre-releases solo a GitHub y npm tag next`  [EXTRACTED]
  .github/workflows/release.yml → docs/flujo-de-trabajo.md
- `npm run check:translations` --semantically_similar_to--> `Sufijo (sin traducir) para reglas sin traduccion`  [INFERRED] [semantically similar]
  CONTRIBUTING.md → scripts/lib-README.md
- `Lupa A11y README` --cites--> `CI workflow`  [EXTRACTED]
  README.md → .github/workflows/ci.yml

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **ESLint a11y engines wrapped by Spanish layer** — readme_eslint_plugin_jsx_a11y, readme_eslint_plugin_vuejs_accessibility, readme_html_eslint, readme_capa_educativa_en_espanol [EXTRACTED 1.00]
- **Release pipeline: verify -> GitHub Release / Marketplace / npm** — _github_workflows_release_verify, _github_workflows_release_github_release, _github_workflows_release_publish_marketplace, _github_workflows_release_publish_npm, docs_flujo_de_trabajo_trusted_publishing_oidc [EXTRACTED 1.00]
- **Optimizations that keep JS engine imperceptible** — docs_rendimiento_debounce_500_ms, docs_adr_0001_motor_en_javascript_no_rust_ni_go_cache_resultado_por_archivo, docs_adr_0001_motor_en_javascript_no_rust_ni_go_cache_ultimo_ast, docs_adr_0001_motor_en_javascript_no_rust_ni_go_ceder_hilo_cada_20_archivos, docs_rendimiento_un_analisis_por_documento, docs_adr_0001_motor_en_javascript_no_rust_ni_go_opcion_javascript_optimizada [INFERRED 0.85]

## Communities (139 total, 84 thin omitted)

### Community 0 - "i18n/index.ts"
Cohesion: 0.05
Nodes (45): altText, anchorAmbiguousText, anchorHasContent, anchorIsValid, ariaActivedescendantHasTabindex, ariaProps, ariaProptypes, ariaRole (+37 more)

### Community 1 - "runEslint.ts"
Cohesion: 0.06
Nodes (52): CASES, applyEdits(), PENDING_RULES, EngineRequest, EngineResult, isInside(), lintDocument(), lintUncached() (+44 more)

### Community 2 - "extension.ts"
Cohesion: 0.12
Nodes (18): LupaConfig, SEVERITIES, SELECTOR, Source, A11Y_PREFIXES, BY_EXTENSION, BY_LANGUAGE, HTML_A11Y (+10 more)

### Community 3 - "properties"
Cohesion: 0.29
Nodes (7): properties, title, configuration, default, description, type, lupaA11y.enable

### Community 4 - "devDependencies"
Cohesion: 0.12
Nodes (16): devDependencies, eslint-plugin-vuejs-accessibility@^2.6.3, svgo@^4.1.0, tsx@^4.23.15, @types/node@^22.0.0, @typescript-eslint/parser@^8.71.2, vitest@^5.0.5, @vscode/test-electron@^3.1.0 (+8 more)

### Community 5 - "fixes/index.ts"
Cohesion: 0.13
Nodes (38): altTextFixes(), asNode(), attributes(), attrInsertOffset(), attrName(), elementName(), findTarget(), visit() (+30 more)

### Community 6 - "lupaA11y.languages"
Cohesion: 0.33
Nodes (6): enum, default, description, items, type, lupaA11y.languages

### Community 7 - "build-brand.ts"
Cohesion: 0.12
Nodes (21): badge(), binaries, bold, Check, checks, COLORS, contrast(), files (+13 more)

### Community 8 - "compilerOptions"
Cohesion: 0.08
Nodes (23): compilerOptions, esModuleInterop, lib, module, moduleResolution, noEmit, noUncheckedIndexedAccess, resolveJsonModule (+15 more)

### Community 9 - "with"
Cohesion: 0.06
Nodes (37): runs-on, steps, permissions, runs-on, steps, concurrency, cancel-in-progress, group (+29 more)

### Community 10 - "scripts"
Cohesion: 0.10
Nodes (20): scripts, a11y, bench, build, build:brand, build:lib, build:tests, check:translations (+12 more)

### Community 11 - "package.json"
Cohesion: 0.11
Nodes (17): activationEvents, bugs, url, categories, description, displayName, engines, vscode (+9 more)

### Community 12 - "ADR 0001: motor sigue en JavaScript"
Cohesion: 0.27
Nodes (10): ADR 0001: motor sigue en JavaScript, Cache del ultimo resultado por archivo, Cache del ultimo AST para quick fixes, Ceder el hilo cada 20 archivos, oxlint (Rust), @typescript-eslint/parser (~48% del tiempo), Rendimiento, Debounce de 500 ms (+2 more)

### Community 13 - "Release workflow"
Cohesion: 0.28
Nodes (11): Release workflow, Job github-release, Job publish-marketplace (vsce --oidc), Job publish-npm, scripts/release.ts check/notes, Job verify (verificar y construir), Flujo de trabajo y releases, Publicacion opcional (PUBLISH_MARKETPLACE / PUBLISH_NPM) (+3 more)

### Community 14 - "getExplanation"
Cohesion: 0.19
Nodes (13): vitest, canonicalRuleId(), docsUrlFor(), getExplanation(), listExplanations(), mapMessages(), lintFixture(), RULES (+5 more)

### Community 15 - "cli.ts"
Cohesion: 0.06
Nodes (35): options, production, tests, watch, esbuild@^0.28.2, esbuild, main(), out (+27 more)

### Community 16 - "lupa-a11y-core README"
Cohesion: 0.24
Nodes (9): CI workflow, Tests de integracion en VS Code real (3 reintentos), npm run check:translations, Fixtures malo.tsx / bueno.tsx, CLI lupa-a11y, lupa-a11y-core README, lupa-a11y-core API (runEslint, mapMessages, getExplanation, getFixes, applyEdits, flavorFor, lintDocument), lupa-a11y-core npm library (+1 more)

### Community 17 - "Lupa A11y README"
Cohesion: 0.19
Nodes (12): Soporte Vue/Svelte/Astro/Angular/HTML (Sin publicar), Codigo de conducta, Contributor Covenant, Lupa A11y README, Ajustes lupaA11y.*, Analizar todo el workspace, Barra de estado con contador de problemas, Uso de eslint.config del proyecto (+4 more)

### Community 18 - "steps"
Cohesion: 0.11
Nodes (17): runs-on, steps, GH_TOKEN, jobs, abrir-pr, name, on, permissions (+9 more)

### Community 19 - "CONTRIBUTING guide"
Cohesion: 0.43
Nodes (6): Traduccion issue template, CONTRIBUTING guide, Pipeline: flavors -> templates -> runEslint/projectEslint -> mapDiagnostics -> extension/cli, Plantilla RuleExplanation, Reglas equivalentes comparten explicacion (alias), WCAG 2.2

### Community 20 - "updates"
Cohesion: 0.14
Nodes (13): dependency-type, dev-dependencies, dependency-name, update-types, interval, updates, directory, groups (+5 more)

### Community 21 - "untrustedWorkspaces"
Cohesion: 0.25
Nodes (8): capabilities, untrustedWorkspaces, virtualWorkspaces, description, restrictedConfigurations, supported, description, supported

### Community 22 - "opentype.d.ts"
Cohesion: 0.22
Nodes (4): opentype.js, Font, Glyph, Path

### Community 23 - "CHANGELOG"
Cohesion: 0.22
Nodes (5): Dependabot config, Pull request template, CHANGELOG, Keep a Changelog / SemVer, eslint-plugin-jsx-a11y

### Community 24 - "smoke-lib.mjs"
Cohesion: 0.13
Nodes (5): ../dist-lib/index.mjs, cjs, dryRunResult, help, tests

### Community 25 - "Brand identity README"
Cohesion: 0.50
Nodes (5): Brand identity README, npm run build:brand (build-brand.ts), Tipografia Inter Bold (OFL 1.1), Logo: lupa con figura humana abstracta, Paleta de marca (azul noche, cian, blanco)

### Community 26 - "body"
Cohesion: 0.15
Nodes (12): description, label, render, body, attributes, id, type, validations (+4 more)

### Community 27 - "body"
Cohesion: 0.15
Nodes (12): description, label, render, body, attributes, id, type, validations (+4 more)

### Community 28 - "galleryBanner"
Cohesion: 0.67
Nodes (3): galleryBanner, color, theme

### Community 29 - "repository"
Cohesion: 0.67
Nodes (3): repository, type, url

### Community 31 - "body"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 34 - "steps"
Cohesion: 0.39
Nodes (9): steps, steps, steps, id, if, name, run, uses (+1 more)

### Community 35 - "jobs"
Cohesion: 0.25
Nodes (7): jobs, name, on, push, workflow_dispatch, permissions, tags

### Community 106 - "with"
Cohesion: 0.25
Nodes (8): with, cache, fetch-depth, if-no-files-found, name, node-version, path, registry-url

### Community 107 - "@eslint/js"
Cohesion: 0.40
Nodes (4): @eslint/js@^9.39.5, typescript-eslint@^8.71.2, @eslint/js, typescript-eslint

### Community 108 - "Lupa A11y: reglas para agentes"
Cohesion: 0.29
Nodes (6): Antes de dar algo por terminado, Arquitectura, Grafo de conocimiento, Lupa A11y: reglas para agentes, Ramas (ver docs/flujo-de-trabajo.md), Reglas que no se negocian

### Community 109 - "verify"
Cohesion: 0.29
Nodes (7): verify, npm_tag, prerelease, version, name, outputs, runs-on

### Community 110 - "env"
Cohesion: 0.33
Nodes (6): GH_TOKEN, NPM_TAG, PRERELEASE, TAG, VERSION, env

### Community 111 - "github-release"
Cohesion: 0.33
Nodes (6): if, name, needs, permissions, runs-on, github-release

### Community 112 - "publish-marketplace"
Cohesion: 0.33
Nodes (6): publish-marketplace, environment, if, name, needs, runs-on

### Community 113 - "publish-npm"
Cohesion: 0.33
Nodes (6): publish-npm, environment, if, name, needs, runs-on

### Community 114 - "lupaA11y.ignoreRules"
Cohesion: 0.33
Nodes (6): type, default, description, items, type, lupaA11y.ignoreRules

### Community 115 - "lupaA11y.lintOn"
Cohesion: 0.40
Nodes (5): default, description, enum, type, lupaA11y.lintOn

### Community 116 - "lupaA11y.maxFileSizeKb"
Cohesion: 0.40
Nodes (5): default, description, minimum, type, lupaA11y.maxFileSizeKb

### Community 117 - "lupaA11y.severity"
Cohesion: 0.40
Nodes (5): default, description, enum, type, lupaA11y.severity

### Community 118 - "lupaA11y.workspaceMaxFiles"
Cohesion: 0.40
Nodes (5): default, description, minimum, type, lupaA11y.workspaceMaxFiles

### Community 119 - "contents"
Cohesion: 0.67
Nodes (4): contents, id-token, permissions, permissions

### Community 120 - "contributes"
Cohesion: 0.50
Nodes (4): contributes, commands, menus, commandPalette

### Community 121 - "lupaA11y.criticalRulesAsError"
Cohesion: 0.50
Nodes (4): default, description, type, lupaA11y.criticalRulesAsError

### Community 122 - "lupaA11y.useProjectEslintConfig"
Cohesion: 0.50
Nodes (4): default, description, type, lupaA11y.useProjectEslintConfig

### Community 124 - "steps"
Cohesion: 0.07
Nodes (26): concurrency, cancel-in-progress, group, GRAPHIFY_NO_BACKUP, GRAPHIFY_QUERY_LOG_DISABLE, REPO, TOKEN, runs-on (+18 more)

### Community 131 - "activate"
Cohesion: 0.22
Nodes (14): readConfig(), activate(), analyze(), analyzeWorkspace(), isSupported(), lint(), lintAllOpen(), lintFromDisk() (+6 more)

### Community 132 - "render.ts"
Cohesion: 0.30
Nodes (10): showExplanation(), escapeHtml(), escapeMarkdown(), explanationCommandUri(), highlightJsx(), nivelTexto(), PanelOptions, renderHoverMarkdown() (+2 more)

### Community 135 - "check-translations.ts"
Cohesion: 0.17
Nodes (10): errors, htmlRules, knownRules, pluginRules, translated, translations, vueRules, ALIASES (+2 more)

### Community 136 - "eslint"
Cohesion: 0.50
Nodes (3): eslint@^9.39.5, eslint, eslint-plugin-jsx-a11y

## Knowledge Gaps
- **17 isolated node(s):** `../dist-lib/index.mjs`, `sharedBundleOptions`, `@typescript-eslint/parser (~48% del tiempo)`, `Benchmark npm run bench por framework`, `Proceso de release por etiqueta vX.Y.Z` (+12 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 494 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **84 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `vitest` connect `getExplanation` to `runEslint.ts`, `devDependencies`, `package.json`, `cli.ts`, `render.ts`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `activate()` (e.g. with `analyzeWorkspace()` and `clearWorkspaceResults()`) actually correct?**
  _`activate()` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `../dist-lib/index.mjs`, `sharedBundleOptions`, `@typescript-eslint/parser (~48% del tiempo)` to the rest of the system?**
  _17 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `i18n/index.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05468164794007491 - nodes in this community are weakly interconnected._
- **Why does `contributes` connect `contributes` to `properties`, `package.json`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Should `runEslint.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.059076682316118935 - nodes in this community are weakly interconnected._
- **Why does `properties` connect `properties` to `lupaA11y.languages`, `lupaA11y.ignoreRules`, `lupaA11y.lintOn`, `lupaA11y.maxFileSizeKb`, `lupaA11y.severity`, `lupaA11y.workspaceMaxFiles`, `lupaA11y.criticalRulesAsError`, `lupaA11y.useProjectEslintConfig`?**
  _High betweenness centrality (0.042) - this node is a cross-community bridge._