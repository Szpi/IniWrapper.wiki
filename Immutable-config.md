```csharp
public class ImmutableListOfComplexDataConfiguration
{
    public IEnumerable<ImmutableConfiguration> TestConfigurations { get;}

    [IniConstructor]
    public ImmutableListOfComplexDataConfiguration(IEnumerable<ImmutableConfiguration> testConfigurations)
    {
        TestConfigurations = testConfigurations;
    }
}
```