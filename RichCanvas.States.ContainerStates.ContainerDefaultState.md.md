# <a id="RichCanvas_States_ContainerStates_ContainerDefaultState"></a> Class ContainerDefaultState

Namespace: [RichCanvas.States.ContainerStates](RichCanvas.States.ContainerStates.md)  
Assembly: RichCanvas.dll  

Defines the state called by <xref href="RichCanvas.RichCanvasContainer.GetDefaultState" data-throw-if-not-resolved="false"></xref>.
<br />
Note: <i>Used for orchestrating all states interactions with <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>.</i>

```csharp
public class ContainerDefaultState : ContainerState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ContainerState](RichCanvas.States.ContainerStates.ContainerState.md) ← 
[ContainerDefaultState](RichCanvas.States.ContainerStates.ContainerDefaultState.md)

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

### <a id="RichCanvas_States_ContainerStates_ContainerDefaultState__ctor_RichCanvas_RichCanvasContainer_"></a> ContainerDefaultState\(RichCanvasContainer\)

Initializes a new <xref href="RichCanvas.States.ContainerStates.ContainerDefaultState" data-throw-if-not-resolved="false"></xref>.

```csharp
public ContainerDefaultState(RichCanvasContainer container)
```

#### Parameters

`container` [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

Owner of the state.

## Methods

### <a id="RichCanvas_States_ContainerStates_ContainerDefaultState_HandleMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public override void HandleMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

