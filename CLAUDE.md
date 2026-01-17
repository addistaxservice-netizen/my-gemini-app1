# CLAUDE.md - AI Assistant Guide for Monthly Close Tracker

## Project Overview

This is a **Monthly Close Tracker** - a single-page React application for managing recurring monthly accounting close tasks across multiple locations. The entire application is contained in a single `index.html` file that can be deployed as a static site or Claude Artifact.

### Tech Stack
- **Frontend**: React 18 (via CDN imports)
- **Backend/Database**: Firebase Firestore
- **Authentication**: Firebase Auth (anonymous + custom token) with shared secret key access control
- **Styling**: Tailwind CSS (via CDN)
- **Icons**: Lucide React
- **Build**: No build process - runs directly in browser via Babel standalone

### Key Features
1. Multi-location task tracking (Hub/Subsidiary structure)
2. Monthly period management with automatic roll-forward
3. Task status tracking (Not Started, In Progress, Completed, Overdue)
4. File attachments stored as Base64 in Firestore (max ~1MB)
5. Archive viewing for closed periods
6. Template system for bootstrapping new app instances
7. Shared secret key authentication

## Repository Structure

```
/
├── index.html          # Main application file (React SPA)
├── README.md          # Minimal project description
└── CLAUDE.md          # This file - AI assistant guide
```

### File Details

#### index.html (1551 lines)
The entire application in a single HTML file with embedded React code:

**Lines 1-18**: Firebase and React imports from CDN
**Lines 20-56**: Global variable access for Firebase config injection
**Lines 59-66**: Firestore data structure paths
**Lines 68-105**: Task status helpers and badge components
**Lines 107-246**: TaskRows rendering component (table UI)
**Lines 249-763**: Main App component with all state and logic
**Lines 765-830**: AuthScreen component (login with shared secret)
**Lines 833-999**: ConfigModal component (locations/categories/template management)
**Lines 1001-1270**: TaskModal component (add/edit tasks with file upload)
**Lines 1272-1280**: CounterCard component (summary statistics)
**Lines 1282-1548**: Main render logic and UI layout

## Data Architecture

### Firestore Structure

```
/artifacts/{appId}/public/data/
├── tracker_settings/
│   └── master                          # Master configuration document
│       ├── locations: Array<{name, isParent}>
│       ├── categories: Array<string>
│       ├── sharedSecretKey: string     # Default: "close-admin-2025"
│       └── template: {                 # Optional template for new instances
│           locations, categories, tasks
│       }
└── monthly_periods/
    └── YYYY-MM                         # One document per period (e.g., "2025-08")
        ├── period: string
        ├── isClosed: boolean
        └── tasks: Array<Task>
```

### Task Object Schema

```typescript
{
  id: string,                    // UUID v4
  location: string,              // Hub or Subsidiary name
  category: string,              // A/R, Payroll, etc.
  taskName: string,              // Task description
  owner: string,                 // Responsible person
  reviewer: string,              // Optional reviewer
  status: "Not Started" | "In Progress" | "Completed",
  deadline: Timestamp,           // Firebase Timestamp
  notes: string,                 // Optional notes
  fileData: string | null,       // Base64 encoded file (data URL)
  fileName: string | null,
  fileMimeType: string | null,
  fileSize: number | null,
  fileUploaderId: string | null  // Firebase user ID
}
```

## Development Workflows

### Making Code Changes

1. **Read the file first**: Always read `index.html` before making changes
2. **Locate the section**: Use the line number guide above to find relevant code
3. **Preserve structure**: Maintain the single-file architecture
4. **Test Firebase integration**: Changes to Firestore operations need careful validation

### Common Modification Scenarios

#### Adding a New Task Field
1. Update the Task object schema in `calculateInitialTask` (line ~1004)
2. Add form field in `TaskModal` component (lines ~1150-1217)
3. Update `TaskRows` rendering to display the field (lines ~167-244)
4. Update table header if needed (lines ~1494-1507)
5. Handle field in roll-forward logic (`handleCloseMonth`, lines ~710-738)

#### Modifying Firestore Structure
1. Update path constants (lines 59-66)
2. Modify data fetch logic in useEffect (lines 429-483)
3. Update CRUD operations (`updateConfig`, `updatePeriodTasks`, etc.)
4. Test with Firebase security rules compatibility

#### Adding New UI Components
1. Define component before the main App component (before line 250)
2. Use Lucide icons for consistency
3. Follow Tailwind CSS patterns used throughout
4. Ensure responsive design (use `md:`, `sm:` breakpoints)

### Git Workflow

