IniWrapper supports types (it is checked in tests):
- Primitives (int, uint, char etc.)
- Enums (written as int values)
- IEnumerable (written as values separated by comma eg. 1,2,3,4,5)
- IDictionary
- strings
- nullable types
- one depth on complex types ( custom class / struct)

No supported:
- IEnumerable of complex types
- IDictionary of complex types
In both cases library throw exception.