---
name: backup-restore
description: "Backup and restore critical Moltbot/Clawdbot files including memory, configs, and workspace. Supports compression and retention policies."
metadata: {"openclaw":{"emoji":"💾","requires":{"bins":["tar","gzip"]}}}
---

# Backup & Restore Skill

Manage backups of your Moltbot/Clawdbot workspace and configuration.

## Quick Backup

Create a backup of critical files:

```bash
# Create dated backup directory
BACKUP_DIR=~/backups/$(date +%Y-%m-%d)
mkdir -p "$BACKUP_DIR"

# Backup workspace files
tar -czf "$BACKUP_DIR/workspace.tar.gz" -C ~ \
  MEMORY.md \
  AGENTS.md \
  SOUL.md \
  USER.md \
  memory/ \
  2>/dev/null

# Backup Moltbot config (excluding browser cache)
tar -czf "$BACKUP_DIR/moltbot-config.tar.gz" \
  --exclude='browser' \
  --exclude='media/inbound' \
  -C ~ .moltbot/ \
  2>/dev/null

echo "Backup created: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
```

## What to Backup

### Critical Files (backup frequently)
- `MEMORY.md` - Long-term memory
- `memory/` - Daily memory files
- `~/.moltbot/moltbot.json` - Main configuration
- `~/.moltbot/credentials/` - Channel credentials
- `~/.moltbot/cron/jobs.json` - Scheduled jobs

### Important Files (backup weekly)
- `AGENTS.md`, `SOUL.md`, `USER.md` - Workspace config
- `~/.moltbot/agents/*/sessions/` - Session history
- Custom scripts and projects

### Skip (large, regenerable)
- `~/.moltbot/browser/` - Browser cache
- `~/.moltbot/media/inbound/` - Downloaded media
- `node_modules/` - Dependencies

## Restore from Backup

```bash
# List available backups
ls -la ~/backups/

# Restore workspace files
cd ~
tar -xzf ~/backups/2026-01-30/workspace.tar.gz

# Restore Moltbot config
tar -xzf ~/backups/2026-01-30/moltbot-config.tar.gz -C ~

# Restart gateway to apply
moltbot gateway restart
```

## Restore Specific Files

```bash
# List contents of backup
tar -tzf ~/backups/2026-01-30/workspace.tar.gz

# Extract single file
tar -xzf ~/backups/2026-01-30/workspace.tar.gz MEMORY.md
```

## Automated Backups

Set up daily automated backups with rotation:

```bash
moltbot cron add \
  --name "daily-backup" \
  --schedule "cron 0 3 * * *" \
  --session-target isolated \
  --message "Run backup task: Create compressed backup of MEMORY.md, memory/, and ~/.moltbot/ (excluding browser cache). Store in ~/backups/YYYY-MM-DD/. Delete backups older than 30 days. Report backup size and status."
```

## Backup to Git

For version-controlled backups:

```bash
cd ~/workspace
git add MEMORY.md memory/ AGENTS.md SOUL.md USER.md
git commit -m "Backup $(date +%Y-%m-%d)"
git push
```

## Cleanup Old Backups

Remove backups older than 30 days:

```bash
find ~/backups -maxdepth 1 -type d -name "20*" -mtime +30 -exec rm -rf {} \;
```

## Verify Backup Integrity

```bash
# Test archive integrity
gzip -t ~/backups/2026-01-30/workspace.tar.gz && echo "✅ Archive OK"

# List contents without extracting
tar -tzf ~/backups/2026-01-30/workspace.tar.gz | head -20
```

## Remote Backup (rsync)

Backup to remote server:

```bash
rsync -avz --progress ~/backups/ user@backup-server:~/moltbot-backups/
```

## Emergency Recovery

If config is corrupted, restore from backup:

```bash
# Restore config (gateway keeps running)
cp ~/backups/latest/.moltbot/moltbot.json ~/.moltbot/

# Restart gateway to apply changes
moltbot gateway restart
```

**Note:** If the agent is running this, avoid `gateway stop` as it disconnects the agent. Use `gateway restart` instead (brief interruption with auto-reconnect).

For severe corruption requiring full stop, the **user should run manually**:
```bash
# User runs this directly (not via agent):
moltbot gateway stop
# ... fix files ...
moltbot gateway start
```
