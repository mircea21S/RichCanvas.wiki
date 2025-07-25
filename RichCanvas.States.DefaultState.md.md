# <a id="RichCanvas_States_DefaultState"></a> Class DefaultState

Namespace: [RichCanvas.States](RichCanvas.States.md)  
Assembly: RichCanvas.dll  

Defines the state called by <xref href="RichCanvas.RichCanvas.GetDefaultState" data-throw-if-not-resolved="false"></xref>.
<br />
Note: <i>Used for orchestrating all states interactions with <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.</i>

```csharp
public class DefaultState : CanvasState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CanvasState](RichCanvas.States.CanvasState.md) ← 
[DefaultState](RichCanvas.States.DefaultState.md)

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

### <a id="RichCanvas_States_DefaultState__ctor_RichCanvas_RichCanvas_"></a> DefaultState\(RichCanvas\)

Initializes a new <xref href="RichCanvas.States.DefaultState" data-throw-if-not-resolved="false"></xref>.

```csharp
public DefaultState(RichCanvas parent)
```

#### Parameters

`parent` [RichCanvas](RichCanvas.RichCanvas.md)

Owner of the state.

## Methods

### <a id="RichCanvas_States_DefaultState_HandleMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

### <a id="RichCanvas_States_DefaultState_MatchesPreviewMouseDownState_System_Windows_Input_MouseButtonEventArgs_RichCanvas_States_CanvasState__"></a> MatchesPreviewMouseDownState\(MouseButtonEventArgs, out CanvasState?\)

Called by <xref href="RichCanvas.RichCanvas.OnPreviewMouseDown(System.Windows.Input.MouseButtonEventArgs)" data-throw-if-not-resolved="false"></xref> to check if any state has priority over other controls handling MouseDown event.

```csharp
public override bool MatchesPreviewMouseDownState(MouseButtonEventArgs e, out CanvasState? matchingState)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

`matchingState` [CanvasState](RichCanvas.States.CanvasState.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