**Branch Naming Convention**: `claude/add-claude-documentation-E7hK1`
- Pattern: `claude/{description}-{sessionId}`
- CRITICAL: Branch MUST start with `claude/` and end with session ID

**Commit Guidelines**:
```bash
# Stage changes
git add index.html CLAUDE.md

# Commit with descriptive message
git commit -m "Add comprehensive CLAUDE.md documentation

- Document codebase structure and architecture
- Add development workflow guidelines
- Include troubleshooting section"

# Push to remote (MUST use -u flag)
git push -u origin claude/add-claude-documentation-E7hK1
```

**Network Retry Policy**: If push/fetch fails with network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

## Key Conventions

### Code Style

1. **React Patterns**:
   - Use functional components with hooks
   - Prefer `useCallback` for event handlers that are passed to child components
   - Use `useMemo` for expensive computations (filtering, sorting)
   - Always include dependency arrays in hooks

2. **State Management**:
   - Firebase state: `db`, `auth`, `userId`, `isAuthReady`
   - Auth state: `isAuthenticated` (controls access)
   - Data state: `locations`, `categories`, `allPeriods`, `currentPeriod`
   - UI state: Modal visibility flags, filters

3. **Naming Conventions**:
   - Components: PascalCase (e.g., `TaskModal`, `AuthScreen`)
   - Handlers: `handle{Action}` (e.g., `handleSaveTask`, `handleCloseMonth`)
   - State setters: `set{StateName}` (e.g., `setShowTaskModal`)
   - Constants: UPPER_SNAKE_CASE (e.g., `CONFIG_DOC_ID`, `STATUSES`)

4. **Firebase Operations**:
   - Always use `try/catch` for async operations
   - Check `db` and `userId` availability before operations
   - Use `merge: true` for partial updates with `setDoc`
   - Handle both Timestamp objects and Date objects for deadlines

### Important Implementation Details

1. **Authentication Flow**:
   - Firebase Auth signs in anonymously first
   - Shared secret key checked against Firestore config
   - Default key: `close-admin-2025`
   - Only after key validation does app become accessible

2. **Period Management**:
   - Default opening period: `2025-08` (defined in `DEFAULT_OPENING_PERIOD`)
   - Period format: `YYYY-MM`
   - Current period = newest open period OR latest closed period
   - Closing a month creates the next month with rolled-forward tasks

3. **File Upload Constraints**:
   - Files stored as Base64 data URLs in Firestore
   - Recommended max: 1MB (Firestore document limit)
   - Files cleared during task roll-forward
   - Only uploader can delete attached files

4. **Status Calculations**:
   - Overdue: deadline < today AND status ≠ Completed
   - Due Today: deadline = today
   - Status badge uses `getTaskStatusProps` helper (lines 73-105)

## Troubleshooting Guide

### Common Issues

#### Firebase Permission Errors
**Symptom**: "Missing or insufficient permissions" in console
**Cause**: Security rules or authentication not properly initialized
**Fix**:
- Ensure Firebase Auth completes before data fetching (check `isAuthReady`)
- Verify shared secret key is entered
- Check 50ms delay in data fetch useEffect (line 437)

#### Tasks Not Appearing
**Symptom**: Empty table or "No tasks found"
**Cause**: Period not initialized or filters too restrictive
**Fix**:
- Check `allPeriods` state - should contain current period
- Clear filters
- Verify template was loaded if new instance
- Check browser console for Firestore errors

#### File Upload Failures
**Symptom**: "File reading failed" or save errors
**Cause**: File too large or encoding error
**Fix**:
- Reduce file size below 1MB
- Try different file format
- Check browser console for Base64 conversion errors

#### Month Not Closing
**Symptom**: "Close Month" button disabled
**Cause**: Not all tasks completed or period already closed
**Fix**:
- Verify all tasks have status "Completed" (check summary counter)
- Ensure viewing current period (not archive)
- Check `canCloseMonth` condition (line 1305)

### Debug Checkpoints

1. **Firebase Connection**: Check `db` and `auth` state in console
2. **Authentication**: Verify `isAuthenticated` and `userId` are set
3. **Data Loading**: Inspect `allPeriods` and `currentPeriod` state
4. **Filters**: Log `filteredTasks` vs `tasks` to see filter impact
5. **Period State**: Check `activePeriodData` and `isCurrentPeriodClosed`

## Testing Strategy

### Manual Testing Checklist

**Authentication**:
- [ ] Login with correct key grants access
- [ ] Login with wrong key shows error
- [ ] Default key works on fresh instance

