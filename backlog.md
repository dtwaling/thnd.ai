---
title: Project Backlog
description: Features and issues tracking for THND.ai website development
---

# THND.ai Project Backlog

This document tracks features, enhancements, and issues for the THND.ai documentation website. All items follow the templates defined in [bl-item-templates.md](./bl-item-templates.md).

**Last Updated:** 2026-01-11

---

## 🎯 Active Sprint

_No items currently in active sprint_

---

## 📋 Ready for Development

_Items prioritized and ready to be worked on_

---

## 🔮 Feature Backlog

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

**Status:** Backlog

---

### [FEATURE-002] Enhanced Tailwind Integration

**Type:** Feature

**User Story:**
As a developer,
I want enhanced Tailwind CSS utilities and configuration,
So that I can build complex layouts and components more efficiently.

**Requirements:**
- [ ] Review current Tailwind 4.x setup with @tailwindcss/vite
- [ ] Evaluate need for additional Tailwind plugins
- [ ] Create custom utility classes for common patterns
- [ ] Document Tailwind conventions in CLAUDE.md
- [ ] Ensure compatibility with Starlight theme

**Use Case:**
Developers building custom components can leverage extended Tailwind utilities (spacing, colors, typography) that align with the site's design system. Custom utilities reduce repetitive CSS and maintain consistency across components.

**Priority:** Low

**Estimated Effort:** Medium

**Dependencies:**
- Current Tailwind 4.x setup must remain functional

**Status:** Backlog

---

### [FEATURE-003] Markdoc Integration

**Type:** Feature

**User Story:**
As a content author,
I want Markdoc support for enhanced Markdown authoring,
So that I can use more powerful content components and validation.

**Requirements:**
- [ ] Install and configure @astrojs/markdoc
- [ ] Create custom Markdoc tags for site components
- [ ] Test compatibility with existing MDX content
- [ ] Document Markdoc usage patterns
- [ ] Ensure Starlight compatibility

**Use Case:**
Content authors can use Markdoc's tag-based syntax to embed complex components (Card, CardGrid, Accordion) directly in Markdown without JSX syntax. This provides a cleaner authoring experience and better validation.

**Priority:** Low

**Estimated Effort:** Large

**Dependencies:**
- None

**Status:** Backlog

**Notes:**
Need to evaluate whether Markdoc provides significant benefits over current MDX setup. May conflict with Starlight's content processing.

---

### [FEATURE-004] RSS Feed Implementation

**Type:** Feature

**User Story:**
As a site visitor,
I want an RSS feed for site updates,
So that I can stay informed about new content without visiting the site.

**Requirements:**
- [ ] Configure @astrojs/rss (already installed)
- [ ] Create RSS feed endpoint
- [ ] Include all documentation pages in feed
- [ ] Add RSS link to site navigation
- [ ] Test feed validation

**Use Case:**
Visitors can subscribe to the THND.ai RSS feed to receive notifications when new documentation pages (e.g., blog posts, announcements, litepaper updates) are published.

**Priority:** Low

**Estimated Effort:** Small

**Dependencies:**
- None

**Status:** Backlog

**Notes:**
@astrojs/rss is already installed (v4.0.11) but not configured. Low-hanging fruit.

---

### [FEATURE-005] Search Functionality Enhancement

**Type:** Feature

**User Story:**
As a site visitor,
I want enhanced search capabilities,
So that I can quickly find specific information across all documentation.

**Requirements:**
- [ ] Evaluate Starlight's built-in search (Pagefind)
- [ ] Customize search result styling
- [ ] Add search keyboard shortcuts
- [ ] Optimize search indexing for performance
- [ ] Add search analytics (optional)

**Use Case:**
Visitors can use keyboard shortcuts (⌘K / Ctrl+K) to open search, type queries, and quickly navigate to relevant documentation sections. Search results highlight matching content with context.

**Priority:** Medium

**Estimated Effort:** Small

**Dependencies:**
- None

**Status:** Backlog

**Notes:**
Starlight includes Pagefind by default. This task focuses on customization rather than implementation from scratch.

