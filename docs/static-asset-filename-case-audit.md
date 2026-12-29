# Static Asset Filename Case Audit

Run this audit when moving a static build between development and production environments. A reference that works locally can fail on a host that treats filename case differently. Test the actual paths produced by the build rather than relying on the spelling in a source folder alone.

## Review steps

1. List a sample of nested pages with local styles, images, scripts, and downloadable files.
2. Read the paths from the generated HTML and compare every path segment with the exact name in the output inventory.
3. Check shared references in stylesheets and templates. Include files renamed only by changing capitalisation.
4. Open the relevant production pages in a fresh session and record failing asset requests and the expected file paths.
5. Fix the reference or source filename consistently and rebuild the output. Retest the original nested route and another page that uses the same shared asset.

## Worked example

A template requests images/Logo.png, but the deployed directory contains images/logo.png. Fix the shared path, regenerate the output, and confirm that the same filename is referenced across the homepage and nested guide.

## Acceptance and follow-up

Keep the build identifier and the two spellings in the issue record so the next deployment can verify the correction.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit panalokoapkdownload.com](https://panalokoapkdownload.com/)
<!-- github-publisher:resources:end -->
