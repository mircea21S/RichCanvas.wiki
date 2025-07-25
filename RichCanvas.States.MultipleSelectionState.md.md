# <a id="RichCanvas_States_MultipleSelectionState"></a> Class MultipleSelectionState

Namespace: [RichCanvas.States](RichCanvas.States.md)  
Assembly: RichCanvas.dll  

Defines a new state used when selecting multiple items action happens on <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.

```csharp
public class MultipleSelectionState : CanvasState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CanvasState](RichCanvas.States.CanvasState.md) ← 
[MultipleSelectionState](RichCanvas.States.MultipleSelectionState.md)

#### Inherited Members

[CanvasState.Parent](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_Parent), 
[CanvasState.Enter\(\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_Enter), 
[CanvasState.ReEnter\(\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_ReEnter), 
[CanvasState.Exit\(\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_Exit), 
[CanvasState.HandleMouseDown\(MouseButtonEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleMouseDown\_System\_Windows\_Input\_MouseButtonEventArgs\_), 
[CanvasState.HandleMouseMove\(MouseEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleMouseMove\_System\_Windows\_Input\_MouseEventArgs\_), 
[CanvasState.HandleMouseUp\(MouseButtonEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleMouseUp\_System\_Windows\_Input\_MouseButtonEventArgs\_), 
[CanvasState.HandleKeyDown\(KeyEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleKeyDown\_System\_Windows\_Input\_KeyEventArgs\_), 
[CanvasState.HandleKeyUp\(KeyEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleKeyUp\_System\_Windows\_Input\_KeyEventArgs\_), 
[CanvasState.HandleAutoPanning\(MouseEventArgs\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_HandleAutoPanning\_System\_Windows\_Input\_MouseEventArgs\_), 
[CanvasState.PushState\(CanvasState\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_PushState\_RichCanvas\_States\_CanvasState\_), 
[CanvasState.PopState\(\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_PopState), 
[CanvasState.MatchesPreviewMouseDownState\(MouseButtonEventArgs, out CanvasState?\)](RichCanvas.States.CanvasState.md\#RichCanvas\_States\_CanvasState\_MatchesPreviewMouseDownState\_System\_Windows\_Input\_MouseButtonEventArgs\_RichCanvas\_States\_CanvasState\_\_), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_States_MultipleSelectionState__ctor_RichCanvas_RichCanvas_"></a> MultipleSelectionState\(RichCanvas\)

Initializes a new <xref href="RichCanvas.States.MultipleSelectionState" data-throw-if-not-resolved="false"></xref>.

```csharp
public MultipleSelectionState(RichCanvas parent)
```

#### Parameters

`parent` [RichCanvas](RichCanvas.RichCanvas.md)

Owner of the state.

## Methods

### <a id="RichCanvas_States_MultipleSelectionState_Enter"></a> Enter\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PushState(RichCanvas.States.CanvasState)" data-throw-if-not-resolved="false"></xref> is called (becomes the <xref href="RichCanvas.RichCanvas.CurrentState" data-throw-if-not-resolved="false"></xref>).
<br />
Note: <i>Used to initialize the State before any input is processed by it.</i>

```csharp
public override void Enter()
```

### <a id="RichCanvas_States_MultipleSelectionState_HandleAutoPanning_System_Windows_Input_MouseEventArgs_"></a> HandleAutoPanning\(MouseEventArgs\)

Handles auto panning when mouse is outside the canvas.

```csharp
public override void HandleAutoPanning(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

### <a id="RichCanvas_States_MultipleSelectionState_HandleKeyDown_System_Windows_Input_KeyEventArgs_"></a> HandleKeyDown\(KeyEventArgs\)

Invoked when the <xref href="System.Windows.UIElement.KeyDown" data-throw-if-not-resolved="false"></xref> event is received.

```csharp
public override void HandleKeyDown(KeyEventArgs e)
```

#### Parameters

`e` [KeyEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.keyeventargs)

Information about the event.

### <a id="RichCanvas_States_MultipleSelectionState_HandleMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

### <a id="RichCanvas_States_MultipleSelectionState_HandleMouseMove_System_Windows_Input_MouseEventArgs_"></a> HandleMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_States_MultipleSelectionState_HandleMouseUp_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseUp\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseUp" data-throw-if-not-resolved="false"></xref> routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseUp(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that the mouse button was released.

### <a id="RichCanvas_States_MultipleSelectionState_ReEnter"></a> ReEnter\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PopState" data-throw-if-not-resolved="false"></xref> is called.
<br />
Note: <i>Used whenever a state switch happens in order to update the state which was suspended.</i>

```csharp
public override void ReEnter()
```

