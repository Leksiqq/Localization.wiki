**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class ResourcePlaceAttribute
An attribute of a class derived from [LocalizationBase](LocalizationBase-en) that associates it with a resource in the current or another assembly that contains culture-specific values. Applies to a class, once.
### Constructor
* `public ResourcePlaceAttribute(string baseName)` - creates an attribute instance corresponding to a resource with the base name `baseName`, which will be searched for values in the context of the culture.
### Properties
* `public string BaseName { get; }` - the base name of the resource in which values will be searched in the context of the culture.
* `public string? OtherAssemblyFullName { get; init; }` is the fully qualified name of the assembly that contains the resource with the base name `baseName`, which will be searched for values in the culture context. If the resource is contained in the current assembly, this property does not need to be set.
### Example
File `MessageService.cs`:
````
using Net.Leksi.Localization;

namespace ConsoleApp1;


[ResourcePlace("ConsoleApp1.Resources.Messages")]
internal class MessageService: LocalizationBase
{
    public string GreetingMessage => GetString();
    public string DinnerPriceFormat(params object?[] args) => GetFormattedString(args);
}

````
![2024-05-27_13-07-01](https://github.com/Leksiqq/Localization/assets/103742789/9609e1fc-1603-48b2-8a0e-d674968ce426)


**Previously:** ([LocalizationBase](LocalizationBase-en)) **Start:**([Overview](Overview)) **Next:**([ResourceInfo](ResourceInfo-en))