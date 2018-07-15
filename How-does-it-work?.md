For given configuration class:
``` csharp
public struct TestConfiguration
{
   public string TestString { get; set; }
   public List<int> TestIntList { get; set; }
}
```
IniWrapper will call IIniParser with following ini parameters Section : TestConfiguration, Key : TestString, Value : value in TestString
property.

Overall rules:
- Section is evaluated from class / struct name
- Key is evaluated from property / field name
- Value is taken from property / field value

**Exception is for IDictionary type:**
- Section is evaluated from property / field name
- Key is taken from Key (from IDictionary)
- Value is taken from Value (from IDictionary)

For complex types for example:
```csharp
public class ComplexTestConfiguration
{
   public TestConfiguration TestConfiguration { get; set; }
}

public struct TestConfiguration
{
   public string TestString { get; set; }
   public List<int> TestIntList { get; set; }
}
```
IniWrapper will call IIniParser with following ini parameters Section : TestConfiguration, Key : TestString, Value : value in TestString. It will be the same as writing / reading directly TestConfiguration class.
