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
`renderfarmtool_27.0102.985_foxrenderfarm_<os>_<arch>.zip` from
`https://cdl.foxrenderfarm.com/client/cli/download/foxrenderfarm/v27.0102.985/`, verifies it against that directory's `SHA256SUMS`,
and unpacks the binary plus `plugins/` and `skills/` into `vendor/`.
The `rft` bin shim then executes it.

| Env | Purpose |
|---|---|
| `RFT_VERSION` | override the release version (default: bundled CLI release) |
| `RFT_DOWNLOAD_BASE` | override the download path **on the official host** (https only; plain http, local file paths and third-party hosts are refused) |
| `RFT_SKIP_DOWNLOAD=1` | install the wrapper only (offline / CI; place the binary yourself) |
| `RFT_FORCE_DOWNLOAD=1` | re-download even if the same version is already installed |
| `RFT_STATS=1` | opt in to the install-statistics ping (off by default; sends a random install ID, never a MAC address) |

Published platforms for this version: win32-x64, darwin-x64, darwin-arm64, linux-x64.

Upgrade with `npm i -g @foxrenderfarm/rft@latest` (or `npx @foxrenderfarm/rft@latest`).
`rft update apply` replaces the installed binary in place and bypasses npm's
bookkeeping; prefer npm for upgrades.

## Links

- Download root: https://cdl.foxrenderfarm.com/client/cli/download
- Product site: https://www.foxrenderfarm.com
