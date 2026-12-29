# Static Release MIME Type Review

Use this check when deployment rules, file extensions, or static assets change. The file delivered to a visitor should be usable in the format that its published route promises. A server can return a successful response while serving the wrong type of file, so compare both the response and what the browser can do with it.

## Review steps

1. Inventory a sample HTML page, stylesheet, script, and one downloadable item or structured data file.
2. Request each published path and record its status, final URL, and Content-Type. Compare those results with the format expected by the build.
3. Open the page in a fresh browser session and check that the linked stylesheet, script, and representative download behave as intended.
4. Look for a fallback page being returned from a missing asset route. Compare the response body with the expected asset before changing shared server settings.
5. Retest the corrected path and a neighbouring file that uses the same deployment rule.

## Worked example

A stylesheet path returns an HTML fallback and the page appears unstyled. Confirm the stylesheet exists in the deployed build, correct the routing rule or asset path, and reopen the page and the stylesheet separately.

## Acceptance and follow-up

Keep a release record with the path, expected format, observed header, visible behaviour, and correction owner.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit tableplusdownload.com](https://tableplusdownload.com/)
<!-- github-publisher:resources:end -->
