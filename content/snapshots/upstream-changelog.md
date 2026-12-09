# Upstream snapshot — Claude Code CHANGELOG

Last observed version: 2.1.337

> This file is maintained automatically by `scripts/watch-upstream.ts`.
> It stores the last-seen upstream CHANGELOG so daily diffs can be computed.

# Changelog

## 2.1.340

- Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
- Added Google sign-in in `/login` for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials
- Added warnings when a plugin that your organization set up can't be installed, and when `claude -p` can't save its transcript
- Gateway: Added `managed.require_loaded_settings`, which refuses requests from people whose Claude Code hasn't loaded your organization's settings
- Gateway: Added sign-ins, and each request's IP address and user agent, to the audit events
- Gateway: Added startup warnings for four settings that Claude Desktop stops accepting on December 17, 2026, such as `chatTabEnabled`
- Fixed Claude Code crashing in Intel (x64) Linux containers on Macs with Apple silicon
- Fixed messages sometimes missing from a resumed conversation after Claude Code was killed in the middle of a response
- Fixed Claude Code hanging when git doesn't respond, such as when you quit, resume a session or use a worktree
- Fixed pasted text being lost when you paste twice in quick succession, and some garbled non-English characters
- Fixed a message you type at startup being taken as your answer to the question about Remote Control
- Fixed computer use not being available after you sign in until you restart Claude Code
- Fixed Code Mode sometimes closing questions and permission prompts before you could answer, and holding back your messages while a background agent was busy
- Fixed Code Mode stopping when it took over 20 seconds to read or edit a file; it now waits up to 5 minutes
- Fixed long waits with nothing on screen after an API error when telemetry is turned off
- Fixed auto mode refusing many actions that one of your hooks had changed
- Fixed MCP tools staying unavailable after a slow reply from a remote server, calls hanging after a bad reply, and results with many images being cut short
- Fixed HTTP hooks at `localhost` being refused on some computers, and SessionStart hooks' output not reaching Claude after you edit an earlier message in the desktop app
- Fixed artifacts that couldn't be published after `/clear`, a rewind or a fork, couldn't be opened after switching accounts, or were wrongly reported as missing
- Fixed `pkill` and `kill` commands that Claude runs sometimes crashing the desktop app or ending their own session
- Fixed Claude being told, in side chats and forks in the desktop app, that running background commands had stopped
- Fixed `/goal clear` doing nothing in the desktop app while Claude is working
- Fixed a `grep` or `diff` that was killed being reported as "No matches found" or "Files differ"
- Fixed pressing Esc in a cloud session sometimes stopping background agents too
- Fixed messages to a running subagent being refused in organizations that turn on the security-guidance plugin
- Fixed some plugins being turned off by an update (regression in 2.1.339)
- Fixed `claude respawn --all` repeating shell commands that had already run, and leaving finished background sessions on the old version after an update
- Fixed Ctrl+C and Ctrl+D doing nothing at some prompts, such as the ones about Chrome and Remote Control
- Fixed a mistyped `maxEffortLevel` or `forceLoginMethod` in managed settings being ignored without a warning
- Fixed `/logout` not being available on Bedrock, Vertex and Foundry in organizations managed in Anthropic's Enterprise Admin Console
- Fixed Claude Code crashing when `~/.claude.json` contains an invalid value
- Fixed Claude Code not starting when `NODE_OPTIONS` has `--inspect` in it
- Fixed workflows sometimes stopping with a "bad file descriptor" error
- Fixed a freeze when a long file or notebook cell is shown in a very narrow window
- Fixed descriptions of running commands not showing in Hindi, Thai and some other languages
- Remote Control: Fixed messages being lost when Claude Code closed or restarted before Claude had read them
- Windows: Fixed tools of local Python MCP servers hanging when they start another program, such as Git
- Windows: Fixed commands that hang or keep running after you stop them, on an unreachable network drive or over SSH
- Improved the speed of diffs for small edits in very large files
- Improved cloud scheduled tasks: if nobody answers when Claude asks to open a web page, it now searches for the page instead
- Windows: Improved memory use, by about a quarter for each session, and how quickly hooks start on Bedrock, Vertex and Foundry
- Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`
- Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them
- Changed computer use on macOS 15 or later to work in the background, so you can keep using your Mac; to go back, change "How Claude uses the apps you allow" in `/config`
- Changed Claude Code to usually stop when a Team or Enterprise login expires, instead of continuing on a saved Console sign-in
- Changed Remote Control to stop when the computer signs in to a different account, and in the desktop app to start without earlier messages that belong to another account
- Changed plugins from third-party marketplaces: most edits to a plugin's marketplace listing now reach you only with a new version or a reinstall
- Changed plugin downloads to fail when git can't apply an address rewrite (`insteadOf`) from your git template
- Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file
- Changed Esc to also cancel a workflow that you asked to resume while Claude was working
- Changed the "You should know" plugin to ask why you dismissed a note only about one time in five
- Windows: Changed how Bash commands treat backslashes, to match Git Bash; check skills and instructions for commands with two backslashes in a row
- Self-hosted runner: Changed (breaking) sessions to use the cloud provider and sign-in command in `managed-settings.json`, on your cloud bill; before you update, delete any there that you don't want
- Self-hosted runner: Changed the orchestrator to delete the files it wrote to `--debug-dir` when it exits
- [VSCode] Fixed typed text being lost and clicks being ignored in the chat panel, and keyboard shortcuts acting on the open file after you answer a prompt
- [VSCode] Fixed the session list showing deleted sessions, and sometimes failing to load Web sessions
- [VSCode] Fixed suggested tasks starting in your default mode instead of the one their session uses
- [VSCode] Improved memory use, mostly in long sessions, and fixed a short freeze when a very long session opens
- [VSCode] Improved how quickly Claude Code first starts after you install the extension, on macOS 14 or later
- [VSCode] Improved the start screen in the new look: recent sessions now show which one needs your input
- [Claude Code on the web] Added live output for more commands in some cloud sessions, so you can follow them while they run
- [Claude Code on the web] Fixed Claude sometimes starting again just after you press Stop in a cloud session
- [Claude Code on the web] Fixed scheduled tasks for draft pull requests often not running, and one-time tasks missing from the Scheduled tasks page while they run
- [Claude Code on the web] Fixed the full output of long commands, and files in sessions without a repository, often not opening
- [Claude Code on the web] Fixed `/output-style` being refused in cloud and Remote Control sessions
- [Claude Code on the web] Improved files you have open: they now usually update while Claude edits them, not only when it finishes
- [Claude Code on the web] Improved cloud sessions to accept more images in one message
- [Claude Code on the web] Improved scheduled tasks that can't run because GitHub isn't connected: their page now usually says so
- [Claude Code on the web] Changed archiving an idle cloud session to usually skip the confirmation when background tasks are running; archiving can stop them
- [Remote Control] Fixed sessions seeming stuck while they wait for an answer that you can only give on your computer; they now say so (requires Claude Code v2.1.326 or later)
- [Remote Control] Fixed Open in Terminal and `/teleport` sometimes giving you a command that opens an empty session
- [Remote Control] Fixed claude.ai/code showing a cost of $0.00 for terminal sessions, and hiding unchanged lines with no way to show them
- [Claude Tag] Added a record in the Compliance API, on Enterprise plans and with Slack IDs, when Claude is first added to or used in a Slack channel
- [Claude Tag] Fixed an environment's setup script running again for most new Slack threads, so Claude can often start sooner
- [Claude Tag] Fixed Claude sometimes being unable to use a channel's GitHub repositories when the environment has limited network access

## 2.1.339

- Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
- Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
- Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
- Added Remote Control, `/background` and `/fork` to Code Mode
- Added View live output to running commands in Remote Control sessions
- Added a warning that auto mode's built-in safety check is ending, in sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it
- Added a warning about what will change for hooks that edit tool input after auto mode's built-in safety check ends, for sessions that connect to Anthropic directly or through a gateway
- Mods: Added messages, tools and a `from` option to `$.model.complete` and `$.model.stream`; `from` continues a conversation from its cached prefix
- Self-hosted runner: Added a startup warning when the host config can't be copied; fix the cause before you next update
- Fixed worktrees being removed although work had just been saved in them, a workflow was running in them, or the session was launched in them
- Fixed Edit rewriting every line ending in files that mix CRLF and LF
- Fixed a partly shown reply disappearing when the connection drops and Claude can't finish it
- Fixed the first message after a pause, or after resuming a session, occasionally being sent twice and counted twice toward usage
- Fixed `/btw` after a break making your next message pay for the whole conversation again; it now follows `promptCacheTtl`, not `subagentPromptCacheTtl`
- Fixed recurring scheduled tasks skipping a run after a resume or restart, and firing extra times on `*/11` and `*/55` minute schedules
- Fixed conversations not being saved on encrypted Linux home folders when the project path is long
- Fixed text that you paste, dictate or type in Japanese, Chinese or Korean at a permission prompt being lost: it now goes to your message
- Fixed Ctrl+C and Ctrl+D doing nothing at permission prompts, in MCP server forms and in `claude setup-token`: pressed twice, they now cancel or exit
- Fixed more menus, lists and forms ignoring keys and clicks just after they open, and background sessions on Windows doing the same
- Fixed a multi-line paste being sent line by line when a slow connection interrupts it
- Fixed Page Up skipping messages in a fullscreen session reopened after a compaction
- Fixed the mouse wheel scrolling lists and panels that the pointer isn't over in fullscreen
- Fixed a middle click pasting twice in fullscreen in the VS Code and JetBrains terminals on Linux
- Fixed Ctrl+B not moving a command 