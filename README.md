# MeshCentral PR test images

Unofficial Docker images for testing my open pull requests on
[Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral) without building anything locally.

Each image is the **latest upstream `master` with the PR merged on top**: no other PRs.
Built for `linux/amd64` and `linux/arm64` with the upstream Dockerfile (full Alpine variant).

| Tag | Contents |
|---|---|
| `ghcr.io/samschultzponsys/meshcentral:pr-<number>` | upstream master + that one PR |
| `ghcr.io/samschultzponsys/meshcentral:my-prs` | upstream master + all my open PRs combined |
| `…:pr-<number>-<YYYYMMDD-HHMM>` | a specific build that never changes |

```bash
docker pull ghcr.io/samschultzponsys/meshcentral:pr-8299
```

or in `compose.yaml`, replace the image line with `image: ghcr.io/samschultzponsys/meshcentral:pr-8299`.

**Please test on a copy, not production.** Back up your `meshcentral-data` folder first; these are
not official releases.

Images rebuild automatically (checked hourly) when upstream master or the PR gets new commits.
Fixed build tags are kept for 30 days; all tags of merged/closed PRs are removed (cleanup runs daily).
To build right away: Actions → *PR test images* → *Run workflow*.
See [the workflow](.github/workflows/pr-test-images.yml) for exactly how they are built.

## When PRs overlap (`my-prs`)

Some PRs change the same lines as each other. Upstream sees each PR on its own, so that only matters
once one of them is merged, but `my-prs` stacks them all. The places where they overlap were resolved
by hand once (keeping both changes) and saved in [`rerere/`](rerere); git re-applies a saved
resolution automatically whenever it meets exactly the same overlap again. A resolution is only used
if no conflict markers are left and every changed `.js`/`.json` file still parses.

If a PR later changes the overlapping lines, its saved resolution no longer fits: that PR is then left
out of `my-prs` with a warning in the run summary (its own `pr-<number>` image is unaffected) until the
overlap is resolved again and the new files in `.git/rr-cache` are copied into `rerere/`.

## Turning the features on (`config.json`)

Most of the PRs work as soon as you switch images. A few are off by default and need a setting.
These go in your existing `config.json`. The `domains` settings belong in each domain you use;
`""` is the default domain.

```json
{
  "settings": {
    "webConfigEditor": true
  },
  "domains": {
    "": {
      "remotePrinting": true,
      "activeSessionsPanel": { "enabled": true, "defaultScope": "own", "allowAllScope": "fulladmin" },
      "keepRemoteSessions": { "allow": "fulladmin", "sessions": [ "desktop", "terminal", "files" ], "max": 4 },
      "autoTags": { "rules": [ { "tag": "Server", "if": { "field": "osdesc", "contains": "Server" } } ] }
    }
  }
}
```

| PR | Feature | Setting |
|---|---|---|
| #8296 | Remote printing | **Off by default.** `"remotePrinting": true` (domain), then turn it on in the remote desktop settings |
| #8297 | Files tab sort order | none |
| #8298 | Device search ignores accents and punctuation | none |
| #8299 | File Commander | none; optional `"fileCommander": { "startPath": "%USERPROFILE%", "locations": [ … ] }` (domain) |
| #8300 | Drag and drop upload onto the remote desktop | none |
| #8301 | Remote Download | none |
| #8353 | Mass Deploy | none |
| #8354 | Active Sessions panel, keep sessions while switching devices | **Off by default.** `"activeSessionsPanel"` and `"keepRemoteSessions"` (domain); `allow`/`allowAllScope` take `"fulladmin"`, `"manageusers"`, `"everyone"` or a list of `"user//name"` / `"ugrp//id"` |
| #8355 | Automatic device tags | add `"autoTags"` (domain) to start; rules, colors and templates can then also be set per device group and device in the web UI. Full example in `sample-config-advanced.json` |
| #8357 | Software tab (installed apps, Windows updates, MSI/packages) | on by default; `"softwareManagement": false` (domain) turns installs off |
| #8389 | My Files: user group and shared folders, background transfers | on by default; `"sharedFiles": false` / `"userGroupFiles": false` to turn off, `"sharedFilesWrite"`, `"sharedFilesQuota"`, `"userGroupQuota"` to tune (domain) |
| #8434 | Web config editor (My Server tab) | **Off by default.** `"webConfigEditor": true` (settings); full administrators only |
| #8436 | Sanitized config download/copy and encrypted backup | none; it is in the server configuration viewer (My Server tab) |

Restart the container after changing `config.json`. Every setting is also described in
`meshcentral-config-schema.json` inside the image, which the web config editor (#8434) uses.
