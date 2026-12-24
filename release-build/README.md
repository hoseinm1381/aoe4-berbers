# Berbers 0.9.12

Refresh the catalog flag to match the in-game artwork. Keep the existing Dominion fix and gameplay unchanged.

## Release on merge

Merging this change into the upstream main branch triggers **Release Berbers 0.9.12**.
The workflow downloads the exact 0.9.11 release, verifies its ZIP and archive,
builds the package with the new lossless flag and checks its SHA-256 against the reviewed build.
It publishes berbers-v0.9.12 in this repository, verifies the GitHub asset and then updates
garrison-publish.json. It preserves the selection tags and refuses a superseded version
or a conflicting asset. The catalog checks opted-in updates every 30 minutes.

Actions must be enabled and the job needs permission to write repository contents.
The workflow only runs for this release script on main or by manual dispatch.
If a run is interrupted, check the Actions log and retry it on main. A matching
release can be reused without uploading a second ZIP. Do not replace release assets.

## Local build

Use Python 3.13.3 on Windows with the published 0.9.11 ZIP.
Run this from the repository root in a fresh output directory.

    python release-build/catalog.py berbers-0.9.11.zip --out dist

Expected SHA-256 for berbers-0.9.12.zip

    b15f8da791f5197f722324adbbedad9f8c384d07ed15cdd39f4333c04b0f32ba

The local build stops after validation. The publisher script is restricted to the upstream workflow.
