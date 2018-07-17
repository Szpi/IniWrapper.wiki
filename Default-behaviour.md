## Default Behavior 
- By default IniWrapper check if ini file exists and if it doesn't library creates it with default values of given configuration class.
- Library by default replace null values with empty string while saving
- For null complex data type library creates instance of it and save it's default values and apply above rules

**Note: In next release Settings will be introduced to configure behavior of library**

## Default values

If you want to have default values when reading / saving just initialize property.
```csharp
public class DefaultValuesConfiguration
{
    public int DefaultInt { get; set; } = DefaultValuesConfigurationConsts.DefaultInt;
    public string DefaultString { get; set; } = DefaultValuesConfigurationConsts.DefaultString;
    public List<int> DefaultList { get; set; } = new List<int>() { 10, 11, 12, 13 };
}
```

## Null values in collections

For collections (IEnumerable and IDictionary) library skips null values when saving .

Example see [tests](https://github.com/Szpi/IniWrapper/blob/master/IniWrapper/IniWrapper.IntegrationTests/Main/Save/Properties/IniWrapperDictionaryWithNullsTests.cs):
For given class member
```csharp
ValueStringDictionary = new Dictionary<int, string>()
{
    [10] = "test",
    [20] = null,
    [25] = "test2"
}
```
Library writes 10 = test , 25 = test2. Second entity is skipped.

Case 2 cover with [tests](https://github.com/Szpi/IniWrapper/blob/master/IniWrapper/IniWrapper.IntegrationTests/Main/Save/Properties/IniWrapperIEnumerableWithNullsTests.cs).

```csharp
TestStringList = new List<string>()
{
  "a","b",null,"c",null,"d","f"
}
```
Library writes a,b,c,d,f.