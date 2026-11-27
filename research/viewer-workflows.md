# Project viewer workflows across macOS and WSL

**Checked:** 2026-11-27
**Scope:** Platform fit, workflow shape, external-change freshness, setup, and
architectural footprint for local macOS checkouts, Windows with code in WSL,
and browsing a live WSL checkout from a Mac over the existing SSH route.
This is a source-based comparison, not a benchmark or a final ranked shortlist.
Language-server coverage for the baseline languages is covered separately by
[#39](https://github.com/malchmih/dotfiles/issues/39).

## Findings at a glance

- **VS Code is the most fully documented cross-setup GUI workflow.** Use the
  normal macOS app locally, the Windows app plus its WSL extension for code in
  WSL, and Remote - SSH from macOS to a reachable WSL SSH endpoint. The client
  stays local while a server and workspace extensions run with the code.
- **Zed documents the same three broad shapes:** a macOS app, a Windows app
  that opens WSL folders, and a local GUI connected to an SSH remote server.
  Its project search and working-tree diff are strong on paper, but current
  first-party bug reports include stale buffers and project trees—including
  SSH remote and WSL reports. Freshness needs a trial before relying on it for
  reviewing external agent changes.
- **Emacs with Spacemacs is feasible in all three setups, but it is a
  configurable environment rather than a turnkey remote-project browser.**
  Run Emacs/Spacemacs locally on macOS, in WSL (GUI through WSLg or terminal),
  or use macOS Emacs with TRAMP over SSH. Spacemacs adds a package/layer
  bootstrap; TRAMP's remote auto-revert is off by default.
- **Helix is the terminal-only option that can live next to the checkout.**
  Install and run it on macOS or inside WSL; for Mac-to-WSL, SSH to WSL and run
  Helix there. It has workspace regex search and Git change indicators, but
  not a GUI diff-review surface. Its upstream file-watcher PR remains open, so
  the current documented fallback for external changes is manual reload.
- **No comparable startup, navigation-latency, or memory measurements were
  found or run.** The performance and footprint comparisons below are explicit
  architecture-based expectations, not measured rankings. VS Code publishes
  a minimum/recommended memory spec for its remote SSH host; equivalent
  comparable numbers are not published for the others.

## Setup matrix

| Viewer | Local macOS checkout | Windows, code in WSL | Mac → live WSL checkout |
|---|---|---|---|
| **VS Code (GUI)** | Install the macOS app and open the project folder. | Install the Windows app and WSL extension. Open the folder from a WSL shell with `code .` or connect to the distro from the app. The Windows UI is local; VS Code Server, terminals, and most workspace extensions run inside WSL. | Use Remote - SSH with the existing host alias and open the WSL path. This assumes the alias reaches an SSH server in WSL. If the alias instead reaches the Windows host, VS Code documents a two-stage Remote - SSH-to-Windows, then WSL-extension workflow. |
| **Zed (GUI)** | Install the macOS app and open a local folder. | Install the Windows app, then use `projects: open wsl` to select a WSL distro and project. The app requires a DirectX 11-capable GPU on Windows. | Connect the macOS app to the existing SSH host alias and open the remote path. Zed installs/starts its headless remote server. Its SSH client reads the local OpenSSH config. |
| **Emacs / Spacemacs** | Install Emacs; Spacemacs is an Emacs configuration layered on top. Use a GUI build for a native Mac window. | Run Linux Emacs/Spacemacs inside WSL. Spacemacs recommends WSL 2 plus WSLg, especially a PGTK/Wayland Emacs build; a terminal-only `emacs -nw` workflow avoids the Linux GUI path. Windows 10 build 19044+ or Windows 11, WSL 2, and a vGPU driver are Microsoft's documented WSLg prerequisites. | Keep Emacs/Spacemacs on the Mac and visit a TRAMP path such as `/ssh:wsl-dev:/absolute/path/to/repo`. TRAMP uses SSH and can run remote commands; remote refresh and process startup need deliberate configuration/testing. |
| **Helix (TUI)** | Install `hx` (for example, `brew install helix`) and run it in a terminal on the Mac. | Install the Linux package in WSL and run `hx /path/to/repo` in the WSL terminal. | SSH to the WSL host and run `hx /absolute/path/to/repo` there. The editor process is remote and the UI is rendered in the SSH terminal; this is not a Mac GUI remote-project window. |

The existing SSH route is left untouched. For VS Code, Zed, or TRAMP to run
workspace tools against WSL, the selected connection must reach the WSL files
and provide a shell on the Linux side. The exact alias endpoint and its current
reachability were not independently tested here.

## Reading and review workflow

| Viewer | Highlighting and project text search | Working-tree review | External changes and tree freshness |
|---|---|---|---|
| **VS Code** | Syntax highlighting and workspace search are built into the editor; workspace search uses ripgrep and supports regex/include/exclude filters. | Source Control lists changed and staged files; selecting a file opens the diff editor. | Remote SSH/WSL watchers run in the target filesystem. Microsoft's watcher guidance says Linux uses inotify and warns that operating systems can drop events and that some filesystems/drivers do not guarantee notifications. Treat as the clearest documented fit, not an absolute guarantee. |
| **Zed** | Tree-sitter highlighting is part of the editor; project-search results are shown as a multibuffer. | Git Panel and Project Diff expose working-tree files and editable diffs; Zed documents immediate reflection of command-line Git changes. | Official docs describe remote projects, but first-party issue reports describe stale external file contents and missing tree entries. Issue #38109 is closed and includes merged fixes, yet its maintainer pinned a Sep 2026 note saying investigation continued; users reported staleness on WSL2 and as recently as Nov 2026. A separate report reproduces a stale tree over Mac-to-Linux SSH. Verify the exact local/remote flow. |
| **Emacs / Spacemacs** | Emacs major modes provide syntax-aware display. Built-in `project.el` can search project files with regexp; Spacemacs can add search packages such as ripgrep-backed tools depending on its layers. | Plain Emacs has VC; Spacemacs' optional `git` layer uses Magit for status, files, hunks, and diffs. Magit is a stronger review surface than relying on raw TRAMP file access alone. | Local buffers can use Auto Revert. GNU documents that Auto Revert skips remote files by default because checking them is usually too slow; `auto-revert-remote-files` opts in. TRAMP/Dired can access remote files, but remote tree and process operations add round trips. |
| **Helix** | Tree-sitter syntax highlighting, a file explorer, and a global regex-search picker are documented. | Diff gutters show Git-added/removed/changed lines, and a changed-file picker lists changed files. The documented built-ins are not a multi-file staged/unstaged diff-review panel; use Git CLI or another diff UI for a fuller review. | The command reference provides `:reload` and `:reload-all`. Upstream PR #14544 proposes workspace file watching and automatic reload, but is still open as of 2026-11-27. Do not assume it is shipped in the normal build. |

All four have a basic syntax-highlighting and text-search story. Semantic
definition/reference navigation is a separate question: it depends on language
servers or configured Emacs backends and is intentionally not evaluated here.

### What each deployment actually runs

- **VS Code local macOS:** the app, local UI extensions, and local workspace
  services.
  **Windows + WSL:** Windows app/UI plus a VS Code Server and workspace
  extensions in the selected WSL distro.
  **Mac + WSL over SSH:** Mac app/UI plus VS Code Server and remote extensions
  on the SSH target. Search, file watching, Git status, and tools act on the
  checkout where the workspace server runs.
- **Zed local macOS:** the native app handles the UI and local workspace.
  **Windows + WSL:** the Windows app opens the selected WSL distro.
  **Mac + WSL over SSH:** the Mac app handles the UI while a Zed headless server
  on WSL handles project files, language servers, tasks, and terminals. Initial
  remote setup downloads a version-matched server (or can upload it over SSH
  when configured). Zed advises opening a specific project rather than very
  large roots (e.g. `/` or `~` with over 100,000 files).
- **Emacs / Spacemacs local macOS:** the local Emacs process owns the GUI and
  buffers. **Windows + WSL:** the Emacs process itself runs inside the Linux
  distro, either as a WSLg GUI or in a terminal. **Mac + WSL over SSH:** the
  Emacs GUI stays on the Mac; TRAMP connects to the remote files and starts
  remote commands when needed. There is no separate editor server to install.
- **Helix local macOS:** a local terminal process. **Windows + WSL:** a Linux
  terminal process inside WSL. **Mac + WSL over SSH:** a Helix process in WSL
  rendered through the SSH terminal. There is no separate graphical client or
  editor-server service; language servers, if configured, run alongside Helix
  where it runs.

## Footprint, responsiveness, and setup costs

These are architectural signals, **not measured performance results**:

- **VS Code:** most moving parts in the remote cases: a desktop client plus a
  server and remote extensions. Microsoft says Remote - SSH hosts need 1 GB RAM
  minimum and recommends at least 2 GB RAM and a 2-core CPU. WSL is local, so
  its server/extensions consume WSL resources. This is the highest documented
  remote-side baseline here. Workspace search uses ripgrep; ignoring/excluding
  generated directories matters for search CPU and responsiveness.
- **Zed:** a local GUI plus a remote headless server in SSH mode. The docs do
  not give a comparable server RAM baseline. The Windows GUI needs a supported
  GPU; Zed says virtualized graphics may degrade performance. Very large
  workspace roots are a documented browsing limitation. Product performance
  claims are not a substitute for timing this specific checkout.
- **Emacs / Spacemacs:** basic Emacs plus TRAMP does not require an IDE server,
  but TRAMP's manual explicitly warns that remote asynchronous-process
  initialization has substantial overhead per process invocation; SSH
  connection sharing and direct-async options can change the tradeoff. Remote
  Auto Revert is disabled by default for latency reasons. Spacemacs adds an
  Emacs 28.2+ prerequisite, a Git checkout, GNU Tar, first-launch package
  bootstrap, and layer/package choices. Its actual startup and memory depend
  heavily on configured layers; no general benchmark is supplied.
- **Helix:** a TUI avoids a desktop workbench and separate editor server, so
  lower UI overhead is a reasonable expectation, not a measured fact. For
  Mac-to-WSL the editor runs remotely and every interaction shares SSH/terminal
  latency. Install Helix on each local OS where it is used, or just inside WSL
  for the remote session. Full semantic navigation still brings the cost of
  separately installed language servers, which is outside this comparison.

No source here establishes which option starts fastest or has the lowest
steady-state memory on the same Mac/WSL hardware, checkout, and extension/LSP
set. A short trial should time cold start, reopen, first project search, first
navigation, and working-tree diff loading with the actual repository and
external changes made by an agent. Those measurements are still needed before
using speed/resource as a confident ranking criterion.

## Workflow conclusions (not a final ranking)

- For a **single cross-platform GUI**, VS Code and Zed both document all three
  deployment shapes. VS Code has the more explicit remote filesystem/server
  contract and review UI. Zed has a similar architecture and review UI, but
  external-refresh reports make a freshness smoke test a prerequisite.
- **Emacs/Spacemacs can also be one viewer** across Mac, WSL, and SSH if its
  customization and key-driven workflow are acceptable. Spacemacs is not a
  separate remote IDE: it uses Emacs's TRAMP support and its own enabled
  layers. The cost is configuration/bootstrap, and remote refresh must be
  enabled and tested.
- **Helix can be one viewer only if a terminal UI is acceptable** in all three
  contexts. It is the most direct way to run the viewer beside the files, but
  its native review is less complete and the upstream automatic-watcher work
  has not landed.
- A two-viewer setup is not forced by platform support alone. It may be
  justified if a terminal viewer's responsiveness or a GUI's working-tree diff
  is materially better in a trial, or if a GUI's external refresh cannot be
  trusted. The language-support ticket and the ranking ticket should combine
  those outcomes rather than infer a winner from this note.

## Primary sources

### VS Code and WSL

- [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl) — Windows
  app, WSL extension, server/extension placement, opening a distro, and the
  documented SSH-to-Windows-then-WSL flow.
- [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)
  — SSH server architecture, remote extension placement, SSH config, setup,
  and remote host memory/CPU requirements.
- [Search across files and editor basics](https://code.visualstudio.com/docs/editing/codebasics)
  — workspace search and ripgrep.
- [VS Code language features](https://code.visualstudio.com/docs/languages/overview)
  — built-in syntax highlighting and language-feature model.
- [Source control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
  — changed-file list and diff editor.
- [VS Code File Watcher Issues](https://github.com/microsoft/vscode/wiki/File-Watcher-Issues)
  — remote watcher location, OS-specific backends, and event-loss caveats.
- [VS Code File Watcher Internals](https://github.com/microsoft/vscode/wiki/File-Watcher-Internals)
  — watcher architecture and exclusions.
- [Microsoft: Run Linux GUI apps with WSL](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps)
  — WSLg prerequisites and GUI-app integration.

### Zed

- [Remote Development](https://zed.dev/docs/remote-development) — local UI /
  remote server split, SSH config, setup, WSL opening, server install, and
  large-directory caveat.
- [Zed on Windows](https://zed.dev/docs/windows) and
  [Installing Zed](https://zed.dev/docs/installation) — Windows WSL support,
  GPU and OS requirements, and macOS/Windows installation.
- [Zed Multibuffers](https://zed.dev/docs/multibuffers) — project search
  results and references in multibuffers.
- [Zed language configuration](https://zed.dev/docs/configuring-languages) —
  Tree-sitter syntax highlighting and its relation to language servers.
- [Zed Git](https://zed.dev/docs/git) — Git Panel, Project Diff, and stated
  reflection of command-line changes.
- [Zed Project Panel](https://zed.dev/docs/project-panel) — project tree,
  Git status, search entry points, and external-filesystem limitations.
- [Zed issue #38109](https://github.com/zed-industries/zed/issues/38109) —
  external file/tree staleness reports, merged watcher fixes, and maintainer
  note (Sep 2026) that investigation was ongoing; issue comments include
  WSL2 and later reports.
- [Zed issue #59364](https://github.com/zed-industries/zed/issues/59364) —
  specific Mac-client / Linux-SSH report for externally created files.

### Emacs and Spacemacs

- [GNU Emacs: Remote Files](https://www.gnu.org/software/emacs/manual/html_node/emacs/Remote-Files.html)
  — SSH/TRAMP remote filename access.
- [TRAMP: Remote processes](https://www.gnu.org/software/emacs/manual/html_node/tramp/Remote-processes.html)
  — remote command execution and process-start overhead.
- [GNU Emacs: Auto Revert](https://www.gnu.org/software/emacs/manual/html_node/emacs/Auto-Revert.html)
  — local and remote external-change behavior and Dired refresh.
- [GNU Emacs: Font Lock](https://www.gnu.org/software/emacs/manual/html_node/emacs/Font-Lock.html)
  — syntax-oriented highlighting in major modes.
- [GNU Emacs: Project commands](https://www.gnu.org/software/emacs/manual/html_node/emacs/Project-File-Commands.html)
  — project file search, Dired, and VC directory.
- [GNU Emacs: Version Control](https://www.gnu.org/software/emacs/manual/html_node/emacs/Version-Control.html)
  — built-in VC and refresh behavior.
- [Spacemacs README and installation guidance](https://github.com/syl20bnr/spacemacs#readme)
  — supported Emacs version, macOS/Windows/WSL setup, package bootstrap, and
  optional ripgrep.
- [Spacemacs Git layer](https://github.com/syl20bnr/spacemacs/blob/develop/layers/%2Bsource-control/git/README.org)
  — optional Magit layer, status/diff workflow, and commands.

### Helix

- [Helix installation](https://docs.helix-editor.com/install.html) and
  [package managers](https://docs.helix-editor.com/package-managers.html) —
  macOS, Linux/WSL, and Windows installation options.
- [Helix commands](https://docs.helix-editor.com/commands.html) — reload,
  reload-all, global search, changed-file picker, and diff-related commands.
- [Helix pickers](https://docs.helix-editor.com/pickers.html) — workspace
  regex search and file explorer.
- [Helix editor settings](https://docs.helix-editor.com/master/editor.html) —
  Git diff gutter.
- [Helix language support](https://docs.helix-editor.com/lang-support.html) —
  syntax highlighting and Tree-sitter support.
- [Helix PR #14544](https://github.com/helix-editor/helix/pull/14544) —
  proposed external-file watcher; open on 2026-11-27, so not treated as
  released behavior.
