# Static website viewport checklist

Check a local copy of `web/html/` with external requests blocked. Keep the
local CSS and JavaScript enabled. Stay signed out. No account or real data
is needed. Set browser zoom to 100% and enable keyboard navigation.

Use responsive mode with these sizes in CSS pixels. Reload after each resize.

| Viewport | Expected header |
| --- | --- |
| 320 × 640 and 390 × 844 | Collapsed menu with a visible button |
| 760 × 900 | Last width with a collapsed menu |
| 761 × 900 and 1280 × 800 | Inline navigation with no menu button |

Run each check on `main.html`, `wiki.html`, `tutorial.html`,
`contributors.html` and `konto.html` under `web/html/`.

- [ ] Read the full header and page. Look for clipped labels,
  overlapping controls or sideways page movement. Long code samples may
  scroll inside their own boxes. Check both ends of a sample on the Wiki.
- [ ] Press Tab to reveal the skip link. Activate it and verify
  that the next Tab moves into the main content. Reload and use Tab and
  Shift+Tab to move through the header. Each focused control should have
  a visible outline that the sticky header does not cover.
- [ ] At the smaller widths, focus the menu button and press Enter. Check for
  an expanded state and five visible links. Move through them with Tab
  or Shift+Tab. From a link, press Escape and verify that focus returns
  to the menu button. Reopen with Space. Move focus to Sign in and press
  Escape. Focus should stay on Sign in.
- [ ] Above 760 px, tab across the five links. Press Escape on
  a link. The navigation should stay visible and focus should stay put.
- [ ] With a local contrast checker, compare normal text with
  its background (at least 4.5:1). Check large text, essential control
  boundaries and focus indicators against adjacent colors (at least 3:1).
  Check the current page link and the menu button in both states.

Record the commit, browser, operating system, page, size, and pass, fail
or skipped result. For failures include the keys pressed, expected and
actual behavior, and measured contrast where relevant. Omit personal data.

[Text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
· [Control contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
