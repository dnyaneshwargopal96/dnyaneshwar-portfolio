# Semantic Portfolio Website

A four-page personal portfolio built with HTML5, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home
- `about.html` — About and skills
- `projects.html` — Project summaries
- `contact.html` — Accessible contact form

## Run locally
Open `index.html` in a browser, or use the VS Code Live Server extension.

## Before publishing
1. Replace `https://example.com/` canonical URLs with the real published URLs.
2. Replace `replace-with-your-email@example.com` in `contact.html` with an email address you control.
3. Verify project descriptions, technologies and completion status.
4. Add a real `robots.txt` and sitemap if publishing the site.
5. Test every page using keyboard navigation, Lighthouse and an accessibility checker.

## Accessibility features
- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`
- One descriptive `h1` per page and logical heading hierarchy
- Skip link to main content
- Explicit form labels, native input types and required-field validation
- Visible keyboard focus styles and `aria-current` navigation state
- Status message announced with `role="status"` and `aria-live`
- Responsive layout and reduced-motion preference support

A perfect Lighthouse score cannot be guaranteed by source code alone. Scores depend on deployment, browser, audits and runtime conditions. Run Lighthouse on the deployed pages and fix any reported issues.
