## CollectionOfComplexTypeException 
When given configuration class contains not empty IEnumerable or IDictionary of complex type library throws CollectionOfComplexTypeException.
Examples:
```csharp
public class KeyInDictionaryOfComplexDataConfiguration
{
    public Dictionary<TestConfiguration, int> ComplexDictionary { get; set; };
}

public class ListOfComplexDataConfiguration
{
    public IEnumerable<TestConfiguration> TestConfigurations { get; set; };
}
```
## IniWrongFormatException
For given configuration class:

```csharp
public struct TestConfigurationField
{    
    public int TestInt;
}
```
If library reads value from ini in wrong format e.g. "wrong_formatted_int" TestConfigurationField is thrown, because we cannot bind string type value to int type.
