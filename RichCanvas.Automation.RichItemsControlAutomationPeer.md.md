# <a id="RichCanvas_Automation_RichItemsControlAutomationPeer"></a> Class RichItemsControlAutomationPeer

Namespace: [RichCanvas.Automation](RichCanvas.Automation.md)  
Assembly: RichCanvas.dll  

Exposes the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> to UI Automation project.

```csharp
public class RichItemsControlAutomationPeer : SelectorAutomationPeer, IItemContainerProvider, ISelectionProvider, IValueProvider, IScrollProvider
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[AutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer) ← 
[UIElementAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer) ← 
[FrameworkElementAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.frameworkelementautomationpeer) ← 
[ItemsControlAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer) ← 
[SelectorAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectorautomationpeer) ← 
[RichItemsControlAutomationPeer](RichCanvas.Automation.RichItemsControlAutomationPeer.md)

#### Implements

[IItemContainerProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.iitemcontainerprovider), 
[ISelectionProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.iselectionprovider), 
[IValueProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.ivalueprovider), 
[IScrollProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.iscrollprovider)

#### Inherited Members

[SelectorAutomationPeer.GetAutomationControlTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectorautomationpeer.getautomationcontroltypecore), 
[SelectorAutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectorautomationpeer.getpattern), 
[ItemsControlAutomationPeer.CreateItemAutomationPeer\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer.createitemautomationpeer), 
[ItemsControlAutomationPeer.FindOrCreateItemAutomationPeer\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer.findorcreateitemautomationpeer), 
[ItemsControlAutomationPeer.GetChildrenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer.getchildrencore), 
[ItemsControlAutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer.getpattern), 
[ItemsControlAutomationPeer.IsVirtualized](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemscontrolautomationpeer.isvirtualized), 
[FrameworkElementAutomationPeer.GetAutomationIdCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.frameworkelementautomationpeer.getautomationidcore), 
[FrameworkElementAutomationPeer.GetHelpTextCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.frameworkelementautomationpeer.gethelptextcore), 
[FrameworkElementAutomationPeer.GetNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.frameworkelementautomationpeer.getnamecore), 
[UIElementAutomationPeer.CreatePeerForElement\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.createpeerforelement), 
[UIElementAutomationPeer.FromElement\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.fromelement), 
[UIElementAutomationPeer.GetAcceleratorKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getacceleratorkeycore), 
[UIElementAutomationPeer.GetAccessKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getaccesskeycore), 
[UIElementAutomationPeer.GetAutomationControlTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getautomationcontroltypecore), 
[UIElementAutomationPeer.GetAutomationIdCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getautomationidcore), 
[UIElementAutomationPeer.GetBoundingRectangleCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getboundingrectanglecore), 
[UIElementAutomationPeer.GetChildrenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getchildrencore), 
[UIElementAutomationPeer.GetClassNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getclassnamecore), 
[UIElementAutomationPeer.GetClickablePointCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getclickablepointcore), 
[UIElementAutomationPeer.GetHeadingLevelCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getheadinglevelcore), 
[UIElementAutomationPeer.GetHelpTextCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.gethelptextcore), 
[UIElementAutomationPeer.GetItemStatusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getitemstatuscore), 
[UIElementAutomationPeer.GetItemTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getitemtypecore), 
[UIElementAutomationPeer.GetLabeledByCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getlabeledbycore), 
[UIElementAutomationPeer.GetLiveSettingCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getlivesettingcore), 
[UIElementAutomationPeer.GetNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getnamecore), 
[UIElementAutomationPeer.GetOrientationCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getorientationcore), 
[UIElementAutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getpattern), 
[UIElementAutomationPeer.GetPositionInSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getpositioninsetcore), 
[UIElementAutomationPeer.GetSizeOfSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.getsizeofsetcore), 
[UIElementAutomationPeer.HasKeyboardFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.haskeyboardfocuscore), 
[UIElementAutomationPeer.IsContentElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.iscontentelementcore), 
[UIElementAutomationPeer.IsControlElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.iscontrolelementcore), 
[UIElementAutomationPeer.IsDialogCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.isdialogcore), 
[UIElementAutomationPeer.IsEnabledCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.isenabledcore), 
[UIElementAutomationPeer.IsKeyboardFocusableCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.iskeyboardfocusablecore), 
[UIElementAutomationPeer.IsOffscreenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.isoffscreencore), 
[UIElementAutomationPeer.IsPasswordCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.ispasswordcore), 
[UIElementAutomationPeer.IsRequiredForFormCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.isrequiredforformcore), 
[UIElementAutomationPeer.SetFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.setfocuscore), 
[UIElementAutomationPeer.Owner](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.uielementautomationpeer.owner), 
[AutomationPeer.GetAcceleratorKey\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getacceleratorkey), 
[AutomationPeer.GetAcceleratorKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getacceleratorkeycore), 
[AutomationPeer.GetAccessKey\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getaccesskey), 
[AutomationPeer.GetAccessKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getaccesskeycore), 
[AutomationPeer.GetAutomationControlType\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getautomationcontroltype), 
[AutomationPeer.GetAutomationControlTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getautomationcontroltypecore), 
[AutomationPeer.GetAutomationId\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getautomationid), 
[AutomationPeer.GetAutomationIdCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getautomationidcore), 
[AutomationPeer.GetBoundingRectangle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getboundingrectangle), 
[AutomationPeer.GetBoundingRectangleCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getboundingrectanglecore), 
[AutomationPeer.GetChildren\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getchildren), 
[AutomationPeer.GetChildrenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getchildrencore), 
[AutomationPeer.GetClassName\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getclassname), 
[AutomationPeer.GetClassNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getclassnamecore), 
[AutomationPeer.GetClickablePoint\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getclickablepoint), 
[AutomationPeer.GetClickablePointCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getclickablepointcore), 
[AutomationPeer.GetControlledPeers\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getcontrolledpeers), 
[AutomationPeer.GetControlledPeersCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getcontrolledpeerscore), 
[AutomationPeer.GetHeadingLevel\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getheadinglevel), 
[AutomationPeer.GetHeadingLevelCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getheadinglevelcore), 
[AutomationPeer.GetHelpText\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.gethelptext), 
[AutomationPeer.GetHelpTextCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.gethelptextcore), 
[AutomationPeer.GetHostRawElementProviderCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.gethostrawelementprovidercore), 
[AutomationPeer.GetItemStatus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getitemstatus), 
[AutomationPeer.GetItemStatusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getitemstatuscore), 
[AutomationPeer.GetItemType\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getitemtype), 
[AutomationPeer.GetItemTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getitemtypecore), 
[AutomationPeer.GetLabeledBy\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlabeledby), 
[AutomationPeer.GetLabeledByCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlabeledbycore), 
[AutomationPeer.GetLiveSetting\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlivesetting), 
[AutomationPeer.GetLiveSettingCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlivesettingcore), 
[AutomationPeer.GetLocalizedControlType\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlocalizedcontroltype), 
[AutomationPeer.GetLocalizedControlTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getlocalizedcontroltypecore), 
[AutomationPeer.GetName\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getname), 
[AutomationPeer.GetNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getnamecore), 
[AutomationPeer.GetOrientation\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getorientation), 
[AutomationPeer.GetOrientationCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getorientationcore), 
[AutomationPeer.GetParent\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getparent), 
[AutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getpattern), 
[AutomationPeer.GetPeerFromPoint\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getpeerfrompoint), 
[AutomationPeer.GetPeerFromPointCore\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getpeerfrompointcore), 
[AutomationPeer.GetPositionInSet\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getpositioninset), 
[AutomationPeer.GetPositionInSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getpositioninsetcore), 
[AutomationPeer.GetSizeOfSet\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getsizeofset), 
[AutomationPeer.GetSizeOfSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.getsizeofsetcore), 
[AutomationPeer.HasKeyboardFocus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.haskeyboardfocus), 
[AutomationPeer.HasKeyboardFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.haskeyboardfocuscore), 
[AutomationPeer.InvalidatePeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.invalidatepeer), 
[AutomationPeer.IsContentElement\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iscontentelement), 
[AutomationPeer.IsContentElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iscontentelementcore), 
[AutomationPeer.IsControlElement\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iscontrolelement), 
[AutomationPeer.IsControlElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iscontrolelementcore), 
[AutomationPeer.IsDialog\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isdialog), 
[AutomationPeer.IsDialogCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isdialogcore), 
[AutomationPeer.IsEnabled\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isenabled), 
[AutomationPeer.IsEnabledCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isenabledcore), 
[AutomationPeer.IsKeyboardFocusable\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iskeyboardfocusable), 
[AutomationPeer.IsKeyboardFocusableCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.iskeyboardfocusablecore), 
[AutomationPeer.IsOffscreen\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isoffscreen), 
[AutomationPeer.IsOffscreenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isoffscreencore), 
[AutomationPeer.IsPassword\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.ispassword), 
[AutomationPeer.IsPasswordCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.ispasswordcore), 
[AutomationPeer.IsRequiredForForm\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isrequiredforform), 
[AutomationPeer.IsRequiredForFormCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.isrequiredforformcore), 
[AutomationPeer.ListenerExists\(AutomationEvents\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.listenerexists), 
[AutomationPeer.PeerFromProvider\(IRawElementProviderSimple\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.peerfromprovider), 
[AutomationPeer.ProviderFromPeer\(AutomationPeer\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.providerfrompeer), 
[AutomationPeer.RaiseAsyncContentLoadedEvent\(AsyncContentLoadedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.raiseasynccontentloadedevent), 
[AutomationPeer.RaiseAutomationEvent\(AutomationEvents\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.raiseautomationevent), 
[AutomationPeer.RaiseNotificationEvent\(AutomationNotificationKind, AutomationNotificationProcessing, string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.raisenotificationevent), 
[AutomationPeer.RaisePropertyChangedEvent\(AutomationProperty, object, object\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.raisepropertychangedevent), 
[AutomationPeer.ResetChildrenCache\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.resetchildrencache), 
[AutomationPeer.SetFocus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.setfocus), 
[AutomationPeer.SetFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.setfocuscore), 
[AutomationPeer.EventsSource](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.eventssource), 
[AutomationPeer.IsHwndHost](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer.ishwndhost), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer__ctor_RichCanvas_RichCanvas_"></a> RichItemsControlAutomationPeer\(RichCanvas\)

Initializes a new <xref href="RichCanvas.Automation.RichItemsControlAutomationPeer" data-throw-if-not-resolved="false"></xref>.

```csharp
public RichItemsControlAutomationPeer(RichCanvas owner)
```

#### Parameters

`owner` [RichCanvas](RichCanvas.RichCanvas.md)

## Properties

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_HorizontalScrollPercent"></a> HorizontalScrollPercent

Gets associated <xref href="RichCanvas.RichCanvas.HorizontalOffset" data-throw-if-not-resolved="false"></xref> value.

```csharp
public double HorizontalScrollPercent { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_HorizontalViewSize"></a> HorizontalViewSize

Gets associated <xref href="RichCanvas.RichCanvas.ViewportSize" data-throw-if-not-resolved="false"></xref>.Width value.

```csharp
public double HorizontalViewSize { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_HorizontallyScrollable"></a> HorizontallyScrollable

Gets a value that indicates whether the control can scroll horizontally.
<br />
Returns: Always true.

```csharp
public bool HorizontallyScrollable { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_IsReadOnly"></a> IsReadOnly

Gets a value that specifies whether the value of a control is read-only.

```csharp
public bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_OwnerItemsControl"></a> OwnerItemsControl

Gets the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="RichCanvas.Automation.RichItemsControlAutomationPeer" data-throw-if-not-resolved="false"></xref>.

```csharp
protected RichCanvas OwnerItemsControl { get; }
```

#### Property Value

 [RichCanvas](RichCanvas.RichCanvas.md)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_Value"></a> Value

Gets the serialized json value of <xref href="RichCanvas.Automation.ControlInformations.RichItemsControlData" data-throw-if-not-resolved="false"></xref> containing data about the associated <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.

```csharp
public string Value { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_VerticalScrollPercent"></a> VerticalScrollPercent

Gets associated <xref href="RichCanvas.RichCanvas.VerticalOffset" data-throw-if-not-resolved="false"></xref> value.

```csharp
public double VerticalScrollPercent { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_VerticalViewSize"></a> VerticalViewSize

Gets associated <xref href="RichCanvas.RichCanvas.ViewportSize" data-throw-if-not-resolved="false"></xref>.Height value.

```csharp
public double VerticalViewSize { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_VerticallyScrollable"></a> VerticallyScrollable

Gets a value that indicates whether the control can scroll vertically.
<br />
Returns: Always true.

```csharp
public bool VerticallyScrollable { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_CreateItemAutomationPeer_System_Object_"></a> CreateItemAutomationPeer\(object\)

When overridden in a derived class, creates a new instance of the <xref href="System.Windows.Automation.Peers.ItemAutomationPeer" data-throw-if-not-resolved="false"></xref> for a data item in the <xref href="System.Windows.Controls.ItemsControl.Items" data-throw-if-not-resolved="false"></xref> collection of this <xref href="System.Windows.Controls.ItemsControl" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override ItemAutomationPeer CreateItemAutomationPeer(object item)
```

#### Parameters

`item` [object](https://learn.microsoft.com/dotnet/api/system.object)

The data item that is associated with this <xref href="System.Windows.Automation.Peers.ItemAutomationPeer" data-throw-if-not-resolved="false"></xref>.

#### Returns

 [ItemAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer)

The new <xref href="System.Windows.Automation.Peers.ItemAutomationPeer" data-throw-if-not-resolved="false"></xref> created.

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_GetAutomationControlTypeCore"></a> GetAutomationControlTypeCore\(\)

Gets the control type for the <xref href="System.Windows.Controls.Primitives.Selector" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="System.Windows.Automation.Peers.SelectorAutomationPeer" data-throw-if-not-resolved="false"></xref>. This method is called by <xref href="System.Windows.Automation.Peers.AutomationPeer.GetAutomationControlType" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override AutomationControlType GetAutomationControlTypeCore()
```

#### Returns

 [AutomationControlType](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationcontroltype)

The <xref href="System.Windows.Automation.Peers.AutomationControlType.List" data-throw-if-not-resolved="false"></xref> enumeration value.

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_GetClassNameCore"></a> GetClassNameCore\(\)

Gets the name of the <xref href="System.Windows.UIElement" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="System.Windows.Automation.Peers.UIElementAutomationPeer" data-throw-if-not-resolved="false"></xref>. This method is called by <xref href="System.Windows.Automation.Peers.AutomationPeer.GetClassName" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override string GetClassNameCore()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

An <xref href="System.String.Empty" data-throw-if-not-resolved="false"></xref> string.

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_GetPattern_System_Windows_Automation_Peers_PatternInterface_"></a> GetPattern\(PatternInterface\)

Gets the control pattern for the <xref href="System.Windows.Controls.Primitives.Selector" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="System.Windows.Automation.Peers.SelectorAutomationPeer" data-throw-if-not-resolved="false"></xref>.

```csharp
public override object GetPattern(PatternInterface patternInterface)
```

#### Parameters

`patternInterface` [PatternInterface](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.patterninterface)

A value in the enumeration.

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

If <code class="paramref">patternInterface</code> is <xref href="System.Windows.Automation.Peers.PatternInterface.Selection" data-throw-if-not-resolved="false"></xref>, this method returns a pointer to the current instance; otherwise <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null">null</a>.

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_Scroll_System_Windows_Automation_ScrollAmount_System_Windows_Automation_ScrollAmount_"></a> Scroll\(ScrollAmount, ScrollAmount\)

Scrolls the visible region of the content area horizontally and vertically.
<br />
Using <xref href="RichCanvas.Automation.RichItemsControlAutomationPeer.OwnerItemsControl" data-throw-if-not-resolved="false"></xref> implementation of <xref href="System.Windows.Controls.Primitives.IScrollInfo" data-throw-if-not-resolved="false"></xref>.

```csharp
public void Scroll(ScrollAmount horizontalAmount, ScrollAmount verticalAmount)
```

#### Parameters

`horizontalAmount` [ScrollAmount](https://learn.microsoft.com/dotnet/api/system.windows.automation.scrollamount)

`verticalAmount` [ScrollAmount](https://learn.microsoft.com/dotnet/api/system.windows.automation.scrollamount)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_SetScrollPercent_System_Double_System_Double_"></a> SetScrollPercent\(double, double\)

Sets the amount of vertical and horizontal offset on the <xref href="RichCanvas.Automation.RichItemsControlAutomationPeer.OwnerItemsControl" data-throw-if-not-resolved="false"></xref>.

```csharp
public void SetScrollPercent(double horizontalPercent, double verticalPercent)
```

#### Parameters

`horizontalPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`verticalPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_Automation_RichItemsControlAutomationPeer_SetValue_System_String_"></a> SetValue\(string\)

Sets the value of a control.

```csharp
public void SetValue(string value)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

The value to set. The provider is responsible for converting the value to the appropriate data type.

#### Exceptions

 [InvalidOperationException](https://learn.microsoft.com/dotnet/api/system.invalidoperationexception)

If locale-specific information is passed to a control in an incorrect format such as an incorrectly formatted date.

 [ArgumentException](https://learn.microsoft.com/dotnet/api/system.argumentexception)

If a new value cannot be converted from a string to a format the control recognizes.

 [ElementNotEnabledException](https://learn.microsoft.com/dotnet/api/system.windows.automation.elementnotenabledexception)

When an attempt is made to manipulate a control that is not enabled.