---

## 🐛 Issue Backlog

### [ISSUE-001] Theme Selector Component Override Validation

**Type:** Issue/Bug

**Issue Description:**
Need to verify that the theme selector override (`EmptyComponent.astro`) is fully functional and doesn't cause console errors or accessibility issues.

**Area Affected:**
Theme system, site-wide

**Expected Behavior:**
Theme selector should be hidden with no console errors or accessibility warnings. Dark mode should be enforced across all pages.

**Actual Behavior:**
Appears to work correctly, but comprehensive testing across all pages and components hasn't been documented.

**Steps to Reproduce:**
1. Navigate to any page on the site
2. Open browser DevTools console
3. Check for any theme-related errors or warnings
4. Run accessibility audit (Lighthouse)
5. Verify no theme toggle UI is visible

**Environment:**
- Browser: All major browsers
- Device: Desktop, Mobile
- OS: All platforms

**Severity:** Low

**Priority:** Low

**Status:** Backlog

**Workaround:**
None needed - appears functional

**Notes:**
This is a validation task rather than a critical bug. Should be tested as part of pre-launch checklist.

---

### [ISSUE-002] Build Minification Disabled

**Type:** Issue/Bug

**Issue Description:**
Production builds have minification disabled (`vite.build.minify: false`), resulting in larger bundle sizes than necessary.

**Area Affected:**
Build process, production deployment

**Expected Behavior:**
Production builds should be minified to reduce bundle size and improve load times.

**Actual Behavior:**
Builds are not minified, resulting in larger-than-necessary JavaScript and CSS files.

**Steps to Reproduce:**
1. Check `astro.config.mjs` line 40-42
2. Run `npm run build`
3. Inspect `./dist/` output file sizes
4. Compare to expected minified sizes

**Environment:**
- Build environment: All platforms

**Severity:** Medium

**Priority:** Medium

**Status:** Backlog

**Workaround:**
None - requires configuration change

**Notes:**
Minification was likely disabled during development/debugging. Should be re-enabled before production launch unless there's a specific reason to keep it off (e.g., Cloudflare-specific issue).

---

## 📦 Completed Items

_Items that have been implemented and deployed_

- ✅ Dark mode implementation with forced dark theme
- ✅ Tailwind CSS 4.x migration
- ✅ Custom Card and CardGrid components
- ✅ Cloudflare Pages deployment setup
- ✅ Starlight documentation framework integration
- ✅ Obsidian vault configuration for non-developers

---

## 🚫 Cancelled Items

_Items that will not be implemented_

_None at this time_

---

## Backlog Management

### How to Add Items

1. Review [bl-item-templates.md](./bl-item-templates.md) for template formats
2. Choose the appropriate template (Feature or Issue)
3. Assign the next sequential number (e.g., FEATURE-006, ISSUE-003)
4. Fill out all required fields
5. Add to appropriate section (Feature Backlog or Issue Backlog)
6. Update "Last Updated" date at top of document

### How to Create GitHub Issues

When ready to work on a backlog item:

1. Copy the full item content from this document
2. Create a new GitHub issue with the same title (including identifier)
3. Use the backlog item content as the issue body
4. Add appropriate labels (feature, bug, priority, etc.)
5. Update the backlog item status to "In Progress"
6. Link the GitHub issue in the backlog item notes

### Priority Guidelines

- **Critical:** Blocking issue or must-have feature for launch
- **High:** Important for user experience or site functionality
- **Medium:** Nice to have, improves quality
- **Low:** Future enhancement, minimal impact

### Effort Estimates

- **Small:** < 4 hours
- **Medium:** 4-16 hours (0.5-2 days)
- **Large:** 16-40 hours (2-5 days)
- **XLarge:** > 40 hours (1+ week)

---

## Notes

- All items should follow templates defined in [bl-item-templates.md](./bl-item-templates.md)
- Keep this document synchronized with GitHub issues
- Archive completed items to "Completed Items" section
- Review and prioritize backlog regularly
- Update status as work progresses

---

**Contributors:** See git history for full contributor list
