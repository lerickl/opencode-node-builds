# OpenCode Node builds for Windows x64

Unofficial [OpenCode](https://opencode.ai) builds for **Windows x64** that run on older CPUs without **SSE4.2**.

The official OpenCode v2 binaries are built with Bun. Bun requires SSE4.2 (and POPCNT) on x64, so it exits on CPUs such as the Intel Core 2 Duo with:

```text
this CPU is missing SSE4.2 support, which Bun requires.
```

These builds use **Node.js SEA** (Single Executable Application) instead, so the Bun CPU check never runs.

## Download

| Version | Windows x64 | Size | SHA-256 |
| --- | --- | ---: | --- |
| **v2.4.5** | [opencode-node-win-x64-2.4.5.zip](https://github.com/lerickl/opencode-node-builds/releases/download/v2.4.5/opencode-node-win-x64-2.4.5.zip) | 80.9 MiB | `333f6453d2a3b79018f8da778e778a387215223cc98fe110413f2e5e1cd0b047` |

More versions: [Releases](https://github.com/lerickl/opencode-node-builds/releases).

## Quick start

1. Download and extract the ZIP, for example to `C:\opencode`.
2. Run:

   ```bat
   C:\opencode\cli-node-windows-x64\OpenCode.bat
   ```

3. Check the version:

   ```bat
   OpenCode.bat --version
   ```

   It should print `opencode2-node v2.4.5`.

Keep `OpenCode.bat`, `bin\opencode2-node.exe`, and `bin\photon_rs_bg.wasm` together.

## Requirements

- Windows x64.
- No Node.js installation needed; the runtime is embedded in the executable.
- About 200 MB of free disk space.
- 4 GB of RAM recommended.

## Build details

- **Source:** [anomalyco/opencode](https://github.com/anomalyco/opencode) tag [`v2.4.5`](https://github.com/anomalyco/opencode/releases/tag/v2.4.5) (commit `891bb1b`).
- **Build script:** `packages/cli/script/build-node.ts` (Node 26.4.0 SEA).
- **Runner:** GitHub Actions, Windows Server 2025.
- **Workflow:** [`.github/workflows/build-node.yml`](.github/workflows/build-node.yml).

The workflow builds the Node SEA executable. The release ZIP also includes the launcher, the Photon WASM file, this quick-start text, and the license.

## Verification

The release includes `SHA256SUMS.txt`. On Windows PowerShell:

```powershell
Get-FileHash .\opencode-node-win-x64-2.4.5.zip -Algorithm SHA256
```

Expected ZIP hash:

```text
333f6453d2a3b79018f8da778e778a387215223cc98fe110413f2e5e1cd0b047
```

Executable hash (`cli-node-windows-x64/bin/opencode2-node.exe`):

```text
9804b88d6e2ffd6029447d2761965505c604f45204815001e510123e3ae687d3
```

## License and disclaimer

OpenCode is MIT licensed. See [LICENSE](LICENSE).

This repository is **unofficial** and is not affiliated with or endorsed by the OpenCode project. The builds are provided as-is, without warranty. If they do not start on your machine, open an issue with your CPU model, Windows version, and the full error text.

---

**Español:** descarga el ZIP del release, extráelo y ejecuta `cli-node-windows-x64\OpenCode.bat`. No hace falta instalar Node.
