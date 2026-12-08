# Shell Extensions

Package: `Microsoft-Windows10-APICodePack-ShellExtensions` · Namespace: `Microsoft.WindowsAPICodePack.ShellExtensions`

Write Explorer extensions in .NET: a preview handler fills the Preview pane, a thumbnail provider draws the file's thumbnail.

> Shell extensions are COM servers that Explorer loads. Build them for .NET Framework (`net48`): Explorer can host .NET Framework COM servers directly. .NET 8 and .NET 10 COM hosting needs extra setup (a COM host and a registration step) that this guide does not cover.

## Preview handler (WinForms)

```csharp
using System.IO;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using Microsoft.WindowsAPICodePack.ShellExtensions;

[ComVisible(true)]
[ClassInterface(ClassInterfaceType.None)]
[ProgId("MyApp.LogPreviewer")]
[Guid("3C6A1D2E-8F4B-4E7A-9B21-6D5E4F3A2B10")]          // make your own GUID
[PreviewHandler("MyApp log previewer", ".log", "{9A7E2C41-5B3D-4F68-A1E0-2C4D6B8F0E13}")]
public class LogPreviewHandler : WinFormsPreviewHandler, IPreviewFromFile
{
    private readonly TextBox text = new TextBox
    {
        Multiline = true, ReadOnly = true, ScrollBars = ScrollBars.Both, Dock = DockStyle.Fill
    };

    public LogPreviewHandler()
    {
        Control = new UserControl();   // the handler shows this control in the Preview pane
        Control.Controls.Add(text);
    }

    public void Load(FileInfo info)
    {
        text.Text = File.ReadAllText(info.FullName);
    }
}
```

The last argument of `PreviewHandler` is the AppID: another GUID of your own.

## Thumbnail provider

```csharp
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using Microsoft.WindowsAPICodePack.ShellExtensions;

[ComVisible(true)]
[ClassInterface(ClassInterfaceType.None)]
[ProgId("MyApp.LogThumbnailer")]
[Guid("7B1E5D3C-2A4F-4C8E-B6D9-0F1E2D3C4B5A")]
[ThumbnailProvider("MyApp log thumbnailer", ".log")]
public class LogThumbnailProvider : ThumbnailProvider, IThumbnailFromStream
{
    public Bitmap ConstructBitmap(Stream stream, int sideSize)
    {
        var bitmap = new Bitmap(sideSize, sideSize);
        using (var g = Graphics.FromImage(bitmap))
        {
            g.Clear(Color.White);
            g.DrawString("LOG", SystemFonts.CaptionFont, Brushes.Black, 4, 4);
        }
        return bitmap;
    }
}
```

## Register

Build the class library, then register it with the .NET Framework `RegAsm` from an elevated prompt:

```
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe /codebase MyApp.ShellExtensions.dll
```

`/u` removes it again. Restart Explorer to see the change. The repository's [HandlerSamples](https://github.com/doxa-labs/Windows-API-Code-Pack-1.1/tree/master/source/Samples/HandlerSamples) has full WPF and WinForms examples.
