# Key validation templates

Use these only after the project findings are fixed and the problem remains. They run Syncfusion's own validators,
never print the key, and read it from `syncfusion-license.txt` in the current folder (.NET) or `SYNCFUSION_LICENSE` (Windows script). The user runs them and shares
only the result lines.

| Project | Template | Platforms to pass |
|---|---|---|
| Any .NET project (needs the .NET 8 SDK) | `dotnet/` → from a temp folder holding `syncfusion-license.txt`: `dotnet run --project <path>/dotnet -p:SyncfusionVersion=<installed> -- <platforms>` | `keyCheck.dotnet.platforms` from `sf-license-doctor.mjs --json` |
| Windows machines and CI agents | `windows/Validate-Key.ps1` (wraps `LicenseKeyValidatorConsole.exe`) | Same list |
| Web (npm) | the project's `syncfusion-license.js activate`, run from an empty temporary folder with a copy of `syncfusion-license.txt` (or `SYNCFUSION_LICENSE` set) | — (reports a wrong version or an invalid key) |

Platform names depend on the version: v34.1.29+ use `UIComponent` plus SDK/file-format names; v31–v33 use UI platform
names (WPF, Blazor…) plus PDF/Word/Excel/PowerPoint/PDFViewer/WordEditor/SpreadsheetEditor; v30 and earlier use platform
names plus `FileFormats`. A customer who licensed a standalone UI SDK (GridSDK, ChartSDK…) passes that name instead of
`UIComponent`.

The .NET template selects the matching `ValidateLicense` overload from `SyncfusionVersion`:

- Before v34.1.29, validate one platform with `ValidateLicense(platform, out message)` (or the scalar overload without `out`).
- From v34.1.29 onward, use the array overload: `ValidateLicense(new[] { platform }, out message)`.

Do not use the array overload with older licensing packages. For example, Syncfusion.Licensing 32.1.19 exposes scalar overloads, not an array overload.
