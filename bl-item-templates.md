---
title: Backlog Item Templates
description: Templates for creating standardized backlog items for features and issues
---

# Backlog Item Templates

This document defines the standard templates for creating backlog items. All entries in `backlog.md` must follow these templates based on their type.

---

## Template 1: Feature Items

Use this template for new features, enhancements, or functionality additions.

```markdown
### [FEATURE-XXX] Feature Title

**Type:** Feature

**User Story:**
As a [type of user],
I want [goal/desire],
So that [benefit/value].

**Requirements:**
- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

**Use Case:**
[Concise description of how the feature will be used in practice, including the primary user flow]

**Priority:** [Low | Medium | High | Critical]

**Estimated Effort:** [Small | Medium | Large | XLarge]

**Dependencies:**
- [List any dependencies on other features/items, or write "None"]

**Notes:**
[Any additional context, technical considerations, or implementation notes]
```

### Example:

```markdown
### [FEATURE-001] Header/Footer Templates

**Type:** Feature

**User Story:**
As a content author,
I want reusable header and footer templates for documentation pages,
So that I can maintain consistent page structure without manually copying frontmatter.

**Requirements:**
- [ ] Create Astro component for header template
- [ ] Create Astro component for footer template
- [ ] Support customizable page properties via props
- [ ] Provide default values for common properties
- [ ] Document usage in README or CLAUDE.md

**Use Case:**
Content authors creating new documentation pages can import the header/footer components at the top and bottom of their MDX files. The components automatically populate page metadata (title, description, date) while allowing overrides for specific pages. This eliminates copy-paste errors and ensures consistent styling.

**Priority:** Medium

**Estimated Effort:** Medium

**Dependencies:**
- None

**Notes:**
Should work seamlessly with Starlight's existing frontmatter system. Consider making it compatible with the content schema in `content.config.ts`.
```

---

## Template 2: Issue/Bug Items

Use this template for bugs, defects, or unexpected behavior.

```markdown
### [ISSUE-XXX] Issue Title

**Type:** Issue/Bug

**Issue Description:**
[Clear, concise description of the problem]

**Area Affected:**
[Specify which part of the site is affected: Homepage, FAQ, Litepaper, Components, Styling, Build Process, etc.]

**Expected Behavior:**
[Describe what should happen]

**Actual Behavior:**
[Describe what actually happens]

**Steps to Reproduce:**
1. Step one
2. Step two
3. Step three
4. [Observed issue]

**Environment:**
- Browser: [e.g., Chrome 120, Firefox 121, Safari 17]
- Device: [e.g., Desktop, Mobile, Tablet]
- OS: [e.g., macOS, Windows, Linux, iOS, Android]

**Severity:** [Low | Medium | High | Critical]

**Priority:** [Low | Medium | High | Critical]

**Workaround:**
[Describe any temporary workaround, or write "None known"]

**Notes:**
[Any additional context, screenshots, error messages, or logs]
```

### Example:

```markdown
### [ISSUE-001] Images Not Loading in Production Build

**Type:** Issue/Bug

**Issue Description:**
Images stored in `src/assets/logo/` fail to load when the site is deployed to Cloudflare Pages, but work correctly in local development.

**Area Affected:**
Homepage, all pages using logo assets

**Expected Behavior:**
Logo images should load correctly in both development and production environments.

**Actual Behavior:**
Images return 404 errors in production. Browser console shows: `Failed to load resource: the server responded with a status of 404 (Not Found)`

**Steps to Reproduce:**
1. Run `npm run build`
2. Deploy `./dist/` to Cloudflare Pages
3. Navigate to homepage
4. Open browser DevTools Network tab
5. Observe 404 errors for logo assets

**Environment:**
- Browser: Chrome 120, Firefox 121 (both tested)
- Device: Desktop
- OS: macOS, Windows (both affected)

**Severity:** High

**Priority:** High

**Workaround:**
Move logo files to `public/` directory and update image paths to use absolute paths instead of relative imports.

**Notes:**
This may be related to how the Cloudflare adapter handles asset bundling with Sharp. Check `astro.config.mjs` image service settings.
```

---

## Item Numbering Convention

- **Features:** Use sequential numbering `FEATURE-001`, `FEATURE-002`, etc.
- **Issues:** Use sequential numbering `ISSUE-001`, `ISSUE-002`, etc.

When creating GitHub issues from backlog items, use the same identifier in the issue title for traceability.

---

## Status Tracking

Each backlog item can have one of the following statuses:

| Status | Description |
|--------|-------------|
| **Backlog** | Identified but not yet prioritized |
| **Ready** | Prioritized and ready to be worked on |
| **In Progress** | Currently being worked on |
| **Review** | Pending code review or testing |
| **Done** | Completed and deployed |
| **Cancelled** | Will not be implemented |

Add a `**Status:**` field to track progress if needed.

---

## Usage Guidelines

1. **Use the appropriate template** based on whether you're adding a feature or reporting an issue
2. **Fill out all required fields** - don't leave sections blank
3. **Be specific and actionable** - vague descriptions make implementation difficult
4. **Link related items** - reference other backlog items using their identifiers
5. **Update status regularly** - keep the backlog current as work progresses

---

**Last Updated:** 2026-01-11
