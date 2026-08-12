# Find Files with Everything

An Agent Skill that helps coding agents find Windows files quickly with the
[Everything Command-line Interface (ES)](https://github.com/voidtools/ES), while keeping search output and token use small.

The skill routes each search to the cheapest suitable tool:

- Exact known path: `Test-Path` or `Get-Item`
- Known project tree: `rg`
- Unknown location, cross-drive search, or indexed metadata: `es.exe`

## Requirements

- Windows
- [Everything](https://www.voidtools.com/) running with the required locations indexed
- [ES](https://github.com/voidtools/ES) available as `es.exe` on `PATH`

The skill has been tested locally with Codex, Windows PowerShell 5.1, and PowerShell 7. Other tools that support the open Agent Skills format may also load it.

## Install

Install globally with the open [`skills` CLI](https://github.com/vercel-labs/skills) and choose the supported agent or agents when prompted:

```powershell
npx skills add DerrickZeng33/find-files-with-everything --skill find-files-with-everything -g
```

Everything and ES are separate prerequisites and are not included in this repository.

## Privacy and safety

The repository contains no telemetry or result-storage component and bundles no credentials or executables. The skill performs read-only searches, directs agents away from ES options that change Everything state, and tells them not to export results unless asked.

## Disclaimer

This is an unofficial community project. It is not affiliated with or endorsed by voidtools. Everything and ES belong to their respective owners.

## License

This project is licensed under the [MIT License](LICENSE).
