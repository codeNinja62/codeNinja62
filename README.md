# Sameer Ahmed

Final-year CS student at NUST, Pakistan (graduating March 2027). I write systems code in C, C++, Go and TypeScript.

Everything below links to code you can read and run.

## Selected projects

**[Interlock](https://github.com/interlock-ai/interlock)** · TypeScript · my final-year project, in active development
Early conflict detection for parallel AI coding agents. A local daemon speculatively merges in-flight branches in shadow worktrees and catches conflicts git can't see: merges that apply cleanly but break the typecheck, build or tests. It warns agents through an MCP server and never writes to your repos. While building its file watcher I found a regression in Node's recursive `fs.watch` on Linux, opened [nodejs/node#66791](https://github.com/nodejs/node/issues/66791) and sent the fix in [#66792](https://github.com/nodejs/node/pull/66792).

**[SentinelFS](https://github.com/codeNinja62/SentinelFS-Artifact)** · C, libfuse3 · [write-up](https://www.researchgate.net/publication/400550761_SentinelFS_An_Iterative_Design_Study_in_the_Performance_Security_and_Efficiency_of_User-Space_Ransomware_Detection)
A FUSE filesystem that inspects writes with libmagic and Shannon entropy to catch encryption as it happens. A 100 MB write takes 1.01 s, which the write-up measures as 11.4× native ext4 rather than hiding. Resident memory is 6.9 MB. It also documents a header-spoofing evasion of magic-byte checks.

**[SparseFlow](https://github.com/codeNinja62/simASP)** · C++17
A 5-stage pipelined simulator for a RISC-V subset, with custom `LNZ` and `VLOAD` instructions, a direct-mapped cache, a 1-bit branch predictor and a cycle-by-cycle trace. 2.85–2.95× faster than a single-cycle baseline on 1,000-element sparse sums.

**[LexScript](https://github.com/codeNinja62/LexScript)** · Go
A compiler that turns contract logic, written as a finite state machine, into formatted Markdown or PDF. Output text comes from fixed templates, so the same input always produces the same document. Ships with a CLI and a VS Code extension.

**[Scrolliosis](https://github.com/codeNinja62/Scrolliosis)** · Kotlin, Jetpack Compose
An Android app that puts distracting apps behind a quiz written from your own notes. Built on an Accessibility Service, with release CI.

## Open source

Merged:

<!-- MERGED:START -->
| Project | Change | Merged |
| --- | --- | --- |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(exec): end a stopped command's programs on Windows](https://github.com/generalaction/emdash/pull/4026) | 2026-12-28 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(pty): make shell setup work in cmd, Git Bash and WSL](https://github.com/generalaction/emdash/pull/4024) | 2026-12-27 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [test: fix the most common Windows test failures](https://github.com/generalaction/emdash/pull/4017) | 2026-12-27 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(preview-detection): detect servers that listen on every IPv6 address](https://github.com/generalaction/emdash/pull/4011) | 2026-12-26 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(terminals): keep route folders in file links](https://github.com/generalaction/emdash/pull/3997) | 2026-12-26 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(core): read config files that start with a byte order mark](https://github.com/generalaction/emdash/pull/3995) | 2026-12-26 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(conversations): open chat file links that point at a line range](https://github.com/generalaction/emdash/pull/3990) | 2026-12-26 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(repository): read scp-style remotes without a user](https://github.com/generalaction/emdash/pull/3986) | 2026-12-26 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(jira): keep line breaks, mentions and links in issue descriptions](https://github.com/generalaction/emdash/pull/3868) | 2026-12-25 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | [fix(projects): name a cloned project when its URL ends in a slash](https://github.com/generalaction/emdash/pull/3865) | 2026-12-25 |
| [appium/appium-wincore-driver](https://github.com/appium/appium-wincore-driver) | [fix(server): map the InvalidSelector error code to "invalid selector"](https://github.com/appium/appium-wincore-driver/pull/118) | 2026-10-29 |
| [appium/appium-wincore-driver](https://github.com/appium/appium-wincore-driver) | [fix(element): report unselectable elements as not selected](https://github.com/appium/appium-wincore-driver/pull/119) | 2026-10-29 |
| [appium/appium-wincore-driver](https://github.com/appium/appium-wincore-driver) | [fix(server): report a closed session window as "no such window"](https://github.com/appium/appium-wincore-driver/pull/107) | 2026-10-29 |
| [appium/appium-chromium-driver](https://github.com/appium/appium-chromium-driver) | [fix(chrome): detect the Chrome that ChromeDriver will launch on Windows](https://github.com/appium/appium-chromium-driver/pull/474) | 2026-10-21 |
| [appium/appium-wincore-driver](https://github.com/appium/appium-wincore-driver) | [fix(app): handle omitted and invalid setWindowRect fields](https://github.com/appium/appium-wincore-driver/pull/108) | 2026-10-20 |
| [DanMcInerney/pymetasploit3](https://github.com/DanMcInerney/pymetasploit3) | [Refactor authentication, payload handling, and fix session/console bugs](https://github.com/DanMcInerney/pymetasploit3/pull/109) | 2025-07-15 |
<!-- MERGED:END -->

In review:

<!-- OPEN:START -->
| Project | Change | Opened |
| --- | --- | --- |
| [nodejs/node](https://github.com/nodejs/node) | [fs: report errors from recursive watch events](https://github.com/nodejs/node/pull/66792) | 2026-10-16 |
<!-- OPEN:END -->

<sub>These tables refresh daily from the GitHub API, so nothing in them is hand-edited.</sub>

## How I work

I use AI coding tools. I read, run and can explain every line I submit, and I follow each project's AI policy.

## Contact

[sameer.cs@proton.me](mailto:sameer.cs@proton.me) · [LinkedIn](https://linkedin.com/in/sameerexplorer) · [sameer.pk](https://sameer.pk)
