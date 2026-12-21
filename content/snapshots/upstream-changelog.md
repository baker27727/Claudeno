# Upstream snapshot — Claude Code CHANGELOG

Last observed version: 2.1.353

> This file is maintained automatically by `scripts/watch-upstream.ts`.
> It stores the last-seen upstream CHANGELOG so daily diffs can be computed.

# Changelog

## 2.1.353

- Skills from MCP servers are now generally available
- Added `earlier_results` to `claude -p --output-format json`: the answers of earlier turns, when background work starts another turn
- Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt
- Added image thumbnails to the fullscreen transcript in Ghostty and kitty, except on third-party providers; click to enlarge, or set `CLAUDE_CODE_IMAGE_THUMBNAILS=0` to turn them off
- Added tooltips that show a link's address on hover in fullscreen, except on third-party providers
- Added a hand pointer over buttons and links in fullscreen in Ghostty, kitty and foot, except on third-party providers
- Added retirement warnings for Claude Opus 4.1, which retires on Bedrock on January 8, 2027 and was retired on Vertex on September 14, 2026; use `/model` to switch
- Added a Claude in Chrome section to `claude doctor` that shows when your organization's policy disables it and names the policy key
- Added `claude doctor` warnings on macOS and Linux for Windows-style sandbox paths in your own settings, and for a managed `sandbox.enabled: false` that turns off your own sandbox setting
- Mods: Added an `{ asApp: true }` option to `$.mcp.call`, to call MCP tools marked app-only (`_meta.ui.visibility: ["app"]`), which stay hidden from the model
- Fixed an invalid managed `sandbox` value, such as `false`, turning the sandbox on and blocking all sites on macOS (regression in 2.1.352)
- Fixed a plugin's settings, secrets and data being deleted before managed `pluginRedirects` could move the plugin, when its old marketplace stopped listing it and `forceRemoveDeletedPlugins` was on
- Fixed subagents starting in an empty folder after the folder Claude Code was started in is renamed or removed (regression in 2.1.348)
- Fixed `--teleport` refusing to switch to a cloud session's branch after a push from elsewhere, such as GitHub's Update branch: it now takes the session's own last commit (regression in 2.1.348)
- Fixed `find` commands in the Bash tool that use both `-prune` and `-delete` deleting files in the pruned folder (macOS and Linux); such commands are now refused
- Fixed `/rewind` overwriting or deleting files that only the previous conversation edited, after `/resume` into a conversation with no checkpoints
- Fixed `/rewind` restoring the wrong text on macOS and Windows after resuming a compacted session without a restart, and, in resumed sessions, skipping files changed by a prompt you had taken back
- Fixed Claude overwriting your saved edits to a small file after you @-mentioned other lines of it, and to a Jupyter notebook that you saved while Claude was reading it
- Fixed `claude purge` deleting memory and other files shared with a similarly named project (it now leaves and lists them), and skipping some subfolders' sessions
- Fixed sandboxed commands losing the end of an HTTPS download when the server closes the connection first, as it does for Python's `urllib` (anthropics/claude-code#99650)
- Fixed a queued message, a background task's report or an active `/goal` restarting work you had stopped, on Bedrock, Vertex and Foundry, or with telemetry off
- Fixed background commands being stopped when the terminal is closed while a session is still moving to the background
- Fixed Claude missing finished background commands and agent results when you stop background agents with Ctrl+X Ctrl+K
- Fixed `claude -p` and the SDK returning an empty result when a reply switched to a fallback model partway through
- Fixed `structured_output` missing from `claude -p --output-format json --json-schema` when background work or another session's message started a later turn
- Fixed every later message in a conversation failing with an API error after Claude made a tool call with very deeply nested input
- Fixed every turn failing with a 400 error when the system prompt was only whitespace
- Fixed Claude writing made-up tool calls and test results when all tools are turned off with `--tools ""`
- Fixed Claude being told you refused every queued tool call when you said No to one, and, in the desktop app and VS Code, that you refused a running call when you denied another
- Fixed tool calls that Claude put after a short `sleep` or Playwright's `browser_wait_for` running before the wait ended, which could show Claude a stale page or file
- Fixed auto mode denying some actions because its safety check failed when it ran on Opus 5
- Fixed Claude not using an MCP web search or fetch tool in auto mode when settings deny the built-in `WebSearch` or `WebFetch`
- Fixed file reads and searches that Claude had lined up but not started still asking for approval after you switch to auto mode
- Fixed auto mode refusing a tool call once, so that Claude had to send it again, after a hook changed that call or an earlier one in the same reply
- Fixed permission prompts not showing why auto mode asked about a file, Chrome or a workflow
- Fixed `SubagentStop` hooks being unable to block a subagent that reports through `SubagentHandback` (up to `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` times); `last_assistant_message` now holds that report
- Fixed `FileChanged` hooks no longer firing for their `matcher` files after a Bash command ended in a folder outside the project
- Fixed attached images and files being dropped ahead of newer tool screenshots in long sessions on Bedrock, Vertex, Foundry and gateways, and Claude saying you never attached a dropped image or PDF
- Fixed idle compaction repeating after every pause, while freeing almost nothing, in sessions with many tools or large instruction files
- Fixed Claude Desktop's Code tab and cloud sessions saying nothing when automatic compaction keeps failing
- Fixed MCP tool calls failing with "transport dropped mid-call" or "connection closed" when only an HTTP server's notification stream had dropped, or while waiting for you to answer its question
- Fixed Claude Code not reconnecting to HTTP MCP servers that answer with errors such as "Invalid session ID" after a restart
- Fixed a case where an MCP tool call could run twice after an HTTP server rejected another request's credentials
- Fixed the debug log missing stderr from connected local (stdio) MCP servers
- Fixed MCP tool list changes being missed while a tool call started just after the server connected was running, and new tools disappearing when an older tool list arrived late
- Fixed Stop not ending an MCP tool call waiting for its server to restart, or, in cloud, SDK and Remote Control sessions, a Bash command still running after a message interrupted the turn
- Fixed marketplace and plugin installs and updates failing when git is set up for Git LFS but `git-lfs` is missing; installs now say when files came as LFS pointers
- Fixed holding Enter after `/plugin`, `/plugin enable`, `/plugin disable` or Uninstall accidentally installing plugins or turning the wrong one on or off
- Fixed `claude plugin install --config` saying only "already installed" after it saved new option values (anthropics/claude-code#102304)
- Fixed `claude plugin validate --strict` passing a `commands`, `outputStyles` or `workflows` file in `plugin.json` that never loads because of its extension (anthropics/claude-code#114158)
- Fixed sometimes being signed out after pressing Ctrl+C at startup, or holding it to quit on macOS, while Claude Code was renewing your login
- Fixed the saved login not being picked up at startup on macOS when `CLAUDE_CONFIG_DIR` is set in your own settings
- Fixed Claude Code staying on the Team plan until the next `/login` after an organization moved to Enterprise
- Fixed organization policy and managed settings not loading behind proxies that reset connections sent with `Proxy-Connection: close` or without ALPN
- Fixed Bash commands never running where a login file such as `~/.bash_profile` starts another shell with `exec`, and `module load` and `spack load` failing with "command not found" errors
- Fixed every Bash command in the desktop app's Code tab waiting again for slow login files such as `~/.zprofile`
- Fixed Grep and Glob answering "No files found" when the session's folder, or a network or WSL folder given as `path`, doesn't exist
- Fixed web searches failing when Claude wrote an allowed or blocked site as a URL or with a leading wildcard, such as `*.example.com`
- Fixed WebFetch not saying that it had switched an `http://` address to HTTPS when the site refused the connection (anthropics/claude-code#100990)
- Fixed `@` finding no files after running `/clear` while a large repository was being indexed, or when a folder in the project's `.claude` gives an I/O error
- Fixed background sessions being unable to edit files in a git repository with no commits; they now edit the folder directly until the first commit
- Fixed `ultrathink` being ignored when the prompt starts with a file path
- Fixed `claude install` reporting success when interrupted with Ctrl+C (it now exits with code 130), and `claude doctor` reporting search as OK when the bundled ripgrep fails
- Fixed Claude missing cloud scheduled tasks past the first 20 when listing them
- Fixed `/run-skill-generator` missing an app's existing run skill when started from the root of a monorepo (anthropics/claude-code#81842)
- Fixed the "bash output unavailable" notice blaming another Claude Code process for every failed read (anthropics/claude-code#89161)
- Fixed a subagent with `memory` and `isolation: worktree` leaving an empty memory folder in the parent session's directory (anthropics/claude-code#103308)
- Fixed the sandbox's network prompt going missing after a queued command or message, or a teammate's report, including when several sites were blocked
- Fixed a fullscreen crash when clicking the blocked command, resizing the window or opening a background session while a sandbox prompt was showing
- Fixed `claude agents` cutting long questions to one line, and a background session's second question disappearing after the first was answered
- Fixed instructions meant for Claude showing in the output of commands whose network access the sandbox blocked, and, in the Claude apps, in place of a nested subagent's report
- Fixed washed-out colors in WSL sessions started from Windows Terminal (anthropics/claude-code#96982)
- Fixed links such as `http://localhost:3000` breaking when Chinese, Japanese or Korean text follows the port, and non-English text that Claude copied with `pbcopy` in Claude Desktop pasting garbled
- Fixed vim mode treating a Latin word and the Japanese, Chinese or Korean text next to it as one word (anthropics/claude-code#103206)
- Fixed `/diff` counting an extra blank line for each file Claude created (anthropics/claude-code#93710), and cutting long repository names in its tabs so that they looked the same
- Fixed fullscreen mode scrolling on mouse moves in urxvt after the wheel was turned (anthropics/claude-code#110876), and a blank row under full-width tool summaries (anthropics/claude-code#105395)
- Fixed `/stats` bullets not matching the chart's colors (anthropics/claude-code#85473), and inline code in replies ignoring a custom theme's `permission` color (anthropics/claude-code#73837)
- Fixed VoiceOver skipping some short replies in screen reader mode in macOS Terminal
- Fixed VoiceOver reading only part of the first `/` or `@` suggestion you arrow to in screen reader mode in macOS Terminal
- Fixed VoiceOver not saying the new permission mode in screen reader mode in macOS Terminal, after Shift+Tab or approving a plan or all edits
- Fixed NVDA skipping parts of yes/no questions in screen reader mode on Windows
- Agent teams: Fixed `TaskUpdate` not warning when an agent claims a task that is still blocked (anthropics/claude-code#101029)
- Mods: Fixed a theme set with `$.config.set` not applying until restart, and not showing in the next `$.config.list()` (anthropics/claude-code#102379)
- Mods: Fixed `$.mcp.call` losing `structuredContent`, `_meta` 