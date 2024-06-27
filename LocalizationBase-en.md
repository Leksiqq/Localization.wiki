**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# LocalizationBase class 
The base class for objects whose properties contain and methods return values that depend on a given culture. Implements the `System.ComponentModel.INotifyPropertyChanged` interface, allowing use in WPF projects with run-time culture changes.
### Properties
* `public CultureInfo? Culture { get; set; }` - returns the previously assigned culture value or the culture of the current thread if the culture was not assigned or `null` was assigned. Accordingly, is used to assign a culture value other than the current thread's culture, or `null` to use the current thread's culture.
### Methods
* `public IEnumerable<ResourceInfo> GetResourceInfo()` - returns a sequence of [ResourceInfo](ResourceInfo-en) objects with information about all properties and methods defined in this descendant of the `LocalizationBase` class in the context of the installed culture. Recommended for use during development for tracing.
* `public IEnumerable<CultureInfo> GetSupportedCultures()` - returns a sequence of `CultureInfo` objects for which a set of resources is specified.
* `protected string GetString([CallerMemberName] string ask = null!)` - returns a string value for the `ask` key in the context of the `Culture`. If there is no such resource, returns the value of the `ask` key in square brackets.
* `protected object? GetObject([CallerMemberName] string ask = null!)` - returns an object for the `ask` key in the context of the `Culture`. In the absence of such a resource, it returns 'null'.
* `protected string GetFormattedString(object?[] args, [CallerMemberName] string ask = null!)` - returns a string constructed using the format obtained from the `ask` key and the passed `args` array. Formatting is done in the context of the `Culture`.

The `GetString()` and `GetObject()` methods are intended to determine the properties of the descendant of the `LocalizationBase` class, which is used for localization. The `GetFormattedString(...)` method is for methods that return formatted strings.

### Example
File `MessageService.cs`:
````
using Net.Leksi.Localization;

namespace ConsoleApp1;


[ResourcePlace("ConsoleApp1.Resources.Messages")]
public class MessageService: LocalizationBase
{
     public string GreetingMessage => GetString();
     public string DinnerPriceFormat(params object?[] args) => GetFormattedString(args);
}

````
`Program.cs` file:
````
using ConsoleApp1;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using System.Globalization;
using static System.Text.Encoding;

Console.OutputEncoding = Unicode;

HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSingleton<MessageService>();
builder.Logging.SetMinimumLevel(LogLevel.Information);

using IHost host = builder.Build();

ILogger logger = host.Services.GetRequiredService<ILoggerFactory>()
         .CreateLogger("Localization.Example");

MessageService messageService = host.Services.GetRequiredService<MessageService>();
if (args is [var cultureName])
{
     messageService.Culture = CultureInfo.GetCultureInfo(cultureName);
}


logger.LogInformation("{Msg}", messageService.GreetingMessage);

logger.LogInformation("{Msg}", 
     messageService.DinnerPriceFormat(DateTime.Today.AddDays(-3), 37.63)
);
````

**Start:**([Overview](Overview)) **Next:**([ResourcePlaceAttribute](ResourcePlaceAttribute-en))