# <a id="RichCanvas_Gestures_RichCanvasGestures"></a> Class RichCanvasGestures

Namespace: [RichCanvas.Gestures](RichCanvas.Gestures.md)  
Assembly: RichCanvas.dll  

Holds all default <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref>s used to match their associated state.

```csharp
public class RichCanvasGestures
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RichCanvasGestures](RichCanvas.Gestures.RichCanvasGestures.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Properties

### <a id="RichCanvas_Gestures_RichCanvasGestures_Drag"></a> Drag

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to match the <xref href="RichCanvas.States.ContainerStates.DraggingContainerState" data-throw-if-not-resolved="false"></xref>.

```csharp
public static InputGesture Drag { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

### <a id="RichCanvas_Gestures_RichCanvasGestures_Drawing"></a> Drawing

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to match the <xref href="RichCanvas.States.DrawingState" data-throw-if-not-resolved="false"></xref>.

```csharp
public static InputGesture Drawing { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

### <a id="RichCanvas_Gestures_RichCanvasGestures_Pan"></a> Pan

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to match the <xref href="RichCanvas.States.PanningState" data-throw-if-not-resolved="false"></xref>.

```csharp
public static InputGesture Pan { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

### <a id="RichCanvas_Gestures_RichCanvasGestures_Select"></a> Select

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to match both <xref href="RichCanvas.States.SingleSelectionState" data-throw-if-not-resolved="false"></xref> or <xref href="RichCanvas.States.MultipleSelectionState" data-throw-if-not-resolved="false"></xref>.

```csharp
public static InputGesture Select { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

### <a id="RichCanvas_Gestures_RichCanvasGestures_ZoomIn"></a> ZoomIn

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to invoke <xref href="RichCanvas.RichCanvasCommands.ZoomIn" data-throw-if-not-resolved="false"></xref> routed command.

```csharp
public static InputGesture ZoomIn { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

### <a id="RichCanvas_Gestures_RichCanvasGestures_ZoomModifierKey"></a> ZoomModifierKey

Gets or sets the <xref href="System.Windows.Input.ModifierKeys" data-throw-if-not-resolved="false"></xref> used together with MouseWheel for zooming.
<br />
Default is <xref href="System.Windows.Input.ModifierKeys.Control" data-throw-if-not-resolved="false"></xref>.

```csharp
public static ModifierKeys ZoomModifierKey { get; set; }
```

#### Property Value

 [ModifierKeys](https://learn.microsoft.com/dotnet/api/system.windows.input.modifierkeys)

### <a id="RichCanvas_Gestures_RichCanvasGestures_ZoomOut"></a> ZoomOut

Gets or sets the <xref href="System.Windows.Input.InputGesture" data-throw-if-not-resolved="false"></xref> used to invoke <xref href="RichCanvas.RichCanvasCommands.ZoomOut" data-throw-if-not-resolved="false"></xref> routed command.

```csharp
public static InputGesture ZoomOut { get; set; }
```

#### Property Value

 [InputGesture](https://learn.microsoft.com/dotnet/api/system.windows.input.inputgesture)

