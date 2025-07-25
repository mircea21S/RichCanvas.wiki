# <a id="RichCanvas_Converters_UIntToRectConverter"></a> Class UIntToRectConverter

Namespace: [RichCanvas.Converters](RichCanvas.Converters.md)  
Assembly: RichCanvas.dll  

Represents the converter that converts <xref href="System.UInt32" data-throw-if-not-resolved="false"></xref> values to a <xref href="System.Windows.Rect" data-throw-if-not-resolved="false"></xref> used to apply the spacing of a <xref href="System.Windows.Media.DrawingBrush" data-throw-if-not-resolved="false"></xref>.

```csharp
public class UIntToRectConverter : IValueConverter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[UIntToRectConverter](RichCanvas.Converters.UIntToRectConverter.md)

#### Implements

[IValueConverter](https://learn.microsoft.com/dotnet/api/system.windows.data.ivalueconverter)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="RichCanvas_Converters_UIntToRectConverter_Convert_System_Object_System_Type_System_Object_System_Globalization_CultureInfo_"></a> Convert\(object, Type, object, CultureInfo\)

Converts a value.

```csharp
public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
```

#### Parameters

`value` [object](https://learn.microsoft.com/dotnet/api/system.object)

The value produced by the binding source.

`targetType` [Type](https://learn.microsoft.com/dotnet/api/system.type)

The type of the binding target property.

`parameter` [object](https://learn.microsoft.com/dotnet/api/system.object)

The converter parameter to use.

`culture` [CultureInfo](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo)

The culture to use in the converter.

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

A converted value. If the method returns <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>, the valid null value is used.

### <a id="RichCanvas_Converters_UIntToRectConverter_ConvertBack_System_Object_System_Type_System_Object_System_Globalization_CultureInfo_"></a> ConvertBack\(object, Type, object, CultureInfo\)

Converts a value.

```csharp
public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
```

#### Parameters

`value` [object](https://learn.microsoft.com/dotnet/api/system.object)

The value that is produced by the binding target.

`targetType` [Type](https://learn.microsoft.com/dotnet/api/system.type)

The type to convert to.

`parameter` [object](https://learn.microsoft.com/dotnet/api/system.object)

The converter parameter to use.

`culture` [CultureInfo](https://learn.microsoft.com/dotnet/api/system.globalization.cultureinfo)

The culture to use in the converter.

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

A converted value. If the method returns <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>, the valid null value is used.

