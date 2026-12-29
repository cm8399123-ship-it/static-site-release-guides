# Static Page Button State Review

Use this review after a static template changes a button, download action, or link styled as a control. A reader should be able to tell which controls are available and what happens when they use one. Include a primary action and a less prominent control in the sample.

## Review steps

1. List the visible label, intended action, and destination for each sampled control.
2. Test the default, hover, focus, and pressed states where the component provides them. Use a keyboard to confirm focus moves in the expected order.
3. On a phone, test the control from the beginning of the relevant task. Check that two adjacent controls are easy to distinguish and select.
4. Check that inactive states communicate why the action is unavailable and whether the page offers a useful next step.
5. Record the component version, browser, and expected behaviour. Retest a second page if the correction affects a shared template.

## Worked example

A link styled as a download button looks disabled but opens a file. The release owner makes the visual state agree with the actual action, then retests navigation with both touch and keyboard.

## Acceptance and follow-up

A passing control has a clear action, visible focus, and predictable behaviour across the sampled views. Keep the test record beside the release notes.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit tablepluslegit.com](https://tablepluslegit.com/)
<!-- github-publisher:resources:end -->
