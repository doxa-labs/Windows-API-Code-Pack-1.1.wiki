# Getting Started

## 1. Pick the package

| You want | Install |
| :-- | :-- |
| Task dialogs, power and battery, network status, restart and recovery | `Microsoft-Windows10-APICodePack-Core` |
| File dialogs, taskbar, known folders, file properties, thumbnails | `Microsoft-Windows10-APICodePack-Shell` |
| Preview handlers and thumbnail providers for Explorer | `Microsoft-Windows10-APICodePack-ShellExtensions` |
| Sensors | `Microsoft-Windows10-APICodePack-Sensors` |
| Language detection and transliteration | `Microsoft-Windows10-APICodePack-ExtendedLinguisticServices` |

Every package brings in Core. Shell is the one most apps need.

```
dotnet add package Microsoft-Windows10-APICodePack-Shell
```

## 2. Target Windows

The packages call Windows APIs. Your project must target Windows:

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
  <UseWindowsForms>true</UseWindowsForms>   <!-- or UseWPF -->
</PropertyGroup>
```

`net8.0-windows` and .NET Framework 4.6.2 to 4.8.1 work too. A plain `net10.0` target does not: NuGet reports that the package is not compatible.

## 3. Show the first dialog

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

TaskDialog.Show("The file was saved.", "Done", "My app");
```

Dialogs need an STA thread. WinForms and WPF apps already run on one. In a console app, put `[STAThread]` on `Main`.

## 4. Next steps

- [Task Dialogs](Task-Dialogs) for questions with buttons and progress
- [File Dialogs](File-Dialogs) for open, save and folder pickers
- [Taskbar](Taskbar) for progress on the taskbar button

The [samples folder](https://github.com/doxa-labs/Windows-API-Code-Pack-1.1/tree/master/source/Samples) in the repository has a demo app for each area.
