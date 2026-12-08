# Shell Objects and Properties

Package: `Microsoft-Windows10-APICodePack-Shell` · Namespaces: `Microsoft.WindowsAPICodePack.Shell`, `Microsoft.WindowsAPICodePack.Shell.PropertySystem`

## Known folders

```csharp
using Microsoft.WindowsAPICodePack.Shell;

string downloads = KnownFolders.Downloads.Path;
string pictures = KnownFolders.Pictures.Path;

foreach (IKnownFolder folder in KnownFolders.All)
{
    Console.WriteLine($"{folder.CanonicalName}: {folder.Path}");
}
```

`KnownFolders` also returns folders that `Environment.SpecialFolder` does not have, such as `Downloads`.

## Read file properties

The same properties that Explorer shows in the Details pane.

```csharp
using Microsoft.WindowsAPICodePack.Shell;

using (var photo = ShellFile.FromFilePath(@"C:\Photos\holiday.jpg"))
{
    var system = photo.Properties.System;
    string camera = system.Photo.CameraModel.Value;
    DateTime? taken = system.Photo.DateTaken.Value;
    uint? width = system.Image.HorizontalSize.Value;
    ulong? size = system.Size.Value;
}
```

A property that the file does not have returns `null`.

## Write file properties

```csharp
using Microsoft.WindowsAPICodePack.Shell;
using Microsoft.WindowsAPICodePack.Shell.PropertySystem;

using (var file = ShellFile.FromFilePath(@"C:\Music\song.mp3"))
using (ShellPropertyWriter writer = file.Properties.GetPropertyWriter())
{
    writer.WriteProperty(file.Properties.System.Title, "My song");
    writer.WriteProperty(file.Properties.System.Keywords, new[] { "demo", "2026" });
}
```

The writer saves the changes when it is disposed. The file format must support the property.

## Thumbnails and icons

```csharp
using Microsoft.WindowsAPICodePack.Shell;

using (var file = ShellFile.FromFilePath(@"C:\Docs\plan.pdf"))
{
    System.Drawing.Bitmap large = file.Thumbnail.LargeBitmap;                       // WinForms
    System.Windows.Media.Imaging.BitmapSource source = file.Thumbnail.BitmapSource;  // WPF
}
```

## Libraries

```csharp
using Microsoft.WindowsAPICodePack.Shell;

using (var library = ShellLibrary.Load("Documents", true))
{
    foreach (ShellFileSystemFolder folder in library)
    {
        Console.WriteLine(folder.Path);
    }
}
```

To create your own library: `new ShellLibrary("Projects", true)` and then `library.Add(@"D:\Projects")`.
