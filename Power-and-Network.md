# Power and Network

Package: `Microsoft-Windows10-APICodePack-Core` · Namespaces: `Microsoft.WindowsAPICodePack.ApplicationServices`, `Microsoft.WindowsAPICodePack.Net`

## Battery and power source

```csharp
using Microsoft.WindowsAPICodePack.ApplicationServices;

PowerSource source = PowerManager.PowerSource;   // AC, Battery or Ups

if (PowerManager.IsBatteryPresent)
{
    int percent = PowerManager.BatteryLifePercent;
    BatteryState state = PowerManager.GetCurrentBatteryState();
    Console.WriteLine($"{percent}%, {state.EstimatedTimeRemaining} left");
}
```

## React to changes

```csharp
using Microsoft.WindowsAPICodePack.ApplicationServices;

PowerManager.PowerSourceChanged += (s, e) => Console.WriteLine($"Now on {PowerManager.PowerSource}");
PowerManager.BatteryLifePercentChanged += (s, e) => Console.WriteLine($"{PowerManager.BatteryLifePercent}%");
PowerManager.IsMonitorOnChanged += (s, e) => Console.WriteLine($"Monitor on: {PowerManager.IsMonitorOn}");
```

The events fire on a background thread. In a UI app, move to the UI thread before you touch controls.

## Keep the PC awake

```csharp
using Microsoft.WindowsAPICodePack.ApplicationServices;

PowerManager.RequestBlockSleep = true;    // during a long export
// ...
PowerManager.RequestBlockSleep = false;
```

## Internet connection

```csharp
using Microsoft.WindowsAPICodePack.Net;

bool online = NetworkListManager.IsConnectedToInternet;

foreach (Network network in NetworkListManager.GetNetworks(NetworkConnectivityLevels.Connected))
{
    Console.WriteLine($"{network.Name}: {network.Category}");
}
```

`Category` says whether Windows treats the network as public, private or domain.
