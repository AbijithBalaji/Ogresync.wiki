# Technical Documentation

## How Ogresync Works

Ogresync is a simple sync tool that connects your local folder to a Git repository.

### Basic Process
1. Watch your folder for changes
2. When changes happen, commit them to Git
3. Push to your repository
4. Pull any new changes from others

### Key Components

**Main App (`Ogresync.py`)**
- The core sync engine
- Handles Git operations
- Manages file watching

**Setup Wizard (`setup_wizard.py`)**
- First-time configuration
- Repository connection
- Settings management

**Conflict Resolution (`Stage1_conflict_resolution.py`, `stage2_conflict_resolution.py`)**
- Detects merge conflicts
- Provides resolution options
- Handles backup/restore

**Backup System (`backup_manager.py`)**
- Creates automatic backups
- Manages backup rotation
- Enables safe rollbacks

### File Structure
```
your-vault/
├── your-files...
├── .git/              # Git repository data
└── _ogresync_backups/ # Automatic backups
```

### Configuration
Settings are stored in your system's config directory:
- Windows: `%APPDATA%\Ogresync\`
- Linux: `~/.config/ogresync/`

That's the basics! The code is designed to be straightforward and maintainable.
