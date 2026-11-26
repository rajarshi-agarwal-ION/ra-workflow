# ra-workflow

CLI helper for initializing and syncing terminal AI coding workflows (`kwt`, `codegraph`, `ai-memory`, `.agents/`, and `skillshare`) across repositories in WSL 2.

## Commands
- `ra-workflow init` (`rwi`): Initialize `.agents/`, `kwt`, `codegraph`, and `ai-memory` in the current Git repo
- `ra-workflow sync` (`rws`): Sync `skillshare` targets, `ai-memory`, and `codegraph`
- `ra-workflow push-skills [msg]` (`rwp`): Sync and push `skillshare` config to remote
- `ra-workflow status`: Check installed binaries and repository state
