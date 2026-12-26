# Robots Directive Release Review

Use this checklist after changing a static site's crawler rules, page templates, or staging configuration. Start with a short inventory of URLs and write down the intended policy for each one. Include a public guide, a page that should stay out of search, and a staging address if the project has one.

## Compare the deployed rules with the release plan

1. Open the published crawler rules on the intended hostname. Compare them with the release plan and look for broad rules copied from staging.
2. Inspect representative page HTML and response headers for any indexing directives. Record the response that the reviewer actually observed.
3. Compare public URLs with the sitemap and internal navigation. Flag a sitemap entry that contradicts the page's stated purpose.
4. Review restricted material separately. If access restrictions are required, test them as a signed-out visitor and record the result.
5. Repeat the sample after deployment, including pages that inherit a shared template.

## Review record

| Sample | Expected outcome | Evidence to retain |
| --- | --- | --- |
| Public buyer guide | The production checks agree with its public status. | Final URL, response code, and relevant directives. |
| Preview page | Public navigation and the sitemap omit it. | Navigation location and sitemap comparison. |
| Staging page | Signed-out behaviour matches the team's access policy. | Observed response and reviewer timestamp. |

## Decide what to fix

Separate a rule problem from a deployment or host problem. Check the hostname and final URL before editing a shared template. Assign fixes to the person who manages the relevant rule or header, then rerun the affected samples from a fresh session.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit advertisingaccount.net](https://advertisingaccount.net/)
<!-- github-publisher:resources:end -->
