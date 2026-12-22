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


## `actions/auto-commit` — Commit generated files past branch protection

Same-job composite action for scheduled auto-updates on protected `main`.
Runs **in the caller's workspace** after your build steps (no artifact plumbing).

- Tries direct push with a GitHub App bypass token first → fully hands-off.
  The token is minted scoped explicitly (`permission-contents: write` for the
  current repo) and the push is retried 3× with backoff — a transient 403
  ("Permission denied" to the App bot) must not become a spurious PR.
- Falls back to a reusable PR (`auto-update/data-cache` by default) → needs human merge.
  A later successful direct push automatically closes a superseded fallback PR.
- No changes → exits 0, no commit, no PR.

```yaml
- uses: nichu42/shared-workflows/actions/auto-commit@v4
  with:
    paths: data.js config credits.html methodology.html privacy.html sitemap.xml
    commit-message: Auto-update model data and exchange rates [skip ci]
    base-branch: main
    update-branch: auto-update/data-cache
    pr-title: Auto-update model data and exchange rates
    pr-body: Automated data refresh.
    pr-label: auto-update
    app-id: ${{ vars.APP_ID }}
    app-private-key: ${{ secrets.APP_PRIVATE_KEY }}
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

Caller job needs `contents: write` + `pull-requests: write`, and the caller
checkout MUST use `persist-credentials: false`:
```yaml
- uses: actions/checkout@v4 # or your pinned version
  with:
    persist-credentials: false # REQUIRED: persisted GITHUB_TOKEN git credentials
      # take precedence over the App-token push URL, so the push would
      # authenticate as github-actions[bot] (no bypass) and fail with GH013
      # even with a valid App token + bypass entry (seen live on govalue).
```
One central GitHub App (Contents read/write) installed on every consumer repo,
plus `APP_ID` (variable) + `APP_PRIVATE_KEY` (secret) per repo, plus the App in
each repo's bypass list. Without the App it still works via PR fallback.

Versioning follows the tag policy above: consumers pin `@v4` (or later), never `@main`.

### Adopting it in a new project (one-time per repo)

Central App: **`nichu42-auto-update`** (App ID **`6167313`**).
Private key file `nichu42-auto-update.2026-12-11.private-key.pem` lives in the
password manager — never commit it, never paste it into docs or logs.

1. **Install the App on the repo.** GitHub App settings → Install →
   select the repo (Contents read/write is already granted on the App).
   Installing does not grant anything else — it just lets this repo mint tokens.

2. **Set the repo variable + secret** (same values everywhere):
```bash
gh variable set APP_ID --repo OWNER/REPO --body "6167313"
gh secret set APP_PRIVATE_KEY --repo OWNER/REPO < /path/to/nichu42-auto-update.2026-12-11.private-key.pem
```

3. **Put the App in the bypass list** (protection stays for humans):
   `Settings → Rules → Rulesets` → branch ruleset for `main`
   (PR required, 1 approval, dismiss stale, conversation resolution) →
   `Bypass list → Add bypass → nichu42-auto-update → Always allow → Save`.
   If a legacy classic branch protection still exists and blocks the App,
   remove it — when both overlap, the stricter rule wins.

4. **Call it after your build steps.** Caller job needs
   `contents: write` + `pull-requests: write`:
```yaml
- uses: nichu42/shared-workflows/actions/auto-commit@v4
  with:
    paths: data.js data.json methodology.html
    commit-message: Auto-update data [skip ci]
    app-id: ${{ vars.APP_ID }}
    app-private-key: ${{ secrets.APP_PRIVATE_KEY }}
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

5. **Verify.** `Actions → your update workflow → Run workflow`.
   Success with `pushed-direct=true` = direct push landed, no merge needed.
   If the App is missing/misconfigured you get the `auto-update/data-cache`
   PR fallback instead — merge it manually and re-check steps 1–3.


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

Generic names — consumers map their own repo secrets onto these. Bunny's S3
model has **no separate access key**: the storage zone name doubles as the S3
access key ID *and* the bucket, so the inputs mirror the Bunny dashboard:

| Name | Bunny dashboard field |
|---|---|
| `S3_ENDPOINT` | S3 Region Endpoint URL |
| `S3_ZONE` | Storage Zone Name / Bucket (used as access key **and** bucket) |
| `S3_PASSWORD` | Secret Access Password |
| `BUNNY_API_KEY` | global API key used to purge the CDN |
| `BUNNY_PULL_ZONE_ID` | *(optional)* pull zone ID — enables whole-zone purge when >50 files changed |

