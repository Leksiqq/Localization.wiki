# Класс LocalizationBase 
Базовый класс для объектов, чьи свойства содержат значения, зависящие от заданной культуры.
### Свойства
* `public CultureInfo? Culture { get; set; }` - возвращает присвоенное ранее значение культуры или культуру текущего потока, если культура не была присвоена или был присвоен `null`. Соответственно, используется для присваивания значения культуры, отличной от культуры текущего потока или `null` для использования культуры текущего потока.
* `public string this[string ask] { get; }` - индексатор, возвращающий строковое значение по ключу `ask`. Не рекомендуется использовать!
### Методы
* `public IEnumerable<ResourceInfo> GetResourceInfo()` - возвращает последовательность объектов [ResourceInfo](ResourceInfo-ru) с информацией обо всех свойствах, определённых в данном потомке класса `LocalizationBase` в контексте установленной культуры. Рекомендуется использовать в процессе разработки для трассировки.
* `protected string GetString([CallerMemberName] string ask = null!)` - возвращает по ключу `ask` строковое значение в контексте установленной культуры. В случае отсутствия такого ресурса возвращает значение ключа `ask` в квадратных скобках
* `protected object? GetObject([CallerMemberName] string ask = null!)` - возвращает по ключу `ask` строковое значение в контексте установленной культуры.

Методы `GetString()` и `GetObject()` предназначены для определения свойств потомка класса `LocalizationBase`, который как раз используется для локализации.

### Пример
````
using Net.Leksi.Localization;

namespace ConsoleApp1;


[ResourcePlace("ConsoleApp1.Resources.Messages")]
internal class MessageService: LocalizationBase
{
    public string GreetingMessage => GetString();
    public string FormattedMessage => GetString();
}

````


