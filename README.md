# winget-pkgs

**Candidate verification only; native publication not enabled.**

WinGet manifest collection. This is not yet a WinGet source. Manifest layout: manifests/<first-letter>/<publisher>/<package>/<version>/*.yaml. Validate with winget validate --manifest <directory> on Windows. A REST or supported indexed source is required before users can register it. Official submissions are separate, reviewed upstream PRs.

## Synchronisation

The manual Pull workflow uses [Pull Packager](https://github.com/arran4/pull-packager) once public and accessible. Edit `.pull-packaging.txtar` to list trusted producer repositories. The workflow stages files and uploads a candidate artifact, without committing or publishing. Review the candidate before enabling a permanent publishing pipeline. No changes to source repositories are needed until explicitly approved.

## Verification

Manual verification and package changes on main or PRs run the native validation workflow. The pull workflow stages and verifies candidates using a read-only token. WinGet validates the manifest directories. This does not register a WinGet source. Scheduled jobs are gated while private and until PULL_PACKAGER_ENABLED=true. No publication is enabled.
