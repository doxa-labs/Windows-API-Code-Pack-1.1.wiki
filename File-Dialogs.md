# File Dialogs

Package: `Microsoft-Windows10-APICodePack-Shell` · Namespace: `Microsoft.WindowsAPICodePack.Dialogs`

These are the Windows Vista and later file dialogs, with the address bar, search box and libraries.

## Pick a folder

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

var dialog = new CommonOpenFileDialog
{
    IsFolderPicker = true,
    Title = "Pick the backup folder",
    InitialDirectory = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments)
};

if (dialog.ShowDialog() == CommonFileDialogResult.Ok)
{
    string folder = dialog.FileName;
}
```

This is the most used part of the Code Pack: WinForms' `FolderBrowserDialog` showed the old tree view for many years.

## Open files with filters

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

var dialog = new CommonOpenFileDialog { Multiselect = true, EnsureFileExists = true };
dialog.Filters.Add(new CommonFileDialogFilter("Images", "*.png;*.jpg"));
dialog.Filters.Add(new CommonFileDialogFilter("All files", "*.*"));

if (dialog.ShowDialog() == CommonFileDialogResult.Ok)
{
    foreach (string path in dialog.FileNames)
    {
        Console.WriteLine(path);
    }
}
```

The extensions can be written as `"png"`, `".png"` or `"*.png"`. Since 2.0.0 all three give the same filter.

## Save a file

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

var dialog = new CommonSaveFileDialog
{
    DefaultFileName = "report",
    DefaultExtension = "csv",
    AlwaysAppendDefaultExtension = true
};
dialog.Filters.Add(new CommonFileDialogFilter("CSV file", "*.csv"));

if (dialog.ShowDialog() == CommonFileDialogResult.Ok)
{
    File.WriteAllText(dialog.FileName, "id,name");
}
```

## Owner window

`ShowDialog()` uses the active window as owner. To choose one, pass it: `dialog.ShowDialog(form.Handle)` or `dialog.ShowDialog(wpfWindow)`.
