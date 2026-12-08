# Taskbar

Package: `Microsoft-Windows10-APICodePack-Shell` · Namespace: `Microsoft.WindowsAPICodePack.Taskbar`

## Progress on the taskbar button

```csharp
using Microsoft.WindowsAPICodePack.Taskbar;

var taskbar = TaskbarManager.Instance;
taskbar.SetProgressState(TaskbarProgressBarState.Normal);
taskbar.SetProgressValue(40, 100);

// red bar on an error, then clear it
taskbar.SetProgressState(TaskbarProgressBarState.Error);
taskbar.SetProgressState(TaskbarProgressBarState.NoProgress);
```

`Indeterminate` shows a moving bar. `Paused` shows a yellow bar.

The calls use the main window of the process. Call them after the window is shown, for example in `Form.Shown` or WPF's `Window.ContentRendered`. For another window, pass its handle: `SetProgressValue(40, 100, handle)`.

## Overlay icon

A small icon on the bottom right of the taskbar button, such as a status badge.

```csharp
using Microsoft.WindowsAPICodePack.Taskbar;

TaskbarManager.Instance.SetOverlayIcon(System.Drawing.SystemIcons.Warning, "Sync failed");
TaskbarManager.Instance.SetOverlayIcon(null, null);   // remove it
```

## Jump list

The menu that opens when you right-click the taskbar button.

```csharp
using Microsoft.WindowsAPICodePack.Taskbar;

string exe = System.Reflection.Assembly.GetEntryAssembly().Location;

var jumpList = JumpList.CreateJumpList();
jumpList.KnownCategoryToDisplay = JumpListKnownCategoryType.Recent;
jumpList.AddUserTasks(
    new JumpListLink(exe, "New document") { Arguments = "--new" },
    new JumpListSeparator(),
    new JumpListLink("notepad.exe", "Open Notepad"));
jumpList.Refresh();
```

Call `Refresh()` after a window is shown. Set `TaskbarManager.Instance.ApplicationId` before the first window opens if your app needs its own taskbar group.
