# ZeroPart Scoop Bucket

Official Windows [Scoop](https://scoop.sh) bucket for **ZeroPart Free** — Local-First AI-Native Parametric B-Rep CAD (SMLib 1.0.2) driven via local MCP with 0% AI token markup.

## Quick Start

Add the ZeroPart bucket and install ZeroPart Free:

```powershell
scoop bucket add zeropart https://github.com/zeropartcad/scoop-bucket
scoop install zeropart/zeropart-free
```

To update to the latest release:

```powershell
scoop update zeropart-free
```

To uninstall:

```powershell
scoop uninstall zeropart-free
```

## Instant Local MCP Setup (`xl-mcp.exe`)

Installing `zeropart-free` via Scoop automatically shims `xl-mcp.exe` onto your `PATH` (alongside a Start Menu shortcut for the `ZeroPart Free` desktop application).

Because `xl-mcp.exe` is immediately available on `PATH`, you can connect ZeroPart directly to your preferred AI coding agent — including **Claude Code**, **Codex**, **Gemini CLI**, and **OpenCode** — without manually locating the binary or editing system environment variables.

Example MCP server entry:

```json
{
  "mcpServers": {
    "zeropart-cad": {
      "command": "xl-mcp.exe"
    }
  }
}
```

## Available Manifests

| Manifest | Version | Description |
| --- | --- | --- |
| [`zeropart-free`](bucket/zeropart-free.json) | `4.0.4` | ZeroPart Free — Local-first AI-native parametric B-Rep CAD (SMLib 1.0.2 + local MCP) |

## Links & Resources

- **Downloads:** [zeropart.dev/download](https://zeropart.dev/download)
- **Guides & MCP Setup:** [zeropart.dev/guides](https://zeropart.dev/guides)
- **MCP Tool Reference:** [zeropart.dev/tools](https://zeropart.dev/tools)
- **Benchmarks:** [zeropart.dev/benchmarks](https://zeropart.dev/benchmarks)
- **ZeroPart Free Releases:** [github.com/zeropartcad/zeropart-free](https://github.com/zeropartcad/zeropart-free)

## License

The manifests and scripts in this Scoop bucket are licensed under the [MIT License](LICENSE). ZeroPart Free itself is governed by the [ZeroPart Terms of Service](https://zeropart.dev/terms).
