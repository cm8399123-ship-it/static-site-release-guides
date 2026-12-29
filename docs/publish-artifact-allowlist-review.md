# Publish Artifact Allowlist Review

Use this checklist before copying a static build to its production host. The goal is to publish the pages and assets intended for readers while keeping intermediate files and local working material out of the release.

## Review steps

1. List the directories and file patterns approved for publication. Include page templates only when the build intentionally exposes them as documentation or downloadable assets.
2. Build into a clean output directory and compare its contents with the approved list. Check for source notes, backup files, duplicate archives, and drafts that do not belong in the public package.
3. Inspect a representative HTML page and confirm every local stylesheet, script, or image it references is included. Repeat with a page nested below a section.
4. Record any exception with an owner and reason. Remove an unintended artifact from the build process and regenerate the output rather than relying on a manual delete after every release.
5. After deployment, check the expected entry page and two representative asset paths against the reviewed output.

## Worked example

An exported build contains the published guides and a zipped working directory that was copied by a broad file pattern. Narrow the copy rule, rebuild from clean output, and confirm the public pages still load.

## Acceptance and follow-up

Retain the release identifier, approved paths, exceptions, and sample page results. Reuse the inventory when the template or asset directory changes.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit mingxiaow.com](https://mingxiaow.com/)
<!-- github-publisher:resources:end -->
