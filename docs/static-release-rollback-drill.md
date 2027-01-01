# Static Release Rollback Drill

A rollback should restore a coherent release even when HTML and static assets are cached separately. In a staging environment, select a baseline build and a candidate build with a visible markup change and at least one fingerprinted asset.

## Procedure

Publish the candidate and record its build identifier. Open a page in a new browser profile and in one that already cached the previous release. Restore the baseline through the standard deployment procedure. Reload the page in both profiles and check the build marker, styles, and script requests. Confirm that baseline pages reference assets still available on the deployment host.

## Example

If the restored page references a stylesheet removed by the candidate upload, the rollback can appear successful in a warm browser while failing for a new visitor.

## Record the result

Capture the two build identifiers and recovery time. Close the drill only after both browser profiles can open and use the restored pages.
