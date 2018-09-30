## IniOptions
If you want to override default evaluation of Section or Key values you can use IniOptions attribute and pass Section and Key.
```csharp
public class AttributeTestConfiguration
{
   [IniOptions(Key = "OverrideDefaultKeyEvaluation", Section = "OverrideDefaultSectionEvaluation"]
   public string TestString { get; set; }       
}
```
You can also specify only one value either Key or Section.

```csharp
public class AttributeTestConfiguration
{
   [IniOptions(Section = "OverrideDefaultSectionEvaluation"]
   public string TestString { get; set; }       
}
```

```csharp
public class AttributeTestConfiguration
{
   [IniOptions(Key = "OverrideDefaultKeyEvaluation"]
   public string TestString { get; set; }       
}
```
## IniIgnore
If you don't want to save / load property from ini file you can use IniIgnore attribute as shown below.
```csharp
public class IgnoreAttributeTestConfiguration
{
   [IniIgnore]
   public string TestString { get; set; }
}
```
## CustomConverter
If you want to specify custom behaviour you can use IniConverter attribute and implement your own converter. For more information please go to [Custom Converter](https://github.com/Szpi/IniWrapper/wiki/Custom-Converter)
```csharp
public class BoolBinaryConverterConfiguration
{
   [IniConverter(typeof(BoolBinaryConverter))]
   public bool TestBool { get; set; }
}
```