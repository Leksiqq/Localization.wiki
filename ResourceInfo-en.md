**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# ResourceInfo class
Helper class for use during development. Contains information about a culture-specific value: key, value, value type, what class it is a property of, the name of the resource it came from, the *locale* of that resource.
### Properties
* `public string Name { get; }` - resource key (name).
* `public object? Value { get; }` - the value of the resource in the context of a given culture.
* `public Type ReturnType { get; }` - resource value type (`string` or `object`).
* `public Type DeclaringType { get; }` - a class in which a property corresponding to a resource is defined.
* `public string? BaseName { get; }` is the base name of the resource manager from which the value is obtained.
* `public CultureInfo? Culture { get; }` - the culture of the resource set from which the value is obtained.

**Previously:** ([ResourcePlaceAttribute](ResourcePlaceAttribute-en)) **Start:**([Overview](Overview)) **Next:**([Demo and principles of use](Demo-and-principles-use))