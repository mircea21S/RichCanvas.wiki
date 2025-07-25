# <a id="RichCanvas_Automation_RichItemContainerAutomationPeer"></a> Class RichItemContainerAutomationPeer

Namespace: [RichCanvas.Automation](RichCanvas.Automation.md)  
Assembly: RichCanvas.dll  

Exposes the <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> to UI Automation project.

```csharp
public class RichItemContainerAutomationPeer : SelectorItemAutomationPeer, IVirtualizedItemProvider, ISelectionItemProvider, IValueProvider
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[AutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer) ← 
[ItemAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer) ← 
[SelectorItemAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectoritemautomationpeer) ← 
[RichItemContainerAutomationPeer](RichCanvas.Automation.RichItemContainerAutomationPeer.md)

#### Implements

[IVirtualizedItemProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.ivirtualizeditemprovider), 
[ISelectionItemProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.iselectionitemprovider), 
[IValueProvider](https://learn.microsoft.com/dotnet/api/system.windows.automation.provider.ivalueprovider)

#### Inherited Members

[SelectorItemAutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectoritemautomationpeer.getpattern), 
[ItemAutomationPeer.GetAcceleratorKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getacceleratorkeycore), 
[ItemAutomationPeer.GetAccessKeyCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getaccesskeycore), 
[ItemAutomationPeer.GetAutomationIdCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getautomationidcore), 
[ItemAutomationPeer.GetBoundingRectangleCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getboundingrectanglecore), 
[ItemAutomationPeer.GetChildrenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getchildrencore), 
[ItemAutomationPeer.GetClickablePointCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getclickablepointcore), 
[ItemAutomationPeer.GetHeadingLevelCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getheadinglevelcore), 
[ItemAutomationPeer.GetHelpTextCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.gethelptextcore), 
[ItemAutomationPeer.GetItemStatusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getitemstatuscore), 
[ItemAutomationPeer.GetItemTypeCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getitemtypecore), 
[ItemAutomationPeer.GetLabeledByCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getlabeledbycore), 
[ItemAutomationPeer.GetLiveSettingCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getlivesettingcore), 
[ItemAutomationPeer.GetNameCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getnamecore), 
[ItemAutomationPeer.GetOrientationCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getorientationcore), 
[ItemAutomationPeer.GetPattern\(PatternInterface\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getpattern), 
[ItemAutomationPeer.GetPositionInSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getpositioninsetcore), 
[ItemAutomationPeer.GetSizeOfSetCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.getsizeofsetcore), 
[ItemAutomationPeer.HasKeyboardFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.haskeyboardfocuscore), 
[ItemAutomationPeer.IsContentElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.iscontentelementcore), 
[ItemAutomationPeer.IsControlElementCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.iscontrolelementcore), 
[ItemAutomationPeer.IsDialogCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.isdialogcore), 
[ItemAutomationPeer.IsEnabledCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.isenabledcore), 
[ItemAutomationPeer.IsKeyboardFocusableCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.iskeyboardfocusablecore), 
[ItemAutomationPeer.IsOffscreenCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.isoffscreencore), 
[ItemAutomationPeer.IsPasswordCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.ispasswordcore), 
[ItemAutomationPeer.IsRequiredForFormCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.isrequiredforformcore), 
[ItemAutomationPeer.SetFocusCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.setfocuscore), 
[ItemAutomationPeer.Item](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.item), 
[ItemAutomationPeer.ItemsControlAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.itemautomationpeer.itemscontrolautomationpeer), 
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

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer__ctor_System_Object_System_Windows_Automation_Peers_SelectorAutomationPeer_"></a> RichItemContainerAutomationPeer\(object, SelectorAutomationPeer\)

Initializes a new <xref href="RichCanvas.Automation.RichItemContainerAutomationPeer" data-throw-if-not-resolved="false"></xref> for a <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> in <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.Items collection.

```csharp
public RichItemContainerAutomationPeer(object item, SelectorAutomationPeer itemsControlAutomationPeer)
```

#### Parameters

`item` [object](https://learn.microsoft.com/dotnet/api/system.object)

The data item associated with a <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> inside a <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>

`itemsControlAutomationPeer` [SelectorAutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.selectorautomationpeer)

Owner <xref href="RichCanvas.Automation.RichItemsControlAutomationPeer" data-throw-if-not-resolved="false"></xref>

## Properties

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_Container"></a> Container

Gets the <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="RichCanvas.Automation.RichItemContainerAutomationPeer" data-throw-if-not-resolved="false"></xref>.

```csharp
protected RichCanvasContainer Container { get; }
```

#### Property Value

 [RichCanvasContainer](RichCanvas.RichCanvasContainer.md)

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_IsReadOnly"></a> IsReadOnly

Gets a value that specifies whether the value of a control is read-only.

```csharp
public bool IsReadOnly { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_OwnerItemsControl"></a> OwnerItemsControl

Gets the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> that is associated with this <xref href="RichCanvas.Automation.RichItemContainerAutomationPeer" data-throw-if-not-resolved="false"></xref>.

```csharp
protected RichCanvas OwnerItemsControl { get; }
```

#### Property Value

 [RichCanvas](RichCanvas.RichCanvas.md)

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_Value"></a> Value

Gets the serialized json value of <xref href="RichCanvas.Automation.ControlInformations.RichItemContainerData" data-throw-if-not-resolved="false"></xref> containing data about the associated <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>.

```csharp
public string Value { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_GetAutomationControlTypeCore"></a> GetAutomationControlTypeCore\(\)

When overridden in a derived class, is called by <xref href="System.Windows.Automation.Peers.AutomationPeer.GetAutomationControlType" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override AutomationControlType GetAutomationControlTypeCore()
```

#### Returns

 [AutomationControlType](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationcontroltype)

The control type.

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_GetClassNameCore"></a> GetClassNameCore\(\)

When overridden in a derived class, is called by <xref href="System.Windows.Automation.Peers.AutomationPeer.GetClassName" data-throw-if-not-resolved="false"></xref>.

```csharp
protected override string GetClassNameCore()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

The class name.

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_GetPattern_System_Windows_Automation_Peers_PatternInterface_"></a> GetPattern\(PatternInterface\)

Gets the control pattern that is associated with the specified <xref href="System.Windows.Automation.Peers.PatternInterface" data-throw-if-not-resolved="false"></xref>.

```csharp
public override object GetPattern(PatternInterface patternInterface)
```

#### Parameters

`patternInterface` [PatternInterface](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.patterninterface)

A value in the enumeration.

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

If <code class="paramref">patternInterface</code> is <xref href="System.Windows.Automation.Peers.PatternInterface.Selection" data-throw-if-not-resolved="false"></xref>, this method returns the current instance of this <xref href="System.Windows.Automation.Peers.SelectorItemAutomationPeer" data-throw-if-not-resolved="false"></xref>.

### <a id="RichCanvas_Automation_RichItemContainerAutomationPeer_SetValue_System_String_"></a> SetValue\(string\)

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

