IniWrapper supports types:
- Primitives (int, uint, char etc.)
- Enums (written as int values)
- IEnumerable (written as values default separated by comma eg. 1,2,3,4,5)
- IDictionary
- strings
- nullable types
- complex types ( custom class / struct)
- IEnumerable of complex types
- IReadonlyList<T>, IReadOnlyCollection<T>, ICollection<T>, IReadOnlyDictionary<T>

For other types or custom behaviour please use [Custom Converter](https://github.com/Szpi/IniWrapper/wiki/Custom-Converter).

Not supported:
- IDictionary of complex types
In this case library throws exception.

# Handling IEnumerable of complex types
Library will add _index postfix to section (e.g TestConfiguration_0, TestConfiguration_1). While reading libarary calls IniParser.Read(Section, null) Read method with null key to check if section exists if not library stops reading. If you are using custom parser make sure that this calls return not null or empty value.