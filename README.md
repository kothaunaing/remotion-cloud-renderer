# remotion-cloud-renderer

This public repo contains a manual GitHub Actions workflow for rendering from the private `kothaunaing/my-animations-2` repo. It does not contain a copy of the private project or its assets.

**Public downloads:** Anyone signed into GitHub can download the MP4 while the artifact is available. Use this workflow only for videos and previews you're comfortable sharing publicly. For a private MP4, use the workflow in `my-animations-2` instead.

## One-time setup

In this repo's **Settings → Environments → private-render**, add `PRIVATE_REPO_TOKEN` as an **environment secret**. Use a fine-grained GitHub token restricted to `my-animations-2` with **Contents: Read-only**. Keep the environment limited to branch `main`. Don't put the token in a commit or chat. No R2 or encryption is needed.

## Render and download

1. In **Actions → Render private Remotion project → Run workflow**, choose `main` and enter the exact composition ID. Inputs and run metadata on a public workflow should not be treated as confidential.
2. Check **Allow anyone signed into GitHub to download this MP4**. Leave **frames** blank to render the full composition, with its native size and audio. Only enter a frame range (for example, `0-59`) for a preview.
3. Open the completed run and select **Artifacts → `<composition-id>.mp4`** (for example, `PythagoreanTheoremVertical.mp4`). GitHub may open the video in your browser; use its download or save option. The artifact expires after one day.

The workflow uses Auto concurrency (100% of the runner's CPU threads). It does not cache dependencies or print the private render log, and it never runs on pushes or pull requests.
