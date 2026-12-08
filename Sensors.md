# Sensors

Package: `Microsoft-Windows10-APICodePack-Sensors` · Namespace: `Microsoft.WindowsAPICodePack.Sensors`

The Windows Sensor API gives access to light, motion, orientation and other sensors that have a Windows driver.

## List the sensors

```csharp
using Microsoft.WindowsAPICodePack.Sensors;

try
{
    foreach (Sensor sensor in SensorManager.GetAllSensors())
    {
        Console.WriteLine($"{sensor.FriendlyName} ({sensor.State})");
    }
}
catch (SensorPlatformException)
{
    Console.WriteLine("This PC has no sensors.");
}
```

`GetAllSensors` throws `SensorPlatformException` when no sensor driver is installed. Most desktop PCs have none, laptops and tablets often do.

## Read the ambient light

```csharp
using Microsoft.WindowsAPICodePack.Sensors;

var sensors = SensorManager.GetSensorsByTypeId<AmbientLightSensor>();
if (sensors.Count > 0)
{
    AmbientLightSensor light = sensors[0];
    light.AutoUpdateDataReport = true;
    light.DataReportChanged += (sender, e) =>
        Console.WriteLine($"{light.CurrentLuminousIntensity.Intensity} lux");
}
```

## Sensors that come and go

```csharp
using Microsoft.WindowsAPICodePack.Sensors;

SensorManager.SensorsChanged += e => Console.WriteLine($"Sensor {e.Change}: {e.SensorId}");
```

Windows may ask the user for permission the first time an app reads a sensor that gives location or other private data.
