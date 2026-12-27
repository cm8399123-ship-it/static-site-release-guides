# Static Release Rollback Log

Prepare a rollback record before a static-site deployment that changes templates, routes, or assets. The record should help the release owner restore a known build and identify any state that needs to be checked after restoration.

## Review steps

1. Identify the current production build and record the release reference, timestamp, and person who approved it.
2. List the routes and shared assets affected by the new deployment. Choose a small smoke-test sample from that list.
3. Write the authorised steps for restoring the previous publication and identify who can perform them. Record which hosting or cache steps need separate review.
4. Define the failure conditions that trigger an escalation. After a restoration, open the sampled URLs and record the observed build and response.

## Worked example

A new build loads with missing style files across several detail pages. The owner restores the prior build and checks a detail page, the index, and a stylesheet referenced by both pages.

## Acceptance and follow-up

Keep the release decision, selected build, sample results, and follow-up issue together. Review the rollback record before the next deployment.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit whitelistaccount.net](https://whitelistaccount.net/)
<!-- github-publisher:resources:end -->
