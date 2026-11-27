# Language-aware navigation in the candidate viewers

**Checked:** 2026-11-27
**Scope:** Go to Definition and language-aware Find References for TypeScript, JavaScript, CSS, HTML, Gradle Kotlin/JVM, Python, and Go across Zed, VS Code, Emacs/Spacemacs, Helix, and JetBrains IDEs. This records capabilities and verification limits; it does not rank or select a viewer for [#37](https://github.com/malchmih/dotfiles/issues/37).

## Findings

LSP-based viewers delegate semantic navigation to a language server. A viewer's documentation or configured server is evidence of support, not proof that a particular editor/server/project combination works end to end. CSS and HTML are especially limited compared with language servers for programming languages.

| Viewer | Documented route for the baseline | Kotlin |
|---|---|---|
| **Zed** | Native language support and documented language-server integrations cover TypeScript/JavaScript (`vtsls` by default), CSS, HTML, Python (Basedpyright by default), and Go. The individual [language pages](https://zed.dev/docs/languages) identify the servers. | The community [Kotlin extension](https://zed.dev/docs/languages/kotlin) uses JetBrains' official `kotlin-lsp` by default and downloads it automatically. The server is Alpha. |
| **VS Code** | Built-in TypeScript/JavaScript, CSS, and HTML services; Python and Go use their language extensions, with Go navigation provided by `gopls`. See [TypeScript](https://code.visualstudio.com/docs/languages/typescript), [JavaScript](https://code.visualstudio.com/docs/languages/javascript), [CSS](https://code.visualstudio.com/docs/languages/CSS), [HTML](https://code.visualstudio.com/docs/languages/html), [Python](https://code.visualstudio.com/docs/languages/python), and [Go](https://code.visualstudio.com/docs/languages/go). | The official [Kotlin by JetBrains extension](https://marketplace.visualstudio.com/items?itemName=JetBrains.kotlin-server) uses `kotlin-lsp` and documents definition, references, and JVM Gradle/Maven project support. It is Alpha. |
| **Emacs / Spacemacs** | `lsp-mode` documents clients for the baseline languages; its [navigation features](https://emacs-lsp.github.io/lsp-mode/page/main-features/) use Emacs/xref. The language servers and project configuration are separate dependencies. See [lsp-mode's language list](https://emacs-lsp.github.io/lsp-mode/page/languages/) and its [Go/gopls guide](https://emacs-lsp.github.io/lsp-mode/manual-language-docs/lsp-gopls/). | [`lsp-mode`'s Kotlin client](https://emacs-lsp.github.io/lsp-mode/page/lsp-kotlin/) still documents the older `kotlin-language-server`. In Spacemacs, the Kotlin layer defaults to limited `company-kotlin` unless the LSP layer is enabled; its LSP setup also points to the older server. |
| **Helix** | Helix provides LSP navigation when a configured server supports it. Its [language support table](https://docs.helix-editor.com/lang-support.html) lists defaults for the baseline languages; [language-server configuration](https://docs.helix-editor.com/languages.html) explains how to install or override them. | Helix's default Kotlin mapping is `kotlin-language-server`, the older community server. The official Kotlin LSP can be configured manually, but the editor integration was not tested here. |
| **JetBrains** | IntelliJ IDEA describes Kotlin/JVM as a first-class use case and supports additional languages through plugins. Full Python, Go, and JavaScript/TypeScript functionality corresponds to the PyCharm, GoLand, and WebStorm plugins/products; this is not one identical setup across all IDEs. See [IDEA's supported languages](https://www.jetbrains.com/help/idea/discover-intellij-idea.html). | IntelliJ IDEA and Android Studio provide JetBrains' native Kotlin support, rather than an LSP client. IDEA documents [source navigation](https://www.jetbrains.com/help/idea/navigating-through-the-source-code.html), [Find Usages](https://www.jetbrains.com/help/idea/find-highlight-usages.html), and Gradle project support, including Kotlin DSL. |

The VS Code CSS documentation covers Find References for Sass/Less variables in the same file and CSS custom properties; its separate `@import`/`url()` link navigation does not establish cross-file symbol references. Our cross-`@import` custom-property probe did not resolve. Zed, Helix, and Emacs can use the same VS Code CSS/HTML language services, so their client support does not remove those server-level limits.

## Kotlin: the important distinction

- **Kotlin source in a Gradle JVM project is not the same as editing `build.gradle.kts`.** JetBrains' official [Kotlin LSP documentation](https://kotlinlang.org/docs/kotlin-lsp.html) lists Gradle and Maven JVM project support, but support for Gradle Kotlin DSL scripts is a separate gap. The Kotlin LSP's [Gradle Kotlin DSL issue #55](https://github.com/Kotlin/kotlin-lsp/issues/55) was closed on 2026-11-20 as a duplicate of [YouTrack LSP-2174](https://youtrack.jetbrains.com/issue/LSP-2174). Do not infer build-script navigation from JVM-project import support.
- **Official LSP versus editor integration:** the official server is Alpha and is designed for LSP editors, but its releases are generally tested with VS Code. Zed's docs make it the default for Kotlin; an open [WSL report](https://github.com/Kotlin/kotlin-lsp/issues/310), updated 2026-11-26, describes intermittent failures in Zed on WSL. This is a report, not a reproduced result here.
- **Legacy defaults matter:** the [`fwcd/kotlin-language-server` README](https://github.com/fwcd/kotlin-language-server) says it is deprecated now that the official server exists. Helix and the documented Emacs integrations still point to it. `lsp-mode` has an open [request to support the official server](https://github.com/emacs-lsp/lsp-mode/issues/4836); a user-reported custom setup in that issue did not navigate reliably.
- A standalone official-server archive observed during this research was **373,436,172 bytes**. It was not downloaded or smoke-tested. Kotlin navigation through any editor remains unverified here.

## Direct language-server smoke checks

These were protocol-level checks on Linux fixtures, not tests inside Zed, VS Code, Emacs/Spacemacs, Helix, or a JetBrains IDE.

| Language/server | Result |
|---|---|
| TypeScript — `typescript-language-server` 6.1.0 with TypeScript 5.9.3 | In a two-file project, definition from an import/use resolved to the other file; references included the declaration, import, and call sites across both files. |
| JavaScript — same TypeScript server | In a separate `jsconfig.json` project, definition from a call resolved to the other file; references included declaration, import, and call sites across both files. |
| Python — Pyright 1.1.414 | Definition across two files resolved; references included the definition, import, and call. |
| Go — `gopls` v0.24.0 with Go 1.27.4 | In a two-package module, definition resolved to the exported declaration and references crossed the package boundary. |
| CSS — `vscode-css-language-server` from `vscode-langservers-extracted` 4.10.0 | A custom property definition and reference resolved within one file. A use of a property declared in a file brought in with `@import` did not resolve to that declaration in this fixture. |
| HTML — `vscode-html-language-server` from `vscode-langservers-extracted` 4.10.0 | Definition and references on the tested `id` and `class` names returned no results in the one-file fixture. This does not test every HTML navigation feature or other server. |
| Kotlin | Not tested; see the archive size and integration caveats above. |

## Platform and verification limits

The language-server probes ran on Linux against local fixtures. No editor binary was available, and no macOS, Windows, WSL, SSH-remote, or JetBrains IDE integration was exercised. [VS Code documents remote WSL](https://code.visualstudio.com/docs/remote/wsl), where workspace extensions and language tooling run on the remote host, but that documentation is not a test of these server/project combinations. The Zed WSL issue above is the only platform-specific Kotlin signal found; it is not enough to establish general WSL behavior.

**Practical implication for #37:** carry the documented client/server combinations forward as candidates, but treat editor integration, real Gradle/Kotlin behavior (especially `.gradle.kts`), and WSL reliability as targeted trials—not settled facts. No viewer ranking or final choice is made here.

## Primary sources

- Viewer docs: [Zed language support](https://zed.dev/docs/languages), [VS Code language docs](https://code.visualstudio.com/docs/languages/overview), [lsp-mode language docs](https://emacs-lsp.github.io/lsp-mode/page/languages/), [Helix language support](https://docs.helix-editor.com/lang-support.html), and [IntelliJ IDEA supported languages](https://www.jetbrains.com/help/idea/discover-intellij-idea.html).
- Kotlin: [Kotlin LSP](https://kotlinlang.org/docs/kotlin-lsp.html), [Zed Kotlin](https://zed.dev/docs/languages/kotlin), [Kotlin by JetBrains for VS Code](https://marketplace.visualstudio.com/items?itemName=JetBrains.kotlin-server), [Spacemacs Kotlin layer](https://github.com/syl20bnr/spacemacs/blob/develop/layers/%2Blang/kotlin/README.org), and the [legacy server README](https://github.com/fwcd/kotlin-language-server).
- Server semantics and documented limits: [VS Code CSS](https://code.visualstudio.com/docs/languages/CSS), [gopls navigation](https://go.dev/gopls/features/navigation), and [Pyright](https://github.com/microsoft/pyright).