> Do **not** hardcode consumer-specific secret names (`BUNNY_*`, `HOMEPAGE_*`)
> inside this workflow. Consumers map them. A repo deploying to multiple zones
> calls this workflow once per zone, each mapping its own secret set.

> ⚠️ **Critical: the mapping values must be `${{ secrets.NAME }}` expressions.**
> Writing the bare secret name (`S3_ZONE: MY_SECRET`) passes the *literal
> string* `MY_SECRET` as the value — not the secret's contents. The resulting
> rclone config then contains `endpoint = MY_SECRET`, and every sync fails with
> confusing DNS errors (`server misbehaving`, `no such host`, TLS mismatch).
> Always use the expression form:

### Purge strategy

1. If no previous commit is available (force push or manual run) → purge **all**
   files under `source_dir`.
2. Else if `purge_list` is set → purge exactly those files.
3. Else → **git-diff** the files changed under `source_dir` and purge only those.
4. If the resulting list exceeds **50 URLs** (Bunny's per-request cap):
   - with `BUNNY_PULL_ZONE_ID` secret → single `POST /pullzone/{id}/purgeCache` purging the whole zone;
   - without it → fall back to purging all source files in ≤50-URL batches.

The purge step is `continue-on-error`, and skips entirely when `BUNNY_API_KEY` is
absent (the sync still succeeds; only caching is not refreshed).

### File filtering

Hidden files and directories (anything starting with `.`, e.g. `.git/`, `.github/`,
`.env`) are **excluded** from sync and purge, with one exception: `.well-known/`
is always included (needed for Android App Links / security.txt).

### Minimal consumer (plain static site)

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  deploy:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v3
    with:
      source_dir: .
      cdn_domain: example.com
    secrets:
      S3_ENDPOINT: ${{ secrets.S3_ENDPOINT }}
      S3_ZONE: ${{ secrets.S3_ZONE }}
      S3_PASSWORD: ${{ secrets.S3_PASSWORD }}
      BUNNY_API_KEY: ${{ secrets.BUNNY_API_KEY }}
      BUNNY_PULL_ZONE_ID: ${{ secrets.BUNNY_PULL_ZONE_ID }}
```

### Consumer with a build step (site generated from Markdown)

```yaml
jobs:
  deploy:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v3
    with:
      source_dir: site/dist
      build_command: python scripts/build_site.py
      cdn_domain: example.com
      cache_control: no-cache
      purge_list: index.html about.html styles.css
    secrets:
      S3_ENDPOINT: ${{ secrets.HOMEPAGE_S3_ENDPOINT }}
      S3_ZONE: ${{ secrets.HOMEPAGE_S3_ZONE }}
      S3_PASSWORD: ${{ secrets.HOMEPAGE_S3_PASSWORD }}
      BUNNY_API_KEY: ${{ secrets.HOMEPAGE_BUNNY_API_KEY }}
```

### Multi-zone consumer (one repo, two storage zones)

A single repo can deploy to several Bunny Zones by calling the workflow once per
zone, each with its own `secrets:` mapping:

```yaml
jobs:
  deploy-a:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v3
    with: { source_dir: a, cdn_domain: a.example.com }
    secrets:
      S3_ENDPOINT: ${{ secrets.ZONE_A_ENDPOINT }}
      S3_ZONE: ${{ secrets.ZONE_A }}
      S3_PASSWORD: ${{ secrets.ZONE_A_PASSWORD }}
      BUNNY_API_KEY: ${{ secrets.ZONE_A_API_KEY }}
  deploy-b:
    uses: nichu42/shared-workflows/.github/workflows/deploy-bunny.yml@v3
    with: { source_dir: b, cdn_domain: b.example.com }
    secrets:
      S3_ENDPOINT: ${{ secrets.ZONE_B_ENDPOINT }}
      S3_ZONE: ${{ secrets.ZONE_B }}
      S3_PASSWORD: ${{ secrets.ZONE_B_PASSWORD }}
      BUNNY_API_KEY: ${{ secrets.ZONE_B_API_KEY }}
```

### Prerequisites on Bunny

- The target Storage Zone must be **S3-enabled** (Bunny console → Storage Zones →
  the zone → enable S3). Until then the S3 credentials will not work.
- Configure `S3_ENDPOINT` / `S3_ZONE` / `S3_PASSWORD` as repo secrets. `S3_ENDPOINT` is written verbatim into the rclone config, so store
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
