# docker-dex-neon
Docker container embedding new templates into dex idp

## Releases

Images and releases follow the dex version in the `Dockerfile`'s `FROM` line.
Renovate bumps it and merges the PR once the build passes. The push to `main`
then publishes the image tagged `v<dex version>` to GHCR and Artifact Registry,
tags this repo with it and creates a GitHub Release.

Template-only changes don't change the dex version, so merging them moves the
`v<dex version>` image tag to the new build but doesn't cut a release. To
release one, tag the merged commit on `main` and push the tag:

```sh
git switch main && git pull --ff-only
git tag v2.46.1-neon      # first template release on dex v2.46.1
git push origin v2.46.1-neon
```

Later template releases on the same dex version add a number:
`v2.46.1-neon.2`, `v2.46.1-neon.3`. The build checks that the tag starts with
the `Dockerfile`'s dex version and is on `main`, then publishes the image
with the tag's name and creates its GitHub Release.
