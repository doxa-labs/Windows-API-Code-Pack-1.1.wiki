# Upgrading to 2.x

2.0.0 has the same namespaces, types and members as 1.1.8. For most projects the upgrade is a version change.

## Target frameworks

| 1.1.8 | 2.0.0 |
| :-- | :-- |
| `net47`, `net472`, `net48` | `net462`, `net472`, `net48` |
| `netcoreapp3.1`, `net5.0-windows`, `net6.0-windows` | `net8.0-windows`, `net10.0-windows` |

- .NET Framework 4.6.2 and later: works, now from 4.6.2 instead of 4.7.
- .NET 8, .NET 9, .NET 10: works.
- .NET Core 3.1, .NET 5, .NET 6, .NET 7: not supported. Microsoft ended their support. Stay on 1.1.8 until you move to .NET 8.

## Behavior changes

- `TaskDialog.DefaultButton` is now honored. In 1.x the first button was always the default.
- `CommonFileDialogFilter` now removes the leading dot: `".txt"` and `"txt"` give the same filter. In 1.x `".txt"` gave `*..txt` and matched nothing.

## Assembly version

The assemblies are strong-named with version 2.0.0.0. SDK-style .NET Framework projects create the binding redirects for you. An old-style project with `packages.config` may need a redirect in `app.config`:

```xml
<dependentAssembly>
  <assemblyIdentity name="Microsoft.WindowsAPICodePack" publicKeyToken="..." culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-2.0.0.0" newVersion="2.0.0.0" />
</dependentAssembly>
```

Copy `publicKeyToken` from the warning that Visual Studio shows, or from `sn -T Microsoft.WindowsAPICodePack.dll`.

## Coming from other packages

| You use | Do this |
| :-- | :-- |
| `Microsoft-WindowsAPICodePack-*` (contre, up to 1.1.5) | Remove them, add the `Microsoft-Windows10-APICodePack-*` package with the same name after the prefix. The namespaces are the same. |
| `WindowsAPICodePack-*` (Microsoft's original 1.1 packages) | Same: remove them, add these. |

Do not keep both sets: they contain assemblies with the same names.
