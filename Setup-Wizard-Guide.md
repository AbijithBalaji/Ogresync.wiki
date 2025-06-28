# Setup Wizard Guide

Complete walkthrough of Ogresync's 11-step setup wizard with detailed explanations for each phase.

## Overview

The setup wizard runs automatically on first launch and guides you through connecting your Obsidian vault to GitHub. No Git knowledge required!

## 🏁 Getting Started

### When Setup Runs
- **First time** you launch Ogresync
- **After deleting** configuration file
- **When configuration** is corrupted

### What You'll Need
- **Obsidian** already installed
- **Git** installed on your system
- **GitHub account** (free account works)
- **Vault folder** (existing or new)

## 📋 The 11 Steps

### Phase 1: Environment Verification

#### Step 1: Obsidian Checkup
**What it does:** Verifies Obsidian installation

**What you see:**
- Automatic detection of Obsidian installation
- Path verification and testing
- Manual path selection if needed

**If it fails:**
- Click "Browse" to manually select Obsidian
- **Windows:** Usually in `C:\Users\[username]\AppData\Local\Obsidian\`
- **Linux:** Check `/opt/`, `/usr/bin/`, or snap/flatpak locations

#### Step 2: Git Check
**What it does:** Ensures Git is properly installed

**What you see:**
- Git version detection
- Installation verification
- Configuration check

**If it fails:**
- Download Git from [git-scm.com](https://git-scm.com)
- Install with default settings
- Restart Ogresync after installation

### Phase 2: Repository Initialization

#### Step 3: Choose Vault
**What it does:** Selects your Obsidian vault folder

**Your options:**
- **Use existing vault** - Select folder with your notes
- **Create new vault** - Start fresh
- **Browse for folder** - Manual selection

**Best practices:**
- Choose folder with your important notes
- Ensure you have write permissions
- Avoid system folders or special locations

#### Step 4: Initialize Git
**What it does:** Sets up Git repository in your vault

**What happens:**
- `git init` in your vault folder
- Initial commit creation
- Basic Git configuration
- README file creation if needed

**Automatic features:**
- Handles empty vaults gracefully
- Creates placeholder content if needed
- Sets up proper Git ignore patterns

### Phase 3: GitHub Integration

#### Step 5: SSH Key Setup
**What it does:** Creates secure connection to GitHub

**The process:**
1. **Checks for existing SSH keys**
2. **Generates new ones if needed**
3. **Displays public key for copying**
4. **Provides GitHub instructions**

**Your action required:**
1. **Copy the SSH public key** (click "Copy to Clipboard")
2. **Go to GitHub.com** → Settings → SSH Keys
3. **Add new SSH key** and paste the copied key
4. **Give it a name** like "Ogresync-[Your-Computer]"

**Troubleshooting:**
- If copy fails, manually select and copy the key text
- GitHub SSH key page: https://github.com/settings/keys
- Use a descriptive title for the key

#### Step 6: Known Hosts
**What it does:** Adds GitHub to trusted hosts

**What happens:**
- Adds GitHub's server fingerprint
- Prevents SSH security warnings
- Ensures smooth authentication

**Usually automatic:** This step typically completes without user action.

#### Step 7: Test SSH
**What it does:** Verifies GitHub connection works

**What you see:**
- Connection test to GitHub
- Authentication verification
- Success confirmation

**If it fails:**
- **Double-check** SSH key was added to GitHub
- **Wait a moment** - GitHub sometimes takes time to activate keys
- **Try again** - Click "Retry Test"

### Phase 4: Repository Synchronization

#### Step 8: GitHub Repository
**What it does:** Links your vault to GitHub repository

**You need to provide:**
- **Repository URL** in format: `git@github.com:username/repo-name.git`
- Example: `git@github.com:john/my-notes.git`

**Creating a repository:**
1. **Go to GitHub.com**
2. **Click "New Repository"**
3. **Choose a name** (like `obsidian-notes`)
4. **Make it private** (recommended for personal notes)
5. **Don't initialize** with README (Ogresync handles this)
6. **Copy the SSH URL** from the created repository

#### Step 9: Repository Sync ⭐ **Most Important Step**
**What it does:** Intelligently merges local and remote content

**Four scenarios handled:**

##### Scenario A: Both Empty
- Creates initial README
- Sets up basic structure
- Ready for first sync

##### Scenario B: Local Empty, Remote Has Files
- Simple download from GitHub
- Your vault gets populated
- No conflicts possible

##### Scenario C: Local Has Files, Remote Empty
- Uploads your existing notes
- Creates initial GitHub content
- Your notes become the foundation

##### Scenario D: Both Have Files ⚔️
**This triggers the enhanced conflict resolution system!**

**What happens:**
1. **Conflict analysis** - Ogresync compares both repositories
2. **If no conflicts** - Automatic merge
3. **If conflicts exist** - Two-stage resolution launches

**The two-stage system:**
- **Stage 1:** Choose overall strategy
  - Smart Merge (recommended)
  - Keep Local (your files win)
  - Keep Remote (GitHub files win)
- **Stage 2:** File-by-file resolution (if needed)

#### Step 10: Final Sync
**What it does:** Completes the synchronization

**What happens:**
- Applies your chosen conflict resolution
- Ensures everything is properly synced
- Verifies all files are committed
- Tests push/pull operations

#### Step 11: Complete Setup
**What it does:** Finalizes configuration

**What happens:**
- Saves all settings to configuration file
- Sets up Ogresync for daily use
- Switches from setup mode to sync mode
- Shows success confirmation

## 🎯 After Setup Completion

### What Changes
- **Setup mode ends** - Wizard won't run again
- **Sync mode begins** - Normal daily workflow starts
- **Configuration saved** - Settings stored permanently

### First Sync
After setup, when you launch Ogresync:
1. **It runs the normal sync workflow**
2. **Opens Obsidian automatically**
3. **Your vault is ready for editing**

## 🔧 Advanced Setup Options

### Re-running Setup
To run setup again:
1. **Find configuration file:**
   - Windows: `%APPDATA%\Ogresync\config.txt`
   - Linux: `~/.config/ogresync/config.txt`
2. **Delete the file**
3. **Restart Ogresync**
4. **Setup wizard runs automatically**

### Multiple Vaults
For multiple Obsidian vaults:
1. **Use separate folders** for each vault
2. **Run setup separately** for each
3. **Use different GitHub repositories**

### Team Setup
For team collaboration:
1. **One person runs initial setup**
2. **Others clone the repository** first
3. **Then run Ogresync setup** with existing folder

## 🚨 Common Setup Issues

### Obsidian Not Found
**Symptoms:** Step 1 fails to find Obsidian
**Solution:** Manually browse to Obsidian executable

### Git Not Installed
**Symptoms:** Step 2 fails with "command not found"
**Solution:** Install Git from git-scm.com, restart computer

### SSH Key Problems
**Symptoms:** Step 7 SSH test fails
**Solutions:**
- Verify key was added to GitHub
- Check GitHub email matches Git email
- Wait a few minutes and retry

### Repository URL Wrong
**Symptoms:** Step 8 fails to connect
**Solution:** 
- Use SSH format: `git@github.com:user/repo.git`
- Not HTTPS format: `https://github.com/user/repo.git`

### Conflict Resolution Overwhelming
**Symptoms:** Too many conflicts in Step 9
**Strategy:**
- Choose "Keep Local" to preserve your files
- Manually review conflicts later
- Or choose "Keep Remote" if you want fresh start

## 💡 Setup Best Practices

### Before Starting
1. **Backup your vault** manually (just in case)
2. **Ensure Obsidian works** on its own
3. **Have GitHub repository** ready or know how to create one

### During Setup
1. **Read each step carefully** before clicking Next
2. **Don't rush** - setup is crucial for daily workflow
3. **Choose meaningful names** for SSH keys and repositories
4. **Make repositories private** for personal notes

### After Setup
1. **Test the workflow** by launching Ogresync
2. **Make a small edit** to verify sync works
3. **Check GitHub** to confirm files are uploaded
4. **Set up on second device** if needed

---

**Next Steps:** Once setup is complete, check out the [User Guide](User-Guide) for daily workflow, or the [Conflict Resolution Guide](Conflict-Resolution-Guide) if you encountered conflicts during setup.