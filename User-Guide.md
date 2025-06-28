# User Guide

Complete guide for using Ogresync to synchronize your Obsidian notes across devices.

## Overview

Ogresync is **not just another sync tool** - it fundamentally changes how you interact with Obsidian by becoming the central orchestrator for all your note-taking activities.

## The New Workflow

### Traditional Obsidian Usage (Problems)
You → Open Obsidian → Edit Notes → Manual Git → Conflicts → Frustration
### Ogresync Workflow (Solution)
You → Launch Ogresync → Auto Pre-sync → Obsidian Opens → Edit Notes → Auto Post-sync → Perfect Sync

## Getting Started

### Prerequisites
1. **Obsidian** installed and working
2. **Git** installed (any version)
3. **GitHub account** with a repository (private recommended)

### First Launch
1. **Download Ogresync** for your platform
2. **Run the executable** - Setup wizard starts automatically
3. **Follow 11 guided steps** - No Git knowledge required
4. **Complete setup** - Ogresync switches to sync mode

## Daily Usage

### The Core Principle
**Always launch Ogresync instead of Obsidian directly.**

### Step-by-Step Workflow

#### 1. Launch Ogresync
- Double-click Ogresync executable
- **Do not** open Obsidian directly

#### 2. Pre-Sync Phase (Automatic)
- Ogresync checks for remote changes
- Downloads any updates from GitHub
- Resolves conflicts if needed
- Ensures clean starting state

#### 3. Obsidian Launch (Automatic)
- Ogresync opens Obsidian automatically
- Your vault is perfectly synchronized
- Edit your notes normally

#### 4. Post-Sync Phase (Automatic)
- When you close Obsidian, Ogresync activates
- Commits your changes locally
- Pushes to GitHub
- Handles any new conflicts

#### 5. Perfect Sync
- Your changes are safely on GitHub
- Ready for access from other devices

## Offline Support

### How It Works
- **No constant internet required**
- Ogresync detects network state automatically
- Works seamlessly offline and online

### Offline Session
No Internet → Launch Ogresync → Edit in Obsidian → Changes Saved Locally
### Online Session
Internet Available → Launch Ogresync → Sync with GitHub → Edit in Obsidian → Push Changes
### Offline-to-Online Transition
Internet Restored → Launch Ogresync → Conflict Resolution → Perfect Sync

## Conflict Resolution

### When Conflicts Occur
- Multiple devices editing the same files
- Offline changes conflicting with remote changes
- Concurrent editing scenarios

### Two-Stage System

#### Stage 1: Strategy Selection
Choose your overall approach:
- **Smart Merge** - Intelligently combine changes
- **Keep Local** - Prioritize your local changes
- **Keep Remote** - Accept remote changes

#### Stage 2: File-by-File (if needed)
For complex conflicts:
- Review each conflicting file
- Choose resolution per file
- See exactly what changed

### Safety Features
- **Automatic backups** before any changes
- **Complete git history** always preserved
- **Rollback capability** to any previous state

## 🔧 Common Scenarios

### Scenario 1: Single User, Multiple Devices
**Use case:** Access notes from work laptop and home desktop

**Workflow:**
1. Edit on Device A using Ogresync
2. Switch to Device B
3. Launch Ogresync - gets latest changes automatically
4. Edit and changes sync back

### Scenario 2: Team Collaboration
**Use case:** Multiple people editing shared knowledge base

**Workflow:**
1. Team member A edits using Ogresync
2. Team member B launches Ogresync later
3. Conflict resolution appears if needed
4. Smart Merge combines everyone's work

### Scenario 3: Intermittent Internet
**Use case:** Laptop user with unreliable connection

**Workflow:**
1. Work offline using Ogresync
2. Changes saved locally automatically
3. When internet returns, launch Ogresync
4. Automatic sync with conflict resolution if needed

## File Organization

### Vault Structure
Your Obsidian vault can contain:
- Notes (`.md` files)
- Attachments (images, PDFs, etc.)
- Obsidian configuration (`.obsidian/` folder)
- Any other files you want to sync

### What Gets Synced
- **Everything in your vault folder**
- Including Obsidian settings and plugins
- Attachments and media files
- Custom CSS and templates

### What Doesn't Get Synced
- Temporary files (automatically excluded)
- System files (`.DS_Store`, `Thumbs.db`)
- Large files (configurable)

### Safety and Backup

### Automatic Backups
Ogresync creates backups:
- Before any conflict resolution
- Before major sync operations
- Before potentially destructive changes

### Backup Locations
- **Windows:** `%APPDATA%\Ogresync\backups\`
- **Linux:** `~/.config/ogresync/backups/`

### Git History
- Every change creates a git commit
- Complete version history preserved
- Can recover any previous version

## Configuration

### Configuration File Location
- **Windows:** `%APPDATA%\Ogresync\config.txt`
- **Linux:** `~/.config/ogresync/config.txt`

### Resetting Configuration
To run setup again:
1. Delete the configuration file
2. Restart Ogresync
3. Setup wizard runs automatically

### Repository Settings
- Repository URL is set during setup
- SSH keys are generated automatically
- Can be changed by re-running setup

## Monitoring and Status

### Progress Window
Ogresync shows:
- Current sync phase
- What's happening in real-time
- Any conflicts or issues
- Success/completion status

### Log Information
Details include:
- Files being synced
- Conflict resolution steps
- Network status changes
- Backup creation

## Best Practices

### Daily Workflow
1. **Always use Ogresync** to launch Obsidian
2. **Let it finish** pre-sync before editing
3. **Close Obsidian** to trigger post-sync
4. **Check for conflicts** if using multiple devices

### Team Collaboration
1. **Communicate major changes** before making them
2. **Use descriptive commit messages** (handled automatically)
3. **Resolve conflicts promptly** when they appear
4. **Keep repository private** for sensitive content

### Troubleshooting
1. **Check internet connection** for sync issues
2. **Re-run setup** if configuration is corrupted
3. **Check backups** if something goes wrong
4. **Contact support** for complex issues

## Emergency Procedures

### If Sync Fails
1. **Don't panic** - your data is safe
2. **Check the error message** in Ogresync
3. **Try running setup again**
4. **Restore from backup** if needed

### If Obsidian Won't Open
1. **Check Obsidian installation** path
2. **Verify vault location** is correct
3. **Re-run setup wizard** to fix paths
4. **Open Obsidian manually** as temporary solution

### If Conflicts Are Complex
1. **Choose "Keep Local"** to preserve your work
2. **Manually review changes** in GitHub
3. **Make needed adjustments**
4. **Sync again** with Ogresync

---

**Next Steps:** Check out the [Setup Wizard Guide](Setup-Wizard-Guide) for detailed setup instructions, or the [Conflict Resolution Guide](Conflict-Resolution-Guide) for advanced conflict handling.

