# remotion-cloud-renderer

Manual render workflow for the private `kothaunaing/my-animations-2` project. This renderer repository contains only workflow and documentation files, not a copy of the project or its assets.

## Owner setup

1. Keep `my-animations-2` private. The workflow refuses to run if the source repository is public. Review whether the hosted setup fits [GitHub Actions terms](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#actions).
2. Use a dedicated Cloudflare R2 bucket in the standard jurisdiction. Keep its public development URL and public custom domains disabled. Create R2 Object Read & Write credentials scoped only to this bucket.
3. Create one fine-grained GitHub token scoped to `my-animations-2` with Contents read access only.
4. In `remotion-cloud-renderer`, configure a GitHub environment named `private-render` and allow deployments only from branch `main`. Add the following as environment secrets, never in source control or chat: `PRIVATE_REPO_TOKEN`, `R2_ACCOUNT_ID`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, and `R2_SECRET_ACCESS_KEY`.
5. Restrict write access to trusted collaborators. The public Actions run is observable, and the composition input must not be treated as secret. Use the private repository's own render workflow for confidential titles, metadata or jobs.

## Run and download

Open Actions → Render private Remotion project → Run workflow on `main`. Enter a composition ID and try `0-59` with a nonsensitive composition first. Leave the frame range blank for a full cut. Remotion uses 100% of the CPU threads it detects.

Download the MP4 from the configured private R2 bucket. The job summary gives the object key, not a public URL. The workflow never uploads an Actions artifact or saves a shared dependency cache. It suppresses private render output in public logs; if a test fails with a generic error, diagnose it in the private repository's render workflow.
