# <a id="RichCanvas_States_ContainerStates_DraggingContainerState"></a> Class DraggingContainerState

Namespace: [RichCanvas.States.ContainerStates](RichCanvas.States.ContainerStates.md)  
Assembly: RichCanvas.dll  

Defines a new state used when dragging action happens on <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>.

```csharp
public class DraggingContainerState : ContainerState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ContainerState](RichCanvas.States.ContainerStates.ContainerState.md) ← 
[DraggingContainerState](RichCanvas.States.ContainerStates.DraggingContainerState.md)

#### Inherited Members

[ContainerState.Container](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_Container), 
[ContainerState.Enter\(\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_Enter), 
[ContainerState.ReEnter\(\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_ReEnter), 
[ContainerState.Exit\(\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_Exit), 
[ContainerState.HandleMouseDown\(MouseButtonEventArgs\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_HandleMouseDown\_System\_Windows\_Input\_MouseButtonEventArgs\_), 
[ContainerState.HandleMouseMove\(MouseEventArgs\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_HandleMouseMove\_System\_Windows\_Input\_MouseEventArgs\_), 
[ContainerState.HandleMouseUp\(MouseButtonEventArgs\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_HandleMouseUp\_System\_Windows\_Input\_MouseButtonEventArgs\_), 
[ContainerState.PushState\(ContainerState\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_PushState\_RichCanvas\_States\_ContainerStates\_ContainerState\_), 
[ContainerState.PopState\(\)](RichCanvas.States.ContainerStates.ContainerState.md\#RichCanvas\_States\_ContainerStates\_ContainerState\_PopState), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_States_ContainerStates_DraggingContainerState__ctor_RichCanvas_RichCanvasContainer_"></a> DraggingContainerState\(RichCanvasContainer\)

Initializes a new <xref href="RichCanvas.States.ContainerStates.DraggingContainerState" data-throw-if-not-resolved="false"></xref>.

```csharp
public DraggingContainerState(RichCanvasContainer container)
```

#### Parameters

`container` [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

Owner of the state.

## Methods

### <a id="RichCanvas_States_ContainerStates_DraggingContainerState_Enter"></a> Enter\(\)

Called whenever <xref href="RichCanvas.RichCanvasContainer.PushState(RichCanvas.States.ContainerStates.ContainerState)" data-throw-if-not-resolved="false"></xref> is called (becomes the <xref href="RichCanvas.RichCanvasContainer.CurrentState" data-throw-if-not-resolved="false"></xref>).
<br />
Note: <i>Used to initialize the State before any input is processed by it.</i>

```csharp
public override void Enter()
```

### <a id="RichCanvas_States_ContainerStates_DraggingContainerState_HandleMouseMove_System_Windows_Input_MouseEventArgs_"></a> HandleMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_States_ContainerStates_DraggingContainerState_HandleMouseUp_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseUp\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseUp" data-throw-if-not-resolved="false"></xref> routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseUp(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that the mouse button was released.

