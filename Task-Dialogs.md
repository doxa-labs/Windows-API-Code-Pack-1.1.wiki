# Task Dialogs

Package: `Microsoft-Windows10-APICodePack-Core` · Namespace: `Microsoft.WindowsAPICodePack.Dialogs`

A task dialog is the modern Windows message box: a title, a main instruction, text, buttons, an icon and optional extras.

## One line

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

TaskDialog.Show("The report is ready.", "Export finished", "My app");
```

## Ask a question

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

using (var dialog = new TaskDialog())
{
    dialog.Caption = "My app";
    dialog.InstructionText = "Delete 3 files?";
    dialog.Text = "You cannot undo this.";
    dialog.Icon = TaskDialogStandardIcon.Warning;
    dialog.StandardButtons = TaskDialogStandardButtons.Yes | TaskDialogStandardButtons.No;
    dialog.DefaultButton = TaskDialogDefaultButton.No;

    if (dialog.Show() == TaskDialogResult.Yes)
    {
        // delete
    }
}
```

`DefaultButton` works again in 2.0.0 (it was ignored in 1.x).

## Command links

Command links are big buttons with a second line of text.

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

using (var dialog = new TaskDialog())
{
    dialog.Caption = "My app";
    dialog.InstructionText = "The file already exists";

    var replace = new TaskDialogCommandLink("replace", "Replace the file", "The old file is lost.");
    replace.Click += (s, e) => dialog.Close(TaskDialogResult.CustomButtonClicked);

    var keep = new TaskDialogCommandLink("keep", "Keep both files", "The new file gets a number.");
    keep.Click += (s, e) => dialog.Close(TaskDialogResult.Ok);

    dialog.Controls.Add(replace);
    dialog.Controls.Add(keep);
    dialog.Show();
}
```

## Progress bar

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

using (var dialog = new TaskDialog())
{
    dialog.Caption = "My app";
    dialog.InstructionText = "Copying files";
    dialog.StandardButtons = TaskDialogStandardButtons.Cancel;
    dialog.ProgressBar = new TaskDialogProgressBar(0, 100, 0);

    dialog.Tick += (s, e) =>
    {
        // Tick fires about every 200 ms while the dialog is open
        if (dialog.ProgressBar.Value < 100)
        {
            dialog.ProgressBar.Value += 5;
        }
    };

    dialog.Show();
}
```

For an endless bar, set `dialog.ProgressBar.State = TaskDialogProgressBarState.Marquee`.

## Details and footer

```csharp
using Microsoft.WindowsAPICodePack.Dialogs;

using (var dialog = new TaskDialog())
{
    dialog.Caption = "My app";
    dialog.InstructionText = "The upload failed";
    dialog.Text = "Check your connection and try again.";
    dialog.DetailsExpandedText = "HTTP 503 from https://example.com/upload";
    dialog.DetailsCollapsedLabel = "Show details";
    dialog.DetailsExpandedLabel = "Hide details";
    dialog.FooterText = "See <a href=\"https://example.com/help\">help</a>";
    dialog.FooterIcon = TaskDialogStandardIcon.Information;
    dialog.HyperlinksEnabled = true;
    dialog.HyperlinkClick += (s, e) => System.Diagnostics.Process.Start(new System.Diagnostics.ProcessStartInfo(e.LinkText) { UseShellExecute = true });
    dialog.Show();
}
```

## Owner window

Set `OwnerWindowHandle` to your window's handle so that the dialog opens on top of it and blocks it. In WinForms use `form.Handle`. In WPF use `new WindowInteropHelper(window).Handle`.
