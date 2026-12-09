# repo-template

The template every new `epinethrone` repository starts from. It carries the shared
privacy gate (see `epinethrone/privacy-check`): a blocking check that scans text and
images for personal data before anything is published.

## After creating a repository from this template

1. **Install the caller workflow.** GitHub only runs workflows from
   `.github/workflows/`, and it refuses to let apps or tokens without the `workflow`
   scope create files there — so the caller ships in this template as
   `install/privacy.yml`. Open that file, copy its contents, create
   `.github/workflows/privacy.yml` in the web editor, paste, and commit.
2. **Add the secret.** Settings → Secrets and variables → Actions → New repository
   secret: name `PRIVACY_DENYLIST`, value = the personal-terms list (one entry per
   line, the same list used in the other repositories). Without it the check fails
   with a message saying the secret is missing.
3. **Check it runs.** Push a commit or open a pull request — a `privacy` check should
   appear and pass.

## What the check does

Every tracked file, every commit in a pull request, commit messages and author emails
are scanned; images are read for embedded text and OCR-scanned, and an image that
cannot be scanned fails the check. The check itself lives in
`epinethrone/privacy-check` (`dev/privacy_check.py`) — this repository only carries
the one-file caller, so fixes to the check land everywhere at once.
