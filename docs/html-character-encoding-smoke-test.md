# HTML Character Encoding Smoke Test

Use this checklist after changing a static site generator, localisation source, or deployment process. A small set of reference characters can expose text that has been altered by a build or served with an unexpected encoding. Test the published page as well as the generated file.

## Review steps

1. Choose representative characters from real pages, including an accented word, punctuation, and text from each script the site publishes.
2. Record the expected characters and their locations in a heading, body paragraph, and metadata field where applicable.
3. Inspect the generated HTML and open the deployed version in a fresh browser session. Compare visible text with the approved source instead of correcting only the preview.
4. Check a copied link label, a page title, and any structured metadata that depends on non-ASCII text.
5. If corruption occurs, trace it from the content source through the generated file and server response. Retest the same sample after the fix.

## Worked example

The source article contains a proper name with an accent, but the published title shows replacement characters. Check the source encoding, export step, and response declaration before changing the text itself.

## Acceptance and follow-up

Save the affected route, original text sample, observed output, and build reference so another reviewer can repeat the test.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit panalodownload.com](https://panalodownload.com/)
<!-- github-publisher:resources:end -->
