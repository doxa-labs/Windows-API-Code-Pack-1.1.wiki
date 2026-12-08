# Language Services

Package: `Microsoft-Windows10-APICodePack-ExtendedLinguisticServices` · Namespace: `Microsoft.WindowsAPICodePack.ExtendedLinguisticServices`

Extended Linguistic Services (ELS) is built into Windows. It detects the language and the script of a text and transliterates between scripts. It runs offline.

## Detect the language

```csharp
using Microsoft.WindowsAPICodePack.ExtendedLinguisticServices;

var service = new MappingService(MappingAvailableServices.LanguageDetection);
using (MappingPropertyBag bag = service.RecognizeText("The weather is very nice today.", null))
{
    string[] languages = bag.GetResultRanges()[0].FormatData(new StringArrayFormatter());
    Console.WriteLine(string.Join(", ", languages));   // most likely first: "en", then "af", "hu", "nl"
}
```

Short texts give less reliable results. Use a sentence or more.

## Detect the script

```csharp
using Microsoft.WindowsAPICodePack.ExtendedLinguisticServices;

var service = new MappingService(MappingAvailableServices.ScriptDetection);
using (MappingPropertyBag bag = service.RecognizeText("Hello Привет", null))
{
    foreach (MappingDataRange range in bag.GetResultRanges())
    {
        string script = range.FormatData(new StringFormatter());
        Console.WriteLine($"{range.StartIndex}-{range.EndIndex}: {script}");
    }
}
```

## Transliterate

```csharp
using Microsoft.WindowsAPICodePack.ExtendedLinguisticServices;

var service = new MappingService(MappingAvailableServices.TransliterationCyrillicToLatin);
using (MappingPropertyBag bag = service.RecognizeText("Москва", null))
{
    string latin = bag.GetResultRanges()[0].FormatData(new StringFormatter());
    Console.WriteLine(latin);   // Moskva
}
```

Other services: Bengali, Devanagari and Malayalam to Latin, and Simplified to Traditional Chinese and back. `MappingService.GetServices(null)` lists what the PC offers.
