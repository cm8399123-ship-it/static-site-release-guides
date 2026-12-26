# Image Asset Release Review

Use this review after replacing image files, reorganising an `images/` directory, or reusing a page template on a static site. Review a landing page, a content page, and a page nested under a section. Include at least one image that carries information the surrounding text does not repeat.

## Check paths and presentation

1. Load each page on desktop and on a narrow mobile viewport. Look for broken thumbnails, unexpected cropping, and images that overlap text.
2. Compare image paths on the page with the published asset inventory. A path that works on the homepage can fail on a nested page when the source uses a relative URL.
3. Check alternative text for informative images. For decorative images, verify that their treatment matches the page's accessibility notes.
4. Inspect a representative image at its displayed size. Flag visible distortion or a large asset that downloads for a tiny thumbnail.
5. Reload from a fresh session after replacing an image. Confirm the visible artwork and final asset URL are the ones approved for publication.

## Example asset checks

| Asset | Expected result | Evidence |
| --- | --- | --- |
| Detail-page screenshot | Labels remain readable without clipping. | Mobile screenshot and source filename. |
| Shared logo | The correct file loads from a nested page. | Page path and final asset URL. |
| Decorative banner | The content remains understandable without the image. | Page heading and image treatment. |

In the release log, distinguish file problems from template problems. A missing file can affect one page, while a shared path or CSS rule can affect every page that uses the template.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit facebookagency.net](https://facebookagency.net/)
<!-- github-publisher:resources:end -->
