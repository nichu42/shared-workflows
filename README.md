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

> History note: tags `v2`–`v5` were created during the initial bring-up of
> `deploy-bunny.yml` but never shipped anywhere (they encoded debugging states).
> They were deleted and history was collapsed into the single `v1` tag. The
> versioning policy above applies from `v1` onward — future changes cut `v2`, etc.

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

> ⚠️ **Critical: the mapping values must be `${{ secrets.NAME }}` expressions.**
> Writing the bare secret name (`S3_ENDPOINT: MY_SECRET`) passes the *literal
> string* `MY_SECRET` as the value — not the secret's contents. The resulting
> rclone config then contains `endpoint = MY_SECRET`, and every sync fails with
> confusing DNS errors (`server misbehaving`, `no such host`, TLS mismatch).
> Always use the expression form:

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
      S3_ENDPOINT: ${{ secrets.S3_ENDPOINT }}
      S3_ACCESS_KEY: ${{ secrets.S3_ACCESS_KEY }}
      S3_SECRET_KEY: ${{ secrets.S3_SECRET_KEY }}
      S3_BUCKET: ${{ secrets.S3_BUCKET }}
      BUNNY_API_KEY: ${{ secrets.BUNNY_API_KEY }}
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
      S3_ENDPOINT: ${{ secrets.HOMEPAGE_S3_ENDPOINT }}
      S3_ACCESS_KEY: ${{ secrets.HOMEPAGE_S3_ACCESS_KEY }}
      S3_SECRET_KEY: ${{ secrets.HOMEPAGE_S3_SECRET_KEY }}
      S3_BUCKET: ${{ secrets.HOMEPAGE_S3_BUCKET }}
      BUNNY_API_KEY: ${{ secrets.HOMEPAGE_BUNNY_API_KEY }}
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
      S3_ENDPOINT: ${{ secrets.ZONE_A_ENDPOINT }}
      S3_ACCESS_KEY: ${{ secrets.ZONE_A_ACCESS_KEY }}
      S3_SECRET_KEY: ${{ secrets.ZONE_A_SECRET_KEY }}
      S3_BUCKET: ${{ secrets.ZONE_A_BUCKET }}
      BUNNY_API_KEY: ${{ secrets.ZONE_A_API_KEY }}
  deploy-b:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v1
    with: { source_dir: b, cdn_domain: b.example.com }
    secrets:
      S3_ENDPOINT: ${{ secrets.ZONE_B_ENDPOINT }}
      S3_ACCESS_KEY: ${{ secrets.ZONE_B_ACCESS_KEY }}
      S3_SECRET_KEY: ${{ secrets.ZONE_B_SECRET_KEY }}
      S3_BUCKET: ${{ secrets.ZONE_B_BUCKET }}
      BUNNY_API_KEY: ${{ secrets.ZONE_B_API_KEY }}
```

### Prerequisites on Bunny

- The target Storage Zone must be **S3-enabled** (Bunny console → Storage Zones →
  the zone → enable S3). Until then the S3 credentials will not work.
- Configure `S3_ENDPOINT` / `S3_ACCESS_KEY` / `S3_SECRET_KEY` / `S3_BUCKET` as
  repo secrets. `S3_ENDPOINT` is written verbatim into the rclone config, so store
  it exactly as the storage host (with `https://`, no trailing slash).

### Debugging

- A sync failure ending in `dial tcp: lookup <host> on 127.0.0.53:53: server
  misbehaving` (or `no such host`, or a TLS cert mismatch) is most likely a
  **misconfigured `S3_ENDPOINT` secret** — typically the bare secret *name*
  passed instead of `${{ secrets.NAME }}`, or a scheme-less/typo'd endpoint.
  Verify by checking what hostname rclone actually resolves; if it looks like a
  secret name (e.g. `HOMEPAGE_BUNNY_S3_ENDPOINT`), the mapping is missing the
  expression wrapper.
- Secrets cannot be read back after entry; verify an endpoint secret by its exact
  stored string, not by guesswork.

## `release-extension.yml` — Web extension release pipeline

Handles building and signing a cross-browser extension (Firefox via AMO,
Chrome via the Web Store) and attaches artifacts to the triggering GitHub release.
See the workflow file for details.
