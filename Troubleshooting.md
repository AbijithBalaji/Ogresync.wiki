# Troubleshooting

## Common Issues and Solutions

### "Git not found" Error
**Problem**: Ogresync can't find Git on your system.
**Solution**: Install Git from [git-scm.com](https://git-scm.com) and restart Ogresync.

### Sync Keeps Failing
**Problem**: Changes aren't being pushed to your repository.
**Solutions**:
1. Check your internet connection
2. Verify your GitHub token is still valid
3. Make sure the repository exists and you have write access

### Files Aren't Syncing
**Problem**: You make changes but they don't appear in your repository.
**Solutions**:
1. Check if the files are in your `.gitignore`
2. Look for the Ogresync icon in your system tray
3. Restart Ogresync if it's not running

### Conflict Resolution Won't Open
**Problem**: The conflict resolution window doesn't appear.
**Solutions**:
1. Check if it's behind other windows
2. Try restarting Ogresync
3. Look for error messages in the console

### Backup Restore Not Working
**Problem**: Can't restore from backup.
**Solutions**:
1. Check the `_ogresync_backups` folder exists
2. Make sure you have the right permissions
3. Try manually copying files from the backup folder

## Getting Help

1. Check the [FAQ](FAQ) for quick answers
2. Look at the logs in your config directory
3. Create an issue on GitHub with details about your problem

## Log Files

Find logs here:
- Windows: `%APPDATA%\Ogresync\logs\`
- Linux: `~/.config/ogresync/logs/`

Include these logs when reporting issues.
