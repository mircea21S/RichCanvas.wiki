# <a id="RichCanvas_States_PanningState"></a> Class PanningState

Namespace: [RichCanvas.States](RichCanvas.States.md)  
Assembly: RichCanvas.dll  

Defines a new state used when panning action happens on <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.

```csharp
public class PanningState : CanvasState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CanvasState](RichCanvas.States.CanvasState.md) ← 
[PanningState](RichCanvas.States.PanningState.md)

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

### <a id="RichCanvas_States_PanningState__ctor_RichCanvas_RichCanvas_"></a> PanningState\(RichCanvas\)

Initializes a new <xref href="RichCanvas.States.PanningState" data-throw-if-not-resolved="false"></xref>.

```csharp
public PanningState(RichCanvas parent)
```

#### Parameters

`parent` [RichCanvas](RichCanvas.RichCanvas.md)

Owner of the state.

## Methods

### <a id="RichCanvas_States_PanningState_Enter"></a> Enter\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PushState(RichCanvas.States.CanvasState)" data-throw-if-not-resolved="false"></xref> is called (becomes the <xref href="RichCanvas.RichCanvas.CurrentState" data-throw-if-not-resolved="false"></xref>).
<br />
Note: <i>Used to initialize the State before any input is processed by it.</i>

```csharp
public override void Enter()
```

### <a id="RichCanvas_States_PanningState_Exit"></a> Exit\(\)

Called whenever <xref href="RichCanvas.RichCanvas.PopState" data-throw-if-not-resolved="false"></xref> is called.

```csharp
public override void Exit()
```

### <a id="RichCanvas_States_PanningState_HandleMouseMove_System_Windows_Input_MouseEventArgs_"></a> HandleMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

