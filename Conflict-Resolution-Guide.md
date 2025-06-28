# Conflict Resolution Guide

## What Are Conflicts?

Conflicts happen when the same file is edited in two different places before they can sync.

**Common situations:**
- You edit a file on your laptop
- Someone else edits the same file on their computer
- Both try to sync - conflict detected!

## How Ogresync Handles Conflicts

Ogresync uses a simple 2-step process to fix conflicts safely:

### Step 1: Choose Your Strategy
When conflicts happen, you get three options:

**Smart Merge** - Try to combine both versions automatically
- Works well when changes don't overlap
- Ogresync figures out what to keep from each version

**Keep Local** - Use your version
- Keeps the changes you made
- Discards the other person's changes

**Keep Remote** - Use their version  
- Keeps the other person's changes
- Discards your changes

### Step 2: Review Individual Files
If Smart Merge can't handle everything automatically:
- You'll see a list of files that need attention
- Click on each file to see both versions
- Choose which parts to keep from each version

## Conflict Resolution Window

### Conflict Visualization

**Three-Pane View**
```
┌─────────────────┬─────────────────┬─────────────────┐
│   Local Version │   Base Version  │  Remote Version │
├─────────────────┼─────────────────┼─────────────────┤
│ Your changes    │ Original file   │ Remote changes  │
│ highlighted     │ for reference   │ highlighted     │
└─────────────────┴─────────────────┴─────────────────┘
```

**Diff Highlighting**
- Green: Added content
- Red: Removed content
- Yellow: Modified content
- Blue: Moved content

**Metadata Display**
- File modification timestamps
- Author information (if available)
- Change size and complexity metrics

### Resolution Options

**Option 1: Accept Local Changes**
- Keeps your version
- Discards remote changes
- Creates backup of remote version

**Option 2: Accept Remote Changes**
- Keeps remote version
- Discards your changes
- Creates backup of local version

**Option 3: Manual Merge**
- Opens advanced merge editor
- Allows line-by-line selection
- Enables custom content creation

**Option 4: Create New File**
- Preserves both versions
- Creates timestamped copies
- Allows post-resolution cleanup

### Advanced Merge Editor

**Line-by-Line Selection**
- Click to select lines from either version
- Drag to select ranges
- Keyboard shortcuts for efficiency

**Custom Content Addition**
- Type directly in the result pane
- Combine and modify content
- Add contextual notes about resolution

**Preview and Validation**
- Real-time preview of merge result
- Syntax highlighting for code blocks
- Markdown rendering for formatted notes

## Conflict Resolution Strategies

### By Content Type

**Daily Notes**
- **Strategy:** Merge approach preferred
- **Reasoning:** Usually additive content
- **Automation:** High (timestamp-based)

**Reference Notes**
- **Strategy:** Careful manual review
- **Reasoning:** Structural changes impact
- **Automation:** Medium (content-based)

**Templates**
- **Strategy:** Manual resolution always
- **Reasoning:** Affects multiple files
- **Automation:** Low (user decision)

**Attachments**
- **Strategy:** Last-modified wins
- **Reasoning:** Binary files can't merge
- **Automation:** High (timestamp-based)

### By Conflict Complexity

**Simple Conflicts**
- Non-overlapping changes
- Clear timestamp differences
- Single file modifications

**Medium Conflicts**
- Overlapping but non-contradictory changes
- Multiple files with relationships
- Structural modifications

**Complex Conflicts**
- Contradictory changes
- Cross-file dependencies
- Data integrity concerns

### Best Practices

**Preparation Strategies**
- Sync frequently to minimize conflicts
- Use descriptive commit messages
- Coordinate with team members on shared vaults

**Resolution Principles**
- When in doubt, preserve both versions
- Document resolution reasoning
- Test resolved files immediately

**Post-Resolution Actions**
- Verify note functionality
- Update linked references if needed
- Communicate changes to team members

## Conflict Prevention

### Workflow Optimization

**Sync Timing**
- Sync before major editing sessions
- Set automatic sync intervals
- Use manual sync for critical changes

**Collaboration Patterns**
- Assign ownership of specific notes
- Use branching for experimental changes
- Establish editing time windows

**Technical Measures**
- Enable file locking for critical documents
- Use atomic commits for related changes
- Monitor sync status regularly

### Early Warning System

**Conflict Prediction**
- Ogresync analyzes edit patterns
- Warns about potential conflicts
- Suggests optimal sync timing

**Risk Assessment**
- Identifies high-conflict files
- Monitors editing velocity
- Provides collaboration insights

## Troubleshooting Conflict Resolution

### Common Issues

**Resolution Failures**
- **Cause:** Corrupted conflict markers
- **Solution:** Use manual file recovery
- **Prevention:** Regular backup verification

**Infinite Conflict Loops**
- **Cause:** Timestamp synchronization issues
- **Solution:** Manual timestamp correction
- **Prevention:** System clock synchronization

**Lost Resolution History**
- **Cause:** Configuration file corruption
- **Solution:** Restore from backup
- **Prevention:** Automated config backups

### Recovery Procedures

**Emergency Recovery**
1. Access conflict backup directory
2. Identify affected files
3. Manually restore preferred versions
4. Restart Ogresync with clean state

**Conflict History Analysis**
1. Review resolution logs
2. Identify patterns and trends
3. Adjust automation settings
4. Improve prevention strategies

## Advanced Configuration

### Customizing Resolution Behavior

**File-Specific Rules**
```ini
# config/conflict_rules.ini
[rules]
*.template = always_ask
daily/*.md = timestamp_priority
reference/*.md = manual_review
attachments/* = last_modified_wins
```

**Automation Thresholds**
- Timestamp tolerance: 5 minutes (default)
- Size difference threshold: 10% (default)
- Conflict complexity scoring: Medium (default)

### Integration with External Tools

**IDE Integration**
- VS Code conflict resolution
- Vim diff mode support
- Custom merge tool configuration

**Team Collaboration**
- Slack/Discord notifications
- Email conflict summaries
- Shared resolution logs

## Conflict Resolution Metrics

### Performance Tracking

**Resolution Statistics**
- Automatic resolution rate
- Average resolution time
- User satisfaction ratings

**Conflict Trends**
- Peak conflict times
- Most problematic files
- Resolution success rates

### Optimization Insights

**Workflow Improvements**
- Suggested sync intervals
- Collaboration pattern analysis
- Automation tuning recommendations

---

**Master conflict resolution** to ensure seamless collaboration and data integrity across all your devices and team members. The two-stage system provides the perfect balance of automation and control.

**Next:** Explore [Technical Documentation](Technical-Documentation) for advanced configuration options.
