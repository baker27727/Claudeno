# Upstream snapshot — Claude Code CHANGELOG

Last observed version: 2.1.357

> This file is maintained automatically by `scripts/watch-upstream.ts`.
> It stores the last-seen upstream CHANGELOG so daily diffs can be computed.

# Changelog

## 2.1.357

- Bug fixes and reliability improvements

## 2.1.356

- Bug fixes and reliability improvements

## 2.1.355

- Bug fixes and reliability improvements

## 2.1.354

- Added Claude Opus 5.6 (`claude-opus-5-6`), now the default Opus model on most plans and providers — 1M context, $4/$20 per Mtok
- Added Claude Sonnet 5.6 (`claude-sonnet-5-6`), now the default Sonnet model on most plans and providers — 1M context, $2/$10 per Mtok
- Changed Opus 5.5 and Sonnet 5.5 picks saved to your account to move to 5.6 (on Enterprise, once an admin allows it); model IDs in settings stay. To go back, use `/model claude-opus-5-5`
- Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over. Set it again with `/effort` or `/autocompact`
- On Enterprise plans, Opus 5.6 and Sonnet 5.6 are off at first, and an admin can turn them on. `opus`, `sonnet` and saved 5.5 picks then use them; the default stays on Opus 5.5 for now
- Opus 5.6 and Sonnet 5.6 aren't available yet on Amazon Bedrock's Mantle endpoint (`bedrock-mantle`)
- Added fast mode for Opus 5.6 on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed)
- Changed new sessions with fast mode on, in the terminal and VS Code, to stay on Opus 5.5 where Opus 5.6 can't run fast; pick Opus 5.6 in the model menu to switch
- Changed the default Opus to one that requires data retention, unless your organization is confirmed for zero data retention with it; to stay on Opus 5.5, set `ANTHROPIC_DEFAULT_OPUS_MODEL`
- Changed the Claude apps gateway to stay on the 5.5 models: `auto_include_builtin_models` leaves out Opus 5.6 and Sonnet 5.6, which are refused until an admin lists them under `models`
- Changed the default model on Microsoft Foundry to Sonnet 5.6. Deploy `claude-sonnet-5-6`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed
- Changed Amazon Bedrock to stay on an older Opus and Sonnet in the EU, Japan and Australia while they have no 5.6 profile; `ANTHROPIC_BEDROCK_REGION_PREFIX=global` moves all models to global profiles
- Changed Opus and Sonnet to 5.6 on Google Cloud's Agent Platform and most Bedrock regions. With no quota, requests fail or hang: set `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL`
- Changed `sonnet` and `opusplan` to Sonnet 5.6 in most Bedrock regions (was 4.5) and on Claude Platform on AWS (was 4.6), which turns the to-do list off; `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` keeps it
- Changed terminal and VS Code sessions moved to Sonnet 5.6 on Amazon Bedrock to start in auto mode if no mode is set; set `disableAutoMode` to `"disable"` to stop it
- Added sending local files to connectors that support it (terminal, VS Code, desktop app; not `-p`). Claude asks before the first file to each. On Team and Enterprise, an owner turns on File transfers
- Added saving files that connectors offer, in `connector-downloads` under `~/.claude/projects` (terminal, VS Code, desktop app; not `-p`). On Team and Enterprise, an owner turns on File transfers
- Added Shift+Up/Down (Apple Terminal: Ctrl+X then = or -) to set effort (on clouds, newest models only); not on Claude apps gateway or Claude API with telemetry off (anthropics/claude-code#61904)
- Added `sandbox.filesystem.ask`: paths that sandboxed commands can't open until you allow them on a prompt
- Added a notice when you resume a conversation in a terminal while it's still open in the desktop app or another terminal, because the two can't see each other's work
- Added a start-up warning and a `/status` line when auto memory's `MEMORY.md` is over its 200-line or 25KB load limit
- Added horizontal scrolling with the mouse for wide tables and code blocks in fullscreen, except on third-party providers; set `CLAUDE_CODE_HORIZONTAL_SCROLL=0` to wrap them instead
- Added image thumbnails to the fullscreen transcript in iTerm2 3.7.9 and later, except in tmux and on third-party providers
- Fixed `claude -p --json-schema` and workflow agents with a schema reporting success when the content filter stopped the reply (regression in 2.1.353)
- Fixed updates through npm failing on Linux and macOS when the home folder's path has a backslash (regression in 2.1.353)
- Fixed `/code-review --base <branch>` often reviewing that branch instead of your own changes (regression in 2.1.349)
- Fixed subagents limited to Read, Grep and Glob receiving your recent messages in auto mode (regression in 2.1.347)
- Fixed deleting a background session removing its worktree along with the uncommitted changes of another stopped session that was started inside it
- Fixed a background subagent with its own worktree editing your main checkout if it had changed nothing yet and was resumed after a usage limit or its turn limit
- Fixed worktrees and branches of finished agents sometimes being left behind when several agents end at the same time
- Fixed saves over sshfs emptying or corrupting a file when the server could not store the new content; the save now fails and the old file is kept
- Fixed the late or missing warning in the terminal when a broken link or a file in `~/.claude/projects` stops a conversation from being saved: it now shows at the first failed save and names the folder
- Fixed pressing Up after you queued a slash command such as `/clear` and then a message: it joined the two, so the message was never sent
- Fixed `claude -p` sometimes exiting before a background subagent reported back, when its Monitor or background command ended or it got a message just as it finished
- Fixed `claude -p` stopping background subagents and workflows after 10 minutes while a scheduled wakeup still kept the run open
- Fixed `claude -p` sometimes staying open after background work had finished, and then ending on a second answer, because of a fallback timer that Claude had set
- Fixed `claude -p` sometimes printing no reply when it was stopped by SIGTERM or Ctrl+C while waiting for background work
- Fixed `claude -p` exiting 1 with "No messages returned from query" when a usage-limit update arrived after the result (anthropics/claude-code#103253)
- Fixed `claude -p --json-schema` returning no structured output when `--agent` names an agent with a `tools` list
- Fixed prompt cache misses after a restart in `claude -p` and Agent SDK sessions, caused by a hint about charts in the system prompt that came and went
- Fixed a subagent losing the result of its own subagent if that ran over two minutes, in cloud sessions
- Fixed Claude blindly repeating a tool call after a cloud session was shut down mid-reply: it's now told that the call had started and its outcome is unknown
- Fixed Claude stopping partway to ask what to do when you request more subagents than can run at once: it now starts the rest as others finish
- Fixed Claude sometimes launching the next batch of subagents right after you stop all agents with Ctrl+X Ctrl+K
- Fixed the web search limit not resetting for running subagents after you send a follow-up message in the desktop app, VS Code and cloud sessions
- Fixed `claude stop`, `attach`, `logs`, `respawn` and `rm` not accepting the full session ID that `/status` shows
- Fixed the reply box in `claude agents` closing when the list re-sorted, which sent the rest of the reply to a new or different session
- Fixed reminders and `/loop` running twice when a session is open in two windows: they now run once, in the window you last wrote in
- Fixed Claude sometimes starting again by itself while a `/goal` is active: within a minute after you press Esc, or at a check-in after a usage limit resets when you've turned off auto-continue
- Fixed `/goal` not setting a goal, or losing the file, when sent with a file attached in cloud and Remote Control sessions
- Fixed `claude --model default` failing on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry when the default model isn't enabled
- Fixed turns failing on Foundry, Bedrock and Vertex when a model alias and its `--fallback-model` or `fallbackModel` list were all unavailable: an older version of the model now answers
- Fixed skills and commands with `model: opus` or `sonnet` using the session's model when `availableModels` or your organization allows only an older version
- Fixed the offer of a newer model on Bedrock and Vertex: a Yes could move a pinned model to another region, such as from `eu.` to `global.`, and the offer came back if project settings pin the model
- Fixed `/model` replacing a saved alias such as `sonnet` or `opus[1m]` with a fixed model ID when you pressed Enter on its row with a third-party provider, so it stopped following newer models
- Fixed picking Sonnet in `/model` on Microsoft Foundry or Bedrock Mantle making later sessions fail when the newest Sonnet isn't available
- Fixed requests failing when a Claude apps gateway lists a model only under a provider's ID, such as `eu.anthropic.claude-opus-5-5`, and `haiku` and background requests when it lists only Haiku 5.5
- Fixed conversations on the default model sometimes switching models when the login expired partway through and was renewed with `/login`
- Fixed a session staying on a skill's or command's `model`, meant for one turn, after you move it to the background or use `--continue` or `--resume`
- Fixed fast mode staying on for the rest of the turn and in subagents after it was switched off
- Fixed long replies on Microsoft Foundry and Google Vertex AI being cut off after 5 minutes while the server was still sending keep-alive pings
- Fixed long answers on Amazon Bedrock never arriving, or being given up after 5 minutes and requested again, with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` set or after a stream fails
- Fixed every message and `/compact` failing with "does not support image input" after an image reached a model that takes none; it now answers without images instead of using `--fallback-model`
- Fixed an API error when a damaged PNG was read or pasted, and good images being dropped from the conversation when the Claude API refused a damaged one beside them
- Fixed every later message failing behind some gateways after a command printed NUL bytes, as `find -print0` does
- Fixed sign-in failing for some MCP servers that use Microsoft Entra ID, because Claude Code added a slash to the server's address
- Fixed `claude mcp login` signing you out of the MCP server when run without a terminal, such as in CI or over `ssh` without `-t`
- Fixed `/mcp` and `claude mcp list`, `get` and `login` showing raw HTML when an MCP server answers client registration with an error page; they now say what to check, such as the API key
- Fixed `mcp_tool` hooks sometimes being skipped just after their MCP server's session expired, mainly in `claude -p` and the SDK, and staying off after a remote HTTPS server had refused connections; set `"onFailure": "block"` to block the action when the hook gives no answer
- Fixed SessionStart, Setup, CwdChanged and FileChanged hooks being skipped when the config folder is read-only
- Fixed prompt hooks giving no verdict behind a gateway that doesn't serve the default model yet: they now also try the older model that the conversation falls back to
- Fixed a plugin newly enabled in server-managed settings staying off in VS Code and the desktop app while older settings were cached
- Fixed a missing warning for MCP deny and ask rules with a `C:/` path and no parameter name, and Claude not being told when a rule it saves, such as a `Write(path)` deny rule, won't work
- Fixed auto mode blocking safe actions behind gateways that send the stop reason `END_TURN` in capitals
- Fixed auto mode asking for permission when `cp`, or `sed -n` with `$` or a pattern, only reads a file through a symlink that leads out of the working directories
- Fixed auto mode making parallel subagents repeat Claude in Chrome actions when they work on different sites
- Fixed memory growing with every tool c