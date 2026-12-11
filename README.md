# docker-dex-neon
Docker container embedding new templates into dex idp

## Releases

Images and releases follow the dex version in the `Dockerfile`'s `FROM` line.
Renovate bumps it and merges the PR once the build passes. The push to `main`
then publishes the image tagged `v<dex version>` to GHCR and Artifact Registry,
tags this repo with it and creates a GitHub Release. Nobody tags by hand.
