# Framer release procedure

Status: staged for review on 26 November 2026; production approval not granted.

- Project: iuFAULj0ZU07WpAzPDbI; Blog collection: EEv3Nygkn.
- Review branch: ky3c2mftk (soft-shore).
- Preview: https://blissful-unicorn-479437--soft-shore-ky3c2mftk.framer.app
- Production: https://andremeloniphotography.co
- This preview is historical. Recheck current main and the exact intended changes before using any preview.

## Boundary

The repository entry point only creates a local review JSON file. It has no
Framer SDK, credentials, network calls, CMS mutation or publish capability.
Passing an approval-like environment variable cannot change that boundary.
A clean review plan is a proposal, never authorisation to release.

## Before any release

1. Obtain Andre's explicit approval of the exact verified preview/version and scope.
2. Re-read main and branch changes; compare them with the approved report. If
   either changed, reconcile and re-test before proceeding. Do not merge other branches.
3. Confirm the Mac scheduler and every other CMS writer cannot overwrite newer
   content. Do not assume this GitHub patch changes an independent Mac checkout.
4. Merge this safeguard PR only when authorised. Verify the installed workflow
   has no scheduled release, credentials, main writes or CMS publish step.
5. Release the approved Framer branch only, using Framer's supported controls.
   Confirm target, changed pages/components/CMS item and version before publishing.
6. Verify both production pages, metadata, canonical URLs, enquiry destinations,
   mobile layouts and HTTP responses after release. Record the actual version.

## Rollback

Keep the previous production version and the pre-change project/CMS snapshot.
If release verification fails, use Framer's version rollback to the recorded
previous production version. Do not replay the six historical GitHub bundles:
they contain outdated text, dates and image descriptions. Recheck affected URLs
after rollback and record what was restored.

## Current known limits

The public repository and its CI do not hold or fetch live site snapshots.
CI uses synthetic coverage and emits a blocked review when no baseline is present.
For a real review, capture the current Blog collection from Framer main using
read-only access. Keep the file private and pass it with
`node framer/publish.mjs --baseline /path/to/private-baseline.json`.
Use the actual capture time (<24 hours), exact project/collection IDs and a
unique id/slug per item; hash each canonical (recursively sorted keys)
JSON object `{draft, fields}` using SHA-256 over UTF-8, with `fields` containing
all serialized CMS control values. Never refresh timestamps on old data.
The blog baseline does not cover standalone page settings; check the current
Framer page and release list separately for page metadata changes.
The old Mac SEO task was found paused on 8 December; the independently approved
blog-release updater was active. Recheck both if changing publishing permissions.
No enquiry form submission or production publication was made during this work.
