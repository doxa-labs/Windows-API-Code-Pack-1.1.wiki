# FAQ

**Does it run on Linux or macOS?**
No. Every package calls Windows APIs. Use the packages only in Windows apps or behind an `OperatingSystem.IsWindows()` check.

**NuGet says the package is not compatible with `net10.0`.**
Target `net10.0-windows` instead of `net10.0`. See [Getting Started](Getting-Started).

**Does it work with WPF and WinForms?**
Yes, with both. Some members have WPF overloads (`System.Windows.Window`, `BitmapSource`) and WinForms ones (`IntPtr` handles, `Bitmap`).

**Does it work in a console app?**
Yes. For dialogs, mark `Main` with `[STAThread]`.

**Is this an official Microsoft package?**
No. It is a community fork of the Windows API Code Pack that Microsoft published in 2009 and 2010. It is not affiliated with or endorsed by Microsoft.

**What is the license?**
The original Microsoft Windows API Code Pack license, in the [LICENSE](https://github.com/doxa-labs/Windows-API-Code-Pack-1.1/blob/master/LICENSE) file and inside each package. It lets you use, change and distribute the code in programs that run on Windows.

**Why "Windows10" in the package names?**
The fork started when Windows 10 was current, and NuGet package names cannot change. The packages work on Windows 10 and Windows 11.

**Where are the older Code Pack features, such as DirectX?**
The DirectX wrappers were never part of these packages. The `source/Samples/DirectX` folder in the repository is kept for reference only.

**How do I report a bug?**
Open an [issue](https://github.com/doxa-labs/Windows-API-Code-Pack-1.1/issues) with a short code sample, what you expected, what happened, and your .NET and Windows versions.
