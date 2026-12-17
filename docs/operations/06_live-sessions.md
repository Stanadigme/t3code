# Following external Claude Code and Codex sessions

This fork extends the server. Keep the official desktop client and build from its matching release tag. The server publishes ordinary thread events over the existing T3 connection.

## Enable on a development server

1. Register the project roots in the remote T3 environment. Import any older threads you want to follow. Run the server as the user who owns the agent histories.
2. Build the matching server executable from `apps/server` with `APP_VERSION=0.1.16 node scripts/cli.ts build-exe` for this branch. Retain the matching release's client and runtime dependencies alongside it. Keep a copy of the original executable.
3. Set `T3CODE_LIVE_SESSIONS_SINCE` in the server service environment to an ISO UTC timestamp. Choose a fixed start time and keep it across restarts. This is the earliest file modification time for automatic discovery of new sessions in registered projects. Previously imported sessions can catch up from their recorded offsets regardless of this date.
4. Restart the service between runs. Check for the startup log entry `Following external Claude Code and Codex sessions`. Open a thread in T3 and continue it in the native agent. The next complete text messages should appear within a few seconds. Reconnect and verify that each appears once.

## Scope and maintenance

The server reads native transcripts and stores the visible conversation in T3. Everyone with access to the project in that environment may see new conversations. No native transcript is modified by the follower. Keep one active writer per session. Tool progress, token streaming, approvals and simultaneous control are outside this feature.

The normal import limits apply to initial discovery. The follower skips archived threads and avoids replacing history when an unexpected file takes the place of a tracked transcript. If a thread stops advancing, check the project path, the provider home, the session identifier and whether the file was replaced.

To stop following, unset the variable and restart the service. Existing messages remain available. A runtime upgrade may install an official server executable. Rebase onto the matching tag, rebuild, and repeat the live check after upgrading.
