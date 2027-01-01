# Static Font Fallback Release Review

A font can load correctly on a developer machine while failing for a first-time reader. Choose a page with a long headline, a compact navigation bar, and an inline icon. Record the intended fallback families and the expected layout before testing.

## Procedure

Open the site in a fresh browser profile to eliminate cached fonts. Use browser developer tools to block the webfont files and reload the page. Check that the fallback keeps headings readable, that navigation items remain reachable, and that any icon rendered from a font still has a usable text label. Repeat on a small screen and with a slow network profile.

## Example

A fallback heading may wrap onto an extra line. The release issue is whether that wrap covers a control or hides content below it.

## Record the result

Record the affected font, page, viewport, and screenshots from both states. Treat invisible labels and overlapping controls as issues to fix before release.
