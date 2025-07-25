# <a id="RichCanvas_States_ContainerStates_ContainerState"></a> Class ContainerState

Namespace: [RichCanvas.States.ContainerStates](RichCanvas.States.ContainerStates.md)  
Assembly: RichCanvas.dll  

The base class for <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> states.

```csharp
public abstract class ContainerState
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ContainerState](RichCanvas.States.ContainerStates.ContainerState.md)

#### Derived

[ContainerDefaultState](RichCanvas.States.ContainerStates.ContainerDefaultState.md), 
[DraggingContainerState](RichCanvas.States.ContainerStates.DraggingContainerState.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_States_ContainerStates_ContainerState__ctor_RichCanvas_RichCanvasContainer_"></a> ContainerState\(RichCanvasContainer\)

Constructs a new <xref href="RichCanvas.States.ContainerStates.ContainerState" data-throw-if-not-resolved="false"></xref>.

```csharp
public ContainerState(RichCanvasContainer container)
```

#### Parameters

`container` [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

The owner of the state.

## Properties

### <a id="RichCanvas_States_ContainerStates_ContainerState_Container"></a> Container

The owner of the state.

```csharp
protected RichCanvasContainer Container { get; }
```

#### Property Value

 [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

## Methods

### <a id="RichCanvas_States_ContainerStates_ContainerState_Enter"></a> Enter\(\)

Called whenever <xref href="RichCanvas.RichCanvasContainer.PushState(RichCanvas.States.ContainerStates.ContainerState)" data-throw-if-not-resolved="false"></xref> is called (becomes the <xref href="RichCanvas.RichCanvasContainer.CurrentState" data-throw-if-not-resolved="false"></xref>).
<br />
Note: <i>Used to initialize the State before any input is processed by it.</i>

```csharp
public virtual void Enter()
```

### <a id="RichCanvas_States_ContainerStates_ContainerState_Exit"></a> Exit\(\)

Called whenever <xref href="RichCanvas.RichCanvasContainer.PopState" data-throw-if-not-resolved="false"></xref> is called.

```csharp
public virtual void Exit()
```

### <a id="RichCanvas_States_ContainerStates_ContainerState_HandleMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

### <a id="RichCanvas_States_ContainerStates_ContainerState_HandleMouseMove_System_Windows_Input_MouseEventArgs_"></a> HandleMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_States_ContainerStates_ContainerState_HandleMouseUp_System_Windows_Input_MouseButtonEventArgs_"></a> HandleMouseUp\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseUp" data-throw-if-not-resolved="false"></xref> routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
public virtual void HandleMouseUp(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that the mouse button was released.

### <a id="RichCanvas_States_ContainerStates_ContainerState_PopState"></a> PopState\(\)

Pops the current state from the stack.

```csharp
public virtual void PopState()
```

### <a id="RichCanvas_States_ContainerStates_ContainerState_PushState_RichCanvas_States_ContainerStates_ContainerState_"></a> PushState\(ContainerState\)

Pushes a new state into the stack.

```csharp
public virtual void PushState(ContainerState state)
```

#### Parameters

`state` [ContainerState](RichCanvas.States.ContainerStates.ContainerState.md)

The new state.

### <a id="RichCanvas_States_ContainerStates_ContainerState_ReEnter"></a> ReEnter\(\)

Called whenever <xref href="RichCanvas.RichCanvasContainer.PopState" data-throw-if-not-resolved="false"></xref> is called.
<br />
Note: <i>Used whenever a state switch happens in order to update the state which was suspended.</i>

```csharp
public virtual void ReEnter()
```

