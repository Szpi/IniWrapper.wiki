## Default Behavior 
- By default IniWrapper check if ini file exists and if it doesn't library creates it with default values of given configuration class.
- Library by default replace null values to empty string while saving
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