## CollectionOfComplexTypeException 
When given configuration class contains not empty IDictionary of complex type library throws CollectionOfComplexTypeException.
For examples:
```csharp
public class KeyInDictionaryOfComplexDataConfiguration
{
    public Dictionary<TestConfiguration, int> ComplexDictionary { get; set; };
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
If library reads value from ini in wrong format e.g. "wrong_formatted_int" IniWrongFormatException is thrown, because we cannot bind string type value to int type.
