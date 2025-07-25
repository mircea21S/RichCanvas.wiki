# <a id="RichCanvas_States_CanvasState"></a> Class CanvasState

Namespace: [RichCanvas.States](RichCanvas.States.md)  
Assembly: RichCanvas.dll  

The base class for <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> states.

```csharp
public abstract class CanvasState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CanvasState](RichCanvas.States.CanvasState.md)

#### Derived

[DefaultState](RichCanvas.States.DefaultState.md), 
[DrawingState](RichCanvas.States.DrawingState.md), 
[MultipleSelectionState](RichCanvas.States.MultipleSelectionState.md), 
[PanningState](RichCanvas.States.PanningState.md), 
[SingleSelectionState](RichCanvas.States.SingleSelectionState.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_States_CanvasState__ctor_RichCanvas_RichCanvas_"></a> CanvasState\(RichCanvas\)

Constructs a new <xref href="RichCanvas.States.CanvasState" data-throw-if-not-resolved="false"></xref>.

```csharp
public CanvasState(RichCanvas parent)
```

#### Parameters

`parent` [RichCanvas](RichCanvas.RichCanvas.md)

The owner of the state.

## Properties

### <a id="RichCanvas_States_CanvasState_Parent"></a> Parent

The owner of the state.

```csharp
protected RichCanvas Parent { get; }
```

#### Property Value

 [RichCanvas](RichCanvas.RichCanvas.md)

## Methods

### <a id="RichCanvas_States_CanvasState_Enter"></a> Enter\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PushState(RichCanvas.States.CanvasState)" data-throw-if-not-resolved="false"></xref> is called (becomes the <xref href="RichCanvas.RichCanvas.CurrentState" data-throw-if-not-resolved="false"></xref>).
<br />
Note: <i>Used to initialize the State before any input is processed by it.</i>

```csharp
public virtual void Enter()
```

### <a id="RichCanvas_States_CanvasState_Exit"></a> Exit\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PopState" data-throw-if-not-resolved="false"></xref> is called.

```csharp
public virtual void Exit()
```

### <a id="RichCanvas_States_CanvasState_HandleAutoPanning_System_Windows_Input_MouseEventArgs_"></a> HandleAutoPanning\(MouseEventArgs\)

Handles auto panning when mouse is outside the canvas.

```csharp
public virtual void HandleAutoPanning(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

### <a id="RichCanvas_States_CanvasState_HandleKeyDown_System_Windows_Input_KeyEventArgs_"></a> HandleKeyDown\(KeyEventArgs\)

Invoked when the <xref href="System.Windows.UIElement.KeyDown" data-throw-if-not-resolved="false"></xref> event is received.

```csharp
public virtual void HandleKeyDown(KeyEventArgs e)
```

#### Parameters

`e` [KeyEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.keyeventargs)

Information about the event.

### <a id="RichCanvas_States_CanvasState_HandleKeyUp_System_Windows_Input_KeyEventArgs_"></a> HandleKeyUp\(KeyEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Keyboard.KeyUp" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleKeyUp(KeyEventArgs e)
```

#### Parameters

`e` [KeyEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.keyeventargs)

The <xref href="System.Windows.Input.KeyEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_States_CanvasState_HandleMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

### <a id="RichCanvas_States_CanvasState_HandleMouseMove_System_Windows_Input_MouseEventArgs_"></a> HandleMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_States_CanvasState_HandleMouseUp_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseUp\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseUp" data-throw-if-not-resolved="false"></xref> routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseUp(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that the mouse button was released.

### <a id="RichCanvas_States_CanvasState_MatchesPreviewMouseDownState_System_Windows_Input_MouseButtonEventArgs_RichCanvas_States_CanvasState__"></a> MatchesPreviewMouseDownState\(MouseButtonEventArgs, out CanvasState?\)

Called by <xref href="RichCanvas.RichCanvas.OnPreviewMouseDown(System.Windows.Input.MouseButtonEventArgs)" data-throw-if-not-resolved="false"></xref> to check if any state has priority over other controls handling MouseDown event.

```csharp
public virtual bool MatchesPreviewMouseDownState(MouseButtonEventArgs e, out CanvasState? matchingState)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

`matchingState` [CanvasState](RichCanvas.States.CanvasState.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_States_CanvasState_PopState"></a> PopState\(\)

Pops the current state from the stack.

```csharp
public virtual void PopState()
```

### <a id="RichCanvas_States_CanvasState_PushState_RichCanvas_States_CanvasState_"></a> PushState\(CanvasState\)

Pushes a new state into the stack.

```csharp
public virtual void PushState(CanvasState state)
```

#### Parameters

`state` [CanvasState](RichCanvas.States.CanvasState.md)

The new state.

### <a id="RichCanvas_States_CanvasState_ReEnter"></a> ReEnter\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PopState" data-throw-if-not-resolved="false"></xref> is called.
<br />
Note: <i>Used whenever a state switch happens in order to update the state which was suspended.</i>

```csharp
public virtual void ReEnter()
```

