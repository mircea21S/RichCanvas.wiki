# <a id="RichCanvas_Helpers_VisualHelper"></a> Class VisualHelper

Namespace: [RichCanvas.Helpers](RichCanvas.Helpers.md)  
Assembly: RichCanvas.dll  

Helper wrapper on <xref href="System.Windows.Media.VisualTreeHelper" data-throw-if-not-resolved="false"></xref>

```csharp
public static class VisualHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VisualHelper](RichCanvas.Helpers.VisualHelper.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="RichCanvas_Helpers_VisualHelper_GetParentContainer_System_Windows_DependencyObject_"></a> GetParentContainer\(DependencyObject\)

Gets <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> parent of <code class="paramref">d</code>

```csharp
public static RichCanvasContainer GetParentContainer(DependencyObject d)
```

#### Parameters

`d` [DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject)

#### Returns

 [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

### <a id="RichCanvas_Helpers_VisualHelper_HasScrollBarParent_System_Windows_DependencyObject_"></a> HasScrollBarParent\(DependencyObject\)

Checks whether <code class="paramref">reference</code> has <xref href="System.Windows.Controls.Primitives.ScrollBar" data-throw-if-not-resolved="false"></xref> parent

```csharp
public static bool HasScrollBarParent(DependencyObject reference)
```

#### Parameters

`reference` [DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

