# Scan Report: GitHub Pages accessibility check

- Issue: https://github.com/mgifford/alt-text-scan/actions/runs/52016755157
- Submitted by: github-actions[bot]
- Scanned at: 2026-12-26T22:17:06.953Z
- Engines used: AXE
- Scan duration: 0.2 minutes
- Total URLs submitted: 3
- Accepted public URLs: 3
- Rejected URLs: 0
- 🎨 **Accessibility personalization (CSS media queries):**
  - 🌙 **Dark mode:** 1 of 3 URLs (33%) support `prefers-color-scheme: dark`
  - ⚡ Reduced motion: None of the scanned URLs support `prefers-reduced-motion: reduce`
  - 🔍 High contrast: None of the scanned URLs support `prefers-contrast: more`
  - 🖥️ **Forced colors:** 1 of 3 URLs (33%) support `forced-colors: active`
  - 🪟 Reduced transparency: None of the scanned URLs support `prefers-reduced-transparency: reduce`
- ALFA outcomes: 0 passed, 0 failed, 0 cantTell, 0 inapplicable
- axe outcomes: 2381 passed, 4 failed, 2 cantTell, 222 inapplicable
- Equal Access outcomes: 0 passed, 0 failed (0 unique, 0 duplicate), 0 cantTell, 0 inapplicable
- AccessLint outcomes: 0 passed, 0 failed (0 unique, 0 duplicate), 0 cantTell, 0 inapplicable
- QualWeb outcomes: 0 passed, 0 failed, 0 cantTell, 0 inapplicable
- Duplicate findings caught by later scanners: 0

## 🎯 Pages with Most Errors

Focus your efforts on these pages to make the biggest impact (combined scanner unique failures):

| Page | axe Unique | Total Unique | Page Title |
|---|---:|---:|---|
| [View Page](https://mgifford.github.io/alt-text-scan/) | 2 | **2** | Alt Text Scan - Alt Text Quality Review |
| [View Page](https://mgifford.github.io/alt-text-scan/reports.html) | 1 | **1** | Alt Text Scan Reports |
| [View Page](https://mgifford.github.io/alt-text-scan/legacy-reports.html) | 1 | **1** | Alt Text Scan Reports |

## 🔧 Most Common Issues (ALFA)

These ALFA accessibility issues appear most frequently across your pages:

✅ No ALFA failed rules detected!

## 🔧 Most Common Issues (axe)

These axe accessibility issues appear most frequently across your pages:

| Rule | Pages Affected | Documentation |
|---|---:|---|
| link-in-text-block | **2** of 3 | [View Rule](https://dequeuniversity.com/rules/axe/4.14.1/link-in-text-block) |
| label-content-name-mismatch | **1** of 3 | [View Rule](https://dequeuniversity.com/rules/axe/4.14.1/label-content-name-mismatch) |

> 💡 **Tip**: Click on the rule documentation links to learn how to fix each issue. Consider fixing the most common issues first for maximum impact.

> 🤖 **Future Enhancement**: This report will soon include AI-powered fix suggestions for authenticated GitHub users (opt-in only, no auto-run AI).

## 🔍 Cross-Page Patterns: Common HTML Issues

These HTML patterns cause the same accessibility errors across multiple pages. **Fix the pattern once in your codebase to fix it everywhere!**

✅ No recurring HTML patterns found across multiple pages. Each issue appears to be page-specific.

## 📊 Detailed Results

Complete scan results for all tested pages:

| Submitted URL | Final URL | Status | HTTP | Redirected | Time (ms) | axe Unique | ALFA Unique | Equal Access Unique | AccessLint Unique | Duplicates | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| https://mgifford.github.io/alt-text-scan/ | https://mgifford.github.io/alt-text-scan/ | OK | 200 | no | 4585 | 2 | 0 | 0 | 0 | 0 | Skipped (not requested) |
|  |  |  |  |  |  |  |  |  |  | axe failed rules: label-content-name-mismatch |
| https://mgifford.github.io/alt-text-scan/reports.html | https://mgifford.github.io/alt-text-scan/reports.html | OK | 200 | no | 4066 | 1 | 0 | 0 | 0 | 0 | Skipped (not requested) |
|  |  |  |  |  |  |  |  |  |  | axe failed rules: link-in-text-block |
| https://mgifford.github.io/alt-text-scan/legacy-reports.html | https://mgifford.github.io/alt-text-scan/legacy-reports.html | OK | 200 | no | 4171 | 1 | 0 | 0 | 0 | 0 | Skipped (not requested) |
|  |  |  |  |  |  |  |  |  |  | axe failed rules: link-in-text-block |

## Detailed Failure Information (ALFA)

## Detailed Failure Information (axe)

### https://mgifford.github.io/alt-text-scan/

#### Rule: [label-content-name-mismatch](https://dequeuniversity.com/rules/axe/4.14/label-content-name-mismatch?application=playwright)
**Impact**: serious
**WCAG**: [SC 2.5.3](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name) (Level A)

**Failure 1:**
- Message: Elements must have their visible text as part of their accessible name
- HTML: `<a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fmgifford.github.io%2Falt-text-scan%2F" class="linkedin-share" target="_blank" rel="noopener noreferrer" aria-label="Share Alt Text Scan on LinkedIn">`
- XPath: `.linkedin-share`

**Failure 2:**
- Message: Elements must have their visible text as part of their accessible name
- HTML: `<a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fmgifford.github.io%2Falt-text-scan%2F" class="linkedin-share" target="_blank" rel="noopener noreferrer" aria-label="Share Alt Text Scan on LinkedIn">`
- XPath: `.linkedin-share`

### https://mgifford.github.io/alt-text-scan/reports.html

#### Rule: [link-in-text-block](https://dequeuniversity.com/rules/axe/4.14/link-in-text-block?application=playwright)
**Impact**: serious
**WCAG**: [SC 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color) (Level A)

**Failure 1:**
- Message: Links must be distinguishable without relying on color
- HTML: `<a href="legacy-reports.html">Browse the legacy archive</a>`
- XPath: `.section-note > a[href$="legacy-reports.html"]`

### https://mgifford.github.io/alt-text-scan/legacy-reports.html

#### Rule: [link-in-text-block](https://dequeuniversity.com/rules/axe/4.14/link-in-text-block?application=playwright)
**Impact**: serious
**WCAG**: [SC 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color) (Level A)

**Failure 1:**
- Message: Links must be distinguishable without relying on color
- HTML: `<a href="reports.html">Return to the alt-text reports</a>`
- XPath: `.section-note > a[href$="reports.html"]`

