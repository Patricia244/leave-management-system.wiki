# Coding Standards & Conventions

This page defines **best practices** for writing, naming, and managing code in Absento.

---

## 1. Issue Types (GitHub)

Use labels consistently for issues:

| Type         | Description                                                                 | Example Title                                   |
| ------------ | --------------------------------------------------------------------------- | ----------------------------------------------- |
| **Bug**      | Something is broken, unexpected behavior                                   | `bug: leave balance not updating`               |
| **Enhancement** | New feature or improvement                                                | `enhancement: add team leave calendar view`    |
| **Chore**    | Maintenance tasks, refactoring, or configuration updates                    | `chore: update dependencies to latest versions`|

---

## 2. File & Folder Naming

- **Folders**: `kebab-case` (all lowercase, hyphen separated)
  - Example: `leave-request`, `leave-balance`
- **Files**: `PascalCase` for components, `camelCase` for utilities
  - Components: `LeaveForm.jsx`, `AdminDashboard.jsx`
  - Utilities: `calculateLeave.js`, `formatDate.js`
- **Styles**: Match component name
  - `LeaveForm.css` or `LeaveForm.module.css`

**Example folder structure:**
frontend/
├── components/
│ ├── LeaveForm.jsx
│ ├── AdminDashboard.jsx
├── utils/
│ ├── calculateLeave.js
│ └── formatDate.js


---

## 3. Component Naming

- Use **PascalCase** for React components
  - Example: `LeaveRequestTable`, `NotificationModal`
- Use **functional descriptive names**
  - ✅ Good: `LeaveApprovalButton`
  - ❌ Bad: `Btn1`, `StuffComponent`

---

## 4. Variable Naming

- Use **camelCase** for variables and functions
  - ✅ `leaveBalance`, `submitLeaveRequest()`
  - ❌ `Leave_Balance`, `Submit_Leave`
- Use **clear, descriptive names**
  - ✅ `totalLeaveDays`  
  - ❌ `tld`
- Boolean variables should indicate true/false meaning
  - ✅ `isApproved`, `hasRemainingLeave`  
  - ❌ `statusFlag`

---

## 5. General Code Conventions

- Use **2 spaces** indentation (or follow project ESLint/Prettier rules)
- Always write **comments** for complex logic
- **No console logs** in production code
- Functions should be **short and single-purpose**
- Reusable code goes in `utils` or `components` folder

---

## 6. Commit Message Guidelines

Follow this **format**:  

**Types:**
- `feat` → new feature  
- `fix` → bug fix  
- `chore` → maintenance  
- `docs` → documentation  

**Examples:**
- `feat: add leave approval workflow`  
- `fix: correct leave balance calculation`  
- `chore: upgrade Node.js version`  
- `docs: add coding standards page`

---

## 7. Pull Requests

- Always create a **feature branch**  
- Include **issue reference** if applicable
