# <a id="RichCanvas_Gestures_MultiGesture"></a> Class MultiGesture

Namespace: [RichCanvas.Gestures](RichCanvas.Gestures.md)  
Assembly: RichCanvas.dll  

Defines a multiple gestures combination that can be used to match an input.

```csharp
public class MultiGesture : InputGesture
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture) ← 
[MultiGesture](RichCanvas.Gestures.MultiGesture.md)

#### Inherited Members

[InputGesture.Matches\(object, InputEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture.matches), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_Gestures_MultiGesture__ctor_System_Windows_Input_InputGesture___"></a> MultiGesture\(params InputGesture\[\]\)

Constructs an instance of a <xref href="RichCanvas.Gestures.MultiGesture" data-throw-if-not-resolved="false"></xref>.

```csharp
public MultiGesture(params InputGesture[] gestures)
```

#### Parameters

`gestures` [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)\[\]

The input gestures.

## Methods

### <a id="RichCanvas_Gestures_MultiGesture_Matches_System_Object_System_Windows_Input_InputEventArgs_"></a> Matches\(object, InputEventArgs\)

When overridden in a derived class, determines whether the specified <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> matches the input associated with the specified <xref href="System.Windows.Input.InputEventArgs" data-throw-if-not-resolved="false"></xref> object.

```csharp
public override bool Matches(object targetElement, InputEventArgs inputEventArgs)
```

#### Parameters

`targetElement` [object](https://learn.microsoft.com/dotnet/api/system.object)

The target of the command.

`inputEventArgs` [InputEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.inputeventargs)

The input event data to compare this gesture to.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the gesture matches the input; otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