**Task Management**:
- [ ] Create new task with all fields
- [ ] Edit existing task
- [ ] Delete task
- [ ] Toggle completion checkbox
- [ ] Upload file to task (<1MB)
- [ ] Download attached file
- [ ] Delete attached file (as uploader)

**Period Management**:
- [ ] Close current month (all tasks complete)
- [ ] Verify next month created with rolled tasks
- [ ] Verify deadlines adjusted to new month
- [ ] Verify files not copied to new month
- [ ] View archived periods
- [ ] Navigate between periods

**Configuration**:
- [ ] Add/edit/delete locations
- [ ] Set hub location (radio button)
- [ ] Add/edit/delete categories
- [ ] Save configuration
- [ ] Create template from current setup
- [ ] Verify template loads on new instance

**Filtering & UI**:
- [ ] Filter by location, category, status, owner
- [ ] Clear all filters
- [ ] Verify overdue highlighting (red background)
- [ ] Verify due today highlighting (yellow background)
- [ ] Check responsive layout on mobile

## Deployment Notes

### As Static Site
1. Upload `index.html` to web server
2. Configure Firebase config injection via global variables:
   ```javascript
   window.__app_id = "your-app-id";
   window.__firebase_config = JSON.stringify({...});
   window.__initial_auth_token = "optional-custom-token";
   ```
3. Set up Firebase Firestore with appropriate security rules

### As Claude Artifact
1. Copy entire `index.html` content
2. Provide Firebase config as artifact parameters
3. Security rules should allow public read/write on `/artifacts/{appId}/public/data/*`

### Security Considerations
- Shared secret key stored in Firestore (not secure for sensitive data)
- Firebase security rules should restrict write access appropriately
- Consider implementing proper user authentication for production use
- File uploads are public if someone knows the period/task ID

## Future Enhancement Ideas

1. **Export/Import**: CSV export of tasks, JSON backup/restore
2. **Email Notifications**: Remind owners of upcoming deadlines
3. **User Management**: Proper multi-user auth with permissions
4. **Task Templates**: Pre-defined task lists per category
5. **Analytics**: Charts showing completion trends over time
6. **Comments**: Task-level discussion threads
7. **Attachments**: Use Firebase Storage instead of Base64
8. **Mobile App**: React Native version with offline support

## AI Assistant Guidelines

### When Asked to Add Features
1. Read the entire index.html file first
2. Understand the single-file architecture constraint
3. Locate the appropriate section for changes
4. Maintain consistency with existing patterns
5. Update multiple places if adding task fields (schema, form, display, rollover)
6. Consider impact on Firestore operations and data structure

### When Asked to Fix Bugs
1. Review the Troubleshooting Guide above
2. Check related state management and useEffect dependencies
3. Verify Firebase async operation handling
4. Test edge cases (empty data, closed periods, missing fields)
5. Ensure backward compatibility with existing data

### When Asked to Refactor
1. Respect the single-file constraint (unless explicitly asked to split)
2. Preserve all functionality
3. Maintain Firebase integration patterns
4. Keep the no-build-process approach
5. Test thoroughly as refactoring can break subtle dependencies

### Code Quality Standards
- Always handle async errors with try/catch
- Provide user feedback for operations (alerts, status messages)
- Maintain responsive design
- Keep accessibility in mind (ARIA labels, keyboard navigation)
- Comment complex logic (especially date calculations, rollover)
- Use semantic HTML elements
- Follow React best practices (avoid inline object creation in JSX, proper key props)

## Quick Reference

### Important Line Numbers
- Global config injection: 24-27
- Firestore paths: 59-66
- Main App component: 249-1548
- Auth screen: 768-830
- Config modal: 833-999
- Task modal: 1001-1270
- Close month logic: 693-762
- Task roll-forward: 710-748

### Key Functions
- `handleLogin`: Validates shared secret key (346-390)
- `handleSaveTask`: Creates/updates task (635-646)
- `handleCloseMonth`: Closes period and rolls forward (693-762)
- `handleSaveAsTemplate`: Saves current setup as template (579-631)
- `updatePeriodTasks`: Saves tasks to Firestore (413-426)
- `getTaskStatusProps`: Calculates status badge (73-105)

### State Variables
- `isAuthenticated`: Controls access to app
- `currentPeriod`: Active period (YYYY-MM)
- `viewArchive`: Whether viewing archived period
- `tasks`: Task array for active period
- `locations`, `categories`: Master config
- `masterTemplate`: Template for new instances

---

**Last Updated**: 2026-01-17
**Codebase Version**: Initial version (commit ff15e52)
**Maintained By**: AI Assistants & Human Developers
