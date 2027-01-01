# Static Search Index Freshness Review

A static search index can lag behind a successful site deployment. Pick one added page, one renamed page, and one deliberately removed page. Note the release identifiers for both the rendered site and the index.

## Procedure

Query the added page by an uncommon phrase from its body. Query the old title of the renamed page and inspect the displayed title and destination. Query the removed page's exact title, then open the index from a clean browser session. Check that its cache policy matches the site's rollout process.

## Example

If the site shows the new guide but search still links to the old slug, record the index build date and confirm whether a new index is actually in the deployment package.

## Record the result

Capture the three queries, the visible results, and the corresponding URLs. Hold the search rollout when a stale result leads to an error page or a newly published critical page cannot be found.
