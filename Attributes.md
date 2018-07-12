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