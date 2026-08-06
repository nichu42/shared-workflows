# shared-workflows

Reusable GitHub Actions workflows shared across the `nichu42` projects. Fixes and
improvements are made here **once** and consumed by any project via `uses:`.

## Versioning

Reusable workflows are pinned by **git tag** (`@v1`, `@v2`, ...), never by `@main`.

- `@main` is for development only — it is not a stable contract and will change.
- A new tag is cut deliberately when a backward-compatible-or-intentional change
  ships. Consumers bump the ref at their own pace; different projects may run
  different versions simultaneously.
- **Never force-move an existing tag** once consumers depend on it. Prefer a new
  tag (`v2`, `v1.1`, ...) over silently rewriting what projects already run.

## `deploy-bunny.yml` — Deploy a static site to Bunny Storage

A generic "sync a directory to a Bunny Storage Zone and purge the CDN" workflow.
It is provider-agnostic at the *secret* level: consumers map their own secret
names onto the generic inputs below. It supports an optional pre-sync build step,
an optional `Cache-Control` upload header, and an incremental (git-diff) CDN purge
by default.

### Inputs (`with:`)

| Input | Type | Default | Description |
|---|---|---|---|
| `source_dir` | string | *(required)* | Directory to sync to Bunny Storage, relative to repo root. |
| `cdn_domain` | string | *(required)* | Pull zone domain to purge, e.g. `share.boxviewer.app`. |
| `build_command` | string | `""` | Optional shell command to run before syncing (e.g. a site build). Omit for plain static sites. |
| `cache_control` | string | `""` | Optional `Cache-Control` header applied to uploaded files. |
| `purge_list` | string | `""` | Optional fixed, space-separated list of files to purge **instead of** git-diffing. Use for sites whose generated output names differ from their Markdown sources. |

### Secrets (`secrets:`)

Generic names — consumers map their own repo secrets onto these:

| Name | Purpose |
|---|---|
| `S3_ENDPOINT` | Bunny S3-compatible endpoint URL |
| `S3_ACCESS_KEY` | Bunny Storage access key |
| `S3_SECRET_KEY` | Bunny Storage secret key |
| `S3_BUCKET` | Bunny Storage zone (bucket) name |
| `BUNNY_API_KEY` | Bunny API key used to purge the CDN |

> Do **not** hardcode consumer-specific secret names (`BUNNY_*`, `HOMEPAGE_*`)
> inside this workflow. Consumers map them. A repo deploying to multiple zones
> calls this workflow once per zone, each mapping its own secret set.

### Purge strategy

1. If no previous commit is available (force push or manual run) → purge **all**
   files under `source_dir`.
2. Else if `purge_list` is set → purge exactly those files.
3. Else → **git-diff** the files changed under `source_dir` and purge only those.

The purge step is `continue-on-error`, and skips entirely when `BUNNY_API_KEY` is
absent (the sync still succeeds; only caching is not refreshed).

### Minimal consumer (plain static site)

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  deploy:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v1
    with:
      source_dir: .
      cdn_domain: example.com
    secrets:
      S3_ENDPOINT: S3_ENDPOINT
      S3_ACCESS_KEY: S3_ACCESS_KEY
      S3_SECRET_KEY: S3_SECRET_KEY
      S3_BUCKET: S3_BUCKET
      BUNNY_API_KEY: BUNNY_API_KEY
```

### Consumer with a build step (site generated from Markdown)

```yaml
jobs:
  deploy:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v1
    with:
      source_dir: site/dist
      build_command: python scripts/build_site.py
      cdn_domain: example.com
      cache_control: no-cache
      purge_list: index.html about.html styles.css
    secrets:
      S3_ENDPOINT: HOMEPAGE_S3_ENDPOINT
      S3_ACCESS_KEY: HOMEPAGE_S3_ACCESS_KEY
      S3_SECRET_KEY: HOMEPAGE_S3_SECRET_KEY
      S3_BUCKET: HOMEPAGE_S3_BUCKET
      BUNNY_API_KEY: HOMEPAGE_BUNNY_API_KEY
```

### Multi-zone consumer (one repo, two storage zones)

A single repo can deploy to several Bunny Zones by calling the workflow once per
zone, each with its own `secrets:` mapping:

```yaml
jobs:
  deploy-a:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v1
    with: { source_dir: a, cdn_domain: a.example.com }
    secrets:
      S3_ENDPOINT: ZONE_A_ENDPOINT
      S3_ACCESS_KEY: ZONE_A_ACCESS_KEY
      S3_SECRET_KEY: ZONE_A_SECRET_KEY
      S3_BUCKET: ZONE_A_BUCKET
      BUNNY_API_KEY: ZONE_A_API_KEY
  deploy-b:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v1
    with: { source_dir: b, cdn_domain: b.example.com }
    secrets:
      S3_ENDPOINT: ZONE_B_ENDPOINT
      S3_ACCESS_KEY: ZONE_B_ACCESS_KEY
      S3_SECRET_KEY: ZONE_B_SECRET_KEY
      S3_BUCKET: ZONE_B_BUCKET
      BUNNY_API_KEY: ZONE_B_API_KEY
```

### Prerequisites on Bunny

- The target Storage Zone must be **S3-enabled** (Bunny console → Storage Zones →
  the zone → enable S3). Until then the S3 credentials will not work.
- Configure `S3_ENDPOINT` / `S3_ACCESS_KEY` / `S3_SECRET_KEY` / `S3_BUCKET` as
  repo secrets. `S3_ENDPOINT` is written verbatim into the rclone config, so store
  it exactly as the storage host (with `https://`, no trailing slash).

### Debugging

- A sync failure ending in `dial tcp: lookup <host> on 127.0.0.53:53: server
  misbehaving` is a **runner DNS glitch** (systemd-resolved SERVFAIL), not a secret
  problem — retry the run.
- Secrets cannot be read back after entry; verify an endpoint secret by its exact
  stored string, not by guesswork.

## `release-extension.yml` — Web extension release pipeline

Handles building and signing a cross-browser extension (Firefox via AMO,
Chrome via the Web Store) and attaches artifacts to the triggering GitHub release.
See the workflow file for details.
