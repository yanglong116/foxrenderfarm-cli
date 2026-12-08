# @foxrenderfarm/rft

Fox Renderfarm cloud rendering CLI + MCP server (rft), distributed through npm.

```bash
npx @foxrenderfarm/rft --version
npx @foxrenderfarm/rft auth login
npx @foxrenderfarm/rft daemon install --start
npx @foxrenderfarm/rft agent install --all --skills
```

## How it works

The package only contains the launcher. `postinstall` downloads
`renderfarmtool_26.1208.589_foxrenderfarm_<os>_<arch>.zip` from
`https://cdl.foxrenderfarm.com/client/cli/download/foxrenderfarm/v26.1208.589/`, verifies it against that directory's `SHA256SUMS`,
and unpacks the binary plus `plugins/` and `skills/` into `vendor/`.
The `rft` bin shim then executes it.

| Env | 作用 |
|---|---|
| `RFT_VERSION` | override the release version (default: package version) |
| `RFT_DOWNLOAD_BASE` | override the download root (intranet mirror / `file://` directory) |
| `RFT_SKIP_DOWNLOAD=1` | install the wrapper only (offline / CI) |
| `RFT_FORCE_DOWNLOAD=1` | re-download even if the same version is already installed |
| `RFT_STATS=0` | disable the install-statistics ping |

Published platforms for this version: win32-x64, darwin-x64, darwin-arm64, linux-x64.

Upgrade with `npm i -g @foxrenderfarm/rft@latest` (or `npx @foxrenderfarm/rft@latest`).
`rft update apply` replaces the installed binary in place and bypasses npm's
bookkeeping; prefer npm for upgrades.

## Links

- Download root: https://cdl.foxrenderfarm.com/client/cli/download
- Product site: https://www.foxrenderfarm.com
