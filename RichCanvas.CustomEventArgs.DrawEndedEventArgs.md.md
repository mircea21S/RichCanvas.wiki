# <a id="RichCanvas_CustomEventArgs_DrawEndedEventArgs"></a> Class DrawEndedEventArgs

Namespace: [RichCanvas.CustomEventArgs](RichCanvas.CustomEventArgs.md)  
Assembly: RichCanvas.dll  

Arguments for the <xref href="RichCanvas.RichCanvas.DrawingEnded" data-throw-if-not-resolved="false"></xref> routed event.

```csharp
public class DrawEndedEventArgs
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DrawEndedEventArgs](RichCanvas.CustomEventArgs.DrawEndedEventArgs.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_CustomEventArgs_DrawEndedEventArgs__ctor_System_Object_System_Windows_Point_"></a> DrawEndedEventArgs\(object, Point\)

Initializes new <xref href="RichCanvas.CustomEventArgs.DrawEndedEventArgs" data-throw-if-not-resolved="false"></xref>.

```csharp
public DrawEndedEventArgs(object dataContext, Point drawEndedMousePosition)
```

#### Parameters

`dataContext` [object](https://learn.microsoft.com/dotnet/api/system.object)

DataContext of the last drawn <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>'s Content

`drawEndedMousePosition` [Point](https://learn.microsoft.com/dotnet/api/system.windows.point)

Mouse position where drawing has ended.

## Properties

### <a id="RichCanvas_CustomEventArgs_DrawEndedEventArgs_DataContext"></a> DataContext

Gets the DataContext of the last drawn <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>'s Content.

```csharp
public object DataContext { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="RichCanvas_CustomEventArgs_DrawEndedEventArgs_DrawEndedMousePosition"></a> DrawEndedMousePosition

Gets mouse position where drawing has ended.

```csharp
public Point DrawEndedMousePosition { get; }
```

#### Property Value

 [Point](https://learn.microsoft.com/dotnet/api/system.windows.point)

