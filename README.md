> **Obsidian-PhD-notes**
## Setup on a new machine

```bash
git clone git@github.com:YOURNAME/obsidian-vault.git
```

Then in Obsidian: **Open folder as vault** → select the cloned folder.

Optional shell helpers: copy `obsidian-sync.sh` to `~/.obsidian-sync.sh`, set `VAULT_DIR`, and add `source ~/.obsidian-sync.sh` to `~/.zshrc` (macOS) or `~/.bashrc` (Linux).

## Syncing

|Command|What it does|
|---|---|
|`obsync`|Commit, pull, and push|
|`obpull`|Pull latest changes|
|`obpush`|Commit and push|
|`obstatus`|Show local changes and ahead/behind|
|`oblog`|Show recent syncs|

Or use the **Git** plugin inside Obsidian (auto-syncs on a timer).

## Notes

- Pull before editing on the other laptop to avoid conflicts.
- `.obsidian/workspace.json` is ignored (per-device window layout).
- Keep large files (videos, big PDFs) out of the repo.