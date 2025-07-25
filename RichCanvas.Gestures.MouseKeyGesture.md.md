# <a id="RichCanvas_Gestures_MouseKeyGesture"></a> Class MouseKeyGesture

Namespace: [RichCanvas.Gestures](RichCanvas.Gestures.md)  
Assembly: RichCanvas.dll  

```csharp
public class MouseKeyGesture : InputGesture
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture) ← 
[MouseKeyGesture](RichCanvas.Gestures.MouseKeyGesture.md)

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

### <a id="RichCanvas_Gestures_MouseKeyGesture__ctor"></a> MouseKeyGesture\(\)

```csharp
public MouseKeyGesture()
```

### <a id="RichCanvas_Gestures_MouseKeyGesture__ctor_System_Windows_Input_MouseGesture_System_Windows_Input_KeyGesture___"></a> MouseKeyGesture\(MouseGesture, params KeyGesture\[\]\)

```csharp
public MouseKeyGesture(MouseGesture mouseGesture, params KeyGesture[] keyGestures)
```

#### Parameters

`mouseGesture` [MouseGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.mousegesture)

`keyGestures` [KeyGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.keygesture)\[\]

### <a id="RichCanvas_Gestures_MouseKeyGesture__ctor_System_Windows_Input_MouseGesture_System_Windows_Input_Key___"></a> MouseKeyGesture\(MouseGesture, params Key\[\]\)

```csharp
public MouseKeyGesture(MouseGesture mouseGesture, params Key[] keys)
```

#### Parameters

`mouseGesture` [MouseGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.mousegesture)

`keys` [Key](https://learn.microsoft.com/dotnet/api/system.windows.input.key)\[\]

## Properties

### <a id="RichCanvas_Gestures_MouseKeyGesture_KeyGestures"></a> KeyGestures

```csharp
[TypeConverter(typeof(MouseKeyGestureConverter))]
public KeyGesture[] KeyGestures { get; set; }
```

#### Property Value

 [KeyGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.keygesture)\[\]

### <a id="RichCanvas_Gestures_MouseKeyGesture_Keys"></a> Keys

```csharp
public Key[] Keys { get; set; }
```

#### Property Value

 [Key](https://learn.microsoft.com/dotnet/api/system.windows.input.key)\[\]

### <a id="RichCanvas_Gestures_MouseKeyGesture_MouseGesture"></a> MouseGesture

```csharp
public MouseGesture MouseGesture { get; set; }
```

#### Property Value

 [MouseGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.mousegesture)

## Methods

### <a id="RichCanvas_Gestures_MouseKeyGesture_Matches_System_Object_System_Windows_Input_InputEventArgs_"></a> Matches\(object, InputEventArgs\)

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

