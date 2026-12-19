[Home](Home) / Arguments

For yt-dlp options such as `-f` and `-o`, see [Use Configuration](Use-Configuration).

## Startup

| Argument | `yt-dlp-gui.exe` | `yt-dlp-host.exe` |
| --- | --- | --- |
| None | Desktop app | Registration menu |
| `--mcp` | [MCP server](MCP) | [MCP server](MCP) |
| `--startup-diagnostics` | Desktop app + startup log | Unsupported |

Use `--mcp` alone. The AI client starts the server over `stdio`.

## Startup diagnostics

```powershell
.\yt-dlp-gui.exe --startup-diagnostics
```

Log → `logs/startup-diagnostics.log` under the active [cache folder](Files-and-Cache#cache).

Default → `./cache/logs/startup-diagnostics.log`

Each diagnostic run replaces the previous log. Check paths and command-line arguments before sharing.

## Custom Edition

Desktop app only. Custom window title embedded in a new executable. App self-update disabled for Custom Edition.

> **Possible antivirus false positive**<br>
> In the developer's VirusTotal scans, typically 1–2 engines flagged the custom executable.
>
> Packing appends `edition.yaml` to a new copy of the executable. Some malware also appends data this way, which may trigger a false positive. The original file stays unchanged.

| Short | Long | Result |
| --- | --- | --- |
| `-p` | `--pack-edition` | Create Custom Edition from YAML |
| `-x` | `--export-edition` | Export embedded YAML |
| `-r` | `--restore-edition` | Create a copy without the embedded edition |

Save [edition.yaml](https://raw.githubusercontent.com/wiki/kannagi0303/yt-dlp-gui-v2/examples/edition.yaml) beside `yt-dlp-gui.exe` as UTF-8.

```yaml
edition:
  window_title: "My Downloads"
```

Run from the executable folder. Use a new output file name for each command. Existing files are never overwritten.

```powershell
.\yt-dlp-gui.exe -p edition.yaml custom.exe
.\custom.exe -x exported.yaml
.\custom.exe -r restored.exe
```

`custom.exe` shows **My Downloads** in the title bar. For [custom translations](Localization), use `custom.lang`.

Relative paths start in the executable folder. Run `-x` and `-r` on the custom executable.

> I’m open to more ways to customize your edition. I’ve thought about letting you set default values for individual settings, then lock or hide them, or both.
>
> What would you like to customize? Feel free to share your ideas in [Discussions](https://github.com/kannagi0303/yt-dlp-gui-v2/discussions).
