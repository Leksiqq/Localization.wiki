
# Класс ResourcePlaceAttribute
Атрибут класса, производного от [LocalizationBase](LocalizationBase-ru), связывающий его с ресурсом текущей или другой сборки, в котором содержатся зависящие от культуры значения. Применяется к классу, однократно.
### Конструктор
* `public ResourcePlaceAttribute(string baseName)` - cоздаёт экземпляр атрибута, соответствующий ресурсу с базовым именем `baseName`, в котором будет осуществляться поиск значений в контексте культуры.
### Свойства
* `public string BaseName { get; }` - базовое имя ресурса, в котором будет осуществляться поиск значений в контексте культуры.
* `public string? OtherAssemblyFullName { get; init; }` - полное имя сборки, в которой находится ресурс с базовым именем `baseName`, в котором будет осуществляться поиск значений в контексте культуры. В случае, когда ресурс содержится в текущей сборке, задавать данное свойство не требуется.
### Пример
Файл `MessageService.cs`:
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
![Снимок экрана 2024-05-26 173839](https://github.com/Leksiqq/Localization/assets/103742789/665f7b2c-0fd8-4e79-8dc3-782a181055f8)

**Раньше:** ([LocalizationBase](LocalizationBase-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([ResourceInfo](ResourceInfo-ru))