# Класс LocalizationBase 
Базовый класс для объектов, чьи свойства содержат и методы возвращают значения, зависящие от заданной культуры. Реализует интерфейс `System.ComponentModel.INotifyPropertyChanged`, что позволяет использовать в WPF-проектах со сменой культуры во время выполнения.
### Свойства
* `public CultureInfo? Culture { get; set; }` - возвращает присвоенное ранее значение культуры или культуру текущего потока, если культура не была присвоена или был присвоен `null`. Соответственно, используется для присваивания значения культуры, отличной от культуры текущего потока или `null` для использования культуры текущего потока.
### Методы
* `public IEnumerable<ResourceInfo> GetResourceInfo()` - возвращает последовательность объектов [ResourceInfo](ResourceInfo-ru) с информацией обо всех свойствах и методах, определённых в данном потомке класса `LocalizationBase` в контексте установленной культуры. Рекомендуется использовать в процессе разработки для трассировки.
* `public IEnumerable<CultureInfo> GetSupportedCultures()` -  возвращает последовательность объектов `CultureInfo`, для которых задан набор ресурсов.
* `protected string GetString([CallerMemberName] string ask = null!)` - возвращает по ключу `ask` строковое значение в контексте установленной культуры. В случае отсутствия такого ресурса возвращает значение ключа `ask` в квадратных скобках.
* `protected object? GetObject([CallerMemberName] string ask = null!)` - возвращает по ключу `ask` объект в контексте установленной культуры. В случае отсутствия такого ресурса возвращает `null`.
* `protected string GetFormattedString(object?[] args, [CallerMemberName] string ask = null!)` - возвращает строку, построенную с помощью формата, полученного по ключу `ask` и переданного массива `args`. Форматирование производится в контексте заданной культуры.

Методы `GetString()` и `GetObject()` предназначены для определения свойств потомка класса `LocalizationBase`, который как раз используется для локализации. Метод `GetFormattedString(...)` предназначен для методов, возвращающих форматированные строки.

### Пример
Файл `MessageService.cs`:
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
Файл `Program.cs`:
````
using ConsoleApp1;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using System.Globalization;
using static System.Text.Encoding;

Console.OutputEncoding = Unicode;

HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSingleton<MessageService> ();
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

**Начало:**([Обзор](Обзор)) **Дальше:**([ResourcePlaceAttribute](ResourcePlaceAttribute-ru))