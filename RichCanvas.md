# <a id="RichCanvas_RichCanvas"></a> Class RichCanvas

Namespace: [RichCanvas](RichCanvas.md)  
Assembly: RichCanvas.dll  

ItemsControl hosting <xref href="RichCanvas.RichCanvasPanel" data-throw-if-not-resolved="false"></xref>

```csharp
[TemplatePart(Name = "PART_Panel", Type = typeof(Panel))]
[TemplatePart(Name = "PART_SelectionRectangle", Type = typeof(Rectangle))]
[StyleTypedProperty(Property = "SelectionRectangleStyle", StyleTargetType = typeof(Rectangle))]
public class RichCanvas : MultiSelector, IAnimatable, ISupportInitialize, IFrameworkInputElement, IInputElement, IQueryAmbient, IContainItemStorage, IAddChild, IScrollInfo
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DispatcherObject](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject) ← 
[DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject) ← 
[Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual) ← 
[UIElement](https://learn.microsoft.com/dotnet/api/system.windows.uielement) ← 
[FrameworkElement](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement) ← 
[Control](https://learn.microsoft.com/dotnet/api/system.windows.controls.control) ← 
[ItemsControl](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol) ← 
[Selector](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector) ← 
[MultiSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector) ← 
[RichCanvas](RichCanvas.RichCanvas.md)

#### Implements

[IAnimatable](https://learn.microsoft.com/dotnet/api/system.windows.media.animation.ianimatable), 
[ISupportInitialize](https://learn.microsoft.com/dotnet/api/system.componentmodel.isupportinitialize), 
[IFrameworkInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iframeworkinputelement), 
[IInputElement](https://learn.microsoft.com/dotnet/api/system.windows.iinputelement), 
[IQueryAmbient](https://learn.microsoft.com/dotnet/api/system.windows.markup.iqueryambient), 
[IContainItemStorage](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.icontainitemstorage), 
[IAddChild](https://learn.microsoft.com/dotnet/api/system.windows.markup.iaddchild), 
[IScrollInfo](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.iscrollinfo)

#### Inherited Members

[MultiSelector.BeginUpdateSelectedItems\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.beginupdateselecteditems), 
[MultiSelector.EndUpdateSelectedItems\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.endupdateselecteditems), 
[MultiSelector.SelectAll\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.selectall), 
[MultiSelector.UnselectAll\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.unselectall), 
[MultiSelector.CanSelectMultipleItems](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.canselectmultipleitems), 
[MultiSelector.IsUpdatingSelectedItems](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.isupdatingselecteditems), 
[MultiSelector.SelectedItems](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.multiselector.selecteditems), 
[Selector.IsSelectedProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.isselectedproperty), 
[Selector.IsSelectionActiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.isselectionactiveproperty), 
[Selector.IsSynchronizedWithCurrentItemProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.issynchronizedwithcurrentitemproperty), 
[Selector.SelectedEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedevent), 
[Selector.SelectedIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedindexproperty), 
[Selector.SelectedItemProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selecteditemproperty), 
[Selector.SelectedValuePathProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedvaluepathproperty), 
[Selector.SelectedValueProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedvalueproperty), 
[Selector.SelectionChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectionchangedevent), 
[Selector.UnselectedEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.unselectedevent), 
[Selector.AddSelectedHandler\(DependencyObject, RoutedEventHandler\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.addselectedhandler), 
[Selector.AddUnselectedHandler\(DependencyObject, RoutedEventHandler\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.addunselectedhandler), 
[Selector.ClearContainerForItemOverride\(DependencyObject, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.clearcontainerforitemoverride), 
[Selector.GetIsSelected\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.getisselected), 
[Selector.GetIsSelectionActive\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.getisselectionactive), 
[Selector.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.oninitialized), 
[Selector.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.oniskeyboardfocuswithinchanged), 
[Selector.OnItemsChanged\(NotifyCollectionChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.onitemschanged), 
[Selector.OnItemsSourceChanged\(IEnumerable, IEnumerable\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.onitemssourcechanged), 
[Selector.OnSelectionChanged\(SelectionChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.onselectionchanged), 
[Selector.PrepareContainerForItemOverride\(DependencyObject, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.preparecontainerforitemoverride), 
[Selector.RemoveSelectedHandler\(DependencyObject, RoutedEventHandler\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.removeselectedhandler), 
[Selector.RemoveUnselectedHandler\(DependencyObject, RoutedEventHandler\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.removeunselectedhandler), 
[Selector.SetIsSelected\(DependencyObject, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.setisselected), 
[Selector.IsSynchronizedWithCurrentItem](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.issynchronizedwithcurrentitem), 
[Selector.SelectedIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedindex), 
[Selector.SelectedItem](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selecteditem), 
[Selector.SelectedValue](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedvalue), 
[Selector.SelectedValuePath](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectedvaluepath), 
[Selector.SelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.controls.primitives.selector.selectionchanged), 
[ItemsControl.AlternationCountProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.alternationcountproperty), 
[ItemsControl.AlternationIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.alternationindexproperty), 
[ItemsControl.DisplayMemberPathProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.displaymemberpathproperty), 
[ItemsControl.GroupStyleSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.groupstyleselectorproperty), 
[ItemsControl.HasItemsProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.hasitemsproperty), 
[ItemsControl.IsGroupingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.isgroupingproperty), 
[ItemsControl.IsTextSearchCaseSensitiveProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.istextsearchcasesensitiveproperty), 
[ItemsControl.IsTextSearchEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.istextsearchenabledproperty), 
[ItemsControl.ItemBindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itembindinggroupproperty), 
[ItemsControl.ItemContainerStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemcontainerstyleproperty), 
[ItemsControl.ItemContainerStyleSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemcontainerstyleselectorproperty), 
[ItemsControl.ItemsPanelProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemspanelproperty), 
[ItemsControl.ItemsSourceProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemssourceproperty), 
[ItemsControl.ItemStringFormatProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemstringformatproperty), 
[ItemsControl.ItemTemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemtemplateproperty), 
[ItemsControl.ItemTemplateSelectorProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemtemplateselectorproperty), 
[ItemsControl.AddChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.addchild), 
[ItemsControl.AddText\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.addtext), 
[ItemsControl.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.begininit), 
[ItemsControl.ClearContainerForItemOverride\(DependencyObject, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.clearcontainerforitemoverride), 
[ItemsControl.ContainerFromElement\(ItemsControl, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.containerfromelement\#system\-windows\-controls\-itemscontrol\-containerfromelement\(system\-windows\-controls\-itemscontrol\-system\-windows\-dependencyobject\)), 
[ItemsControl.ContainerFromElement\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.containerfromelement\#system\-windows\-controls\-itemscontrol\-containerfromelement\(system\-windows\-dependencyobject\)), 
[ItemsControl.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.endinit), 
[ItemsControl.GetAlternationIndex\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.getalternationindex), 
[ItemsControl.GetContainerForItemOverride\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.getcontainerforitemoverride), 
[ItemsControl.GetItemsOwner\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.getitemsowner), 
[ItemsControl.IsItemItsOwnContainer\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.isitemitsowncontainer), 
[ItemsControl.IsItemItsOwnContainerOverride\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.isitemitsowncontaineroverride), 
[ItemsControl.ItemsControlFromItemContainer\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemscontrolfromitemcontainer), 
[ItemsControl.OnAlternationCountChanged\(int, int\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onalternationcountchanged), 
[ItemsControl.OnDisplayMemberPathChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.ondisplaymemberpathchanged), 
[ItemsControl.OnGroupStyleSelectorChanged\(GroupStyleSelector, GroupStyleSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.ongroupstyleselectorchanged), 
[ItemsControl.OnItemBindingGroupChanged\(BindingGroup, BindingGroup\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitembindinggroupchanged), 
[ItemsControl.OnItemContainerStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemcontainerstylechanged), 
[ItemsControl.OnItemContainerStyleSelectorChanged\(StyleSelector, StyleSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemcontainerstyleselectorchanged), 
[ItemsControl.OnItemsChanged\(NotifyCollectionChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemschanged), 
[ItemsControl.OnItemsPanelChanged\(ItemsPanelTemplate, ItemsPanelTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemspanelchanged), 
[ItemsControl.OnItemsSourceChanged\(IEnumerable, IEnumerable\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemssourcechanged), 
[ItemsControl.OnItemStringFormatChanged\(string, string\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemstringformatchanged), 
[ItemsControl.OnItemTemplateChanged\(DataTemplate, DataTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemtemplatechanged), 
[ItemsControl.OnItemTemplateSelectorChanged\(DataTemplateSelector, DataTemplateSelector\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onitemtemplateselectorchanged), 
[ItemsControl.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.onkeydown), 
[ItemsControl.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.ontextinput), 
[ItemsControl.PrepareContainerForItemOverride\(DependencyObject, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.preparecontainerforitemoverride), 
[ItemsControl.ShouldApplyItemContainerStyle\(DependencyObject, object\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.shouldapplyitemcontainerstyle), 
[ItemsControl.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.tostring), 
[ItemsControl.AlternationCount](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.alternationcount), 
[ItemsControl.DisplayMemberPath](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.displaymemberpath), 
[ItemsControl.GroupStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.groupstyle), 
[ItemsControl.GroupStyleSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.groupstyleselector), 
[ItemsControl.HasItems](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.hasitems), 
[ItemsControl.IsGrouping](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.isgrouping), 
[ItemsControl.IsTextSearchCaseSensitive](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.istextsearchcasesensitive), 
[ItemsControl.IsTextSearchEnabled](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.istextsearchenabled), 
[ItemsControl.ItemBindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itembindinggroup), 
[ItemsControl.ItemContainerGenerator](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemcontainergenerator), 
[ItemsControl.ItemContainerStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemcontainerstyle), 
[ItemsControl.ItemContainerStyleSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemcontainerstyleselector), 
[ItemsControl.Items](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.items), 
[ItemsControl.ItemsPanel](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemspanel), 
[ItemsControl.ItemsSource](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemssource), 
[ItemsControl.ItemStringFormat](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemstringformat), 
[ItemsControl.ItemTemplate](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemtemplate), 
[ItemsControl.ItemTemplateSelector](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.itemtemplateselector), 
[ItemsControl.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.controls.itemscontrol.logicalchildren), 
[Control.BackgroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.backgroundproperty), 
[Control.BorderBrushProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrushproperty), 
[Control.BorderThicknessProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthicknessproperty), 
[Control.FontFamilyProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamilyproperty), 
[Control.FontSizeProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsizeproperty), 
[Control.FontStretchProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretchproperty), 
[Control.FontStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyleproperty), 
[Control.FontWeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweightproperty), 
[Control.ForegroundProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foregroundproperty), 
[Control.HorizontalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignmentproperty), 
[Control.IsTabStopProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstopproperty), 
[Control.MouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclickevent), 
[Control.PaddingProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.paddingproperty), 
[Control.PreviewMouseDoubleClickEvent](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclickevent), 
[Control.TabIndexProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindexproperty), 
[Control.TemplateProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.templateproperty), 
[Control.VerticalContentAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignmentproperty), 
[Control.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.arrangeoverride), 
[Control.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.measureoverride), 
[Control.OnMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onmousedoubleclick), 
[Control.OnPreviewMouseDoubleClick\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.onpreviewmousedoubleclick), 
[Control.OnTemplateChanged\(ControlTemplate, ControlTemplate\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.ontemplatechanged), 
[Control.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tostring), 
[Control.Background](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.background), 
[Control.BorderBrush](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderbrush), 
[Control.BorderThickness](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.borderthickness), 
[Control.FontFamily](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontfamily), 
[Control.FontSize](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontsize), 
[Control.FontStretch](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstretch), 
[Control.FontStyle](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontstyle), 
[Control.FontWeight](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.fontweight), 
[Control.Foreground](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.foreground), 
[Control.HandlesScrolling](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.handlesscrolling), 
[Control.HorizontalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.horizontalcontentalignment), 
[Control.IsTabStop](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.istabstop), 
[Control.Padding](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.padding), 
[Control.TabIndex](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.tabindex), 
[Control.Template](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.template), 
[Control.VerticalContentAlignment](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.verticalcontentalignment), 
[Control.MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.mousedoubleclick), 
[Control.PreviewMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.controls.control.previewmousedoubleclick), 
[FrameworkElement.ActualHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheightproperty), 
[FrameworkElement.ActualWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidthproperty), 
[FrameworkElement.BindingGroupProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroupproperty), 
[FrameworkElement.ContextMenuClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosingevent), 
[FrameworkElement.ContextMenuOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopeningevent), 
[FrameworkElement.ContextMenuProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuproperty), 
[FrameworkElement.CursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursorproperty), 
[FrameworkElement.DataContextProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextproperty), 
[FrameworkElement.DefaultStyleKeyProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekeyproperty), 
[FrameworkElement.FlowDirectionProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirectionproperty), 
[FrameworkElement.FocusVisualStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyleproperty), 
[FrameworkElement.ForceCursorProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursorproperty), 
[FrameworkElement.HeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.heightproperty), 
[FrameworkElement.HorizontalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignmentproperty), 
[FrameworkElement.InputScopeProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscopeproperty), 
[FrameworkElement.LanguageProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.languageproperty), 
[FrameworkElement.LayoutTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransformproperty), 
[FrameworkElement.LoadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loadedevent), 
[FrameworkElement.MarginProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.marginproperty), 
[FrameworkElement.MaxHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheightproperty), 
[FrameworkElement.MaxWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidthproperty), 
[FrameworkElement.MinHeightProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheightproperty), 
[FrameworkElement.MinWidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidthproperty), 
[FrameworkElement.NameProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.nameproperty), 
[FrameworkElement.OverridesDefaultStyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyleproperty), 
[FrameworkElement.RequestBringIntoViewEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoviewevent), 
[FrameworkElement.SizeChangedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechangedevent), 
[FrameworkElement.StyleProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.styleproperty), 
[FrameworkElement.TagProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tagproperty), 
[FrameworkElement.ToolTipClosingEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosingevent), 
[FrameworkElement.ToolTipOpeningEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopeningevent), 
[FrameworkElement.ToolTipProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipproperty), 
[FrameworkElement.UnloadedEvent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloadedevent), 
[FrameworkElement.UseLayoutRoundingProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutroundingproperty), 
[FrameworkElement.VerticalAlignmentProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignmentproperty), 
[FrameworkElement.WidthProperty](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.widthproperty), 
[FrameworkElement.AddLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.addlogicalchild), 
[FrameworkElement.ApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.applytemplate), 
[FrameworkElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangecore), 
[FrameworkElement.ArrangeOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.arrangeoverride), 
[FrameworkElement.BeginInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.begininit), 
[FrameworkElement.BeginStoryboard\(Storyboard\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\)), 
[FrameworkElement.BeginStoryboard\(Storyboard, HandoffBehavior, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.beginstoryboard\#system\-windows\-frameworkelement\-beginstoryboard\(system\-windows\-media\-animation\-storyboard\-system\-windows\-media\-animation\-handoffbehavior\-system\-boolean\)), 
[FrameworkElement.BringIntoView\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview), 
[FrameworkElement.BringIntoView\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bringintoview\#system\-windows\-frameworkelement\-bringintoview\(system\-windows\-rect\)), 
[FrameworkElement.EndInit\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.endinit), 
[FrameworkElement.FindName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findname), 
[FrameworkElement.FindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.findresource), 
[FrameworkElement.GetBindingExpression\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getbindingexpression), 
[FrameworkElement.GetFlowDirection\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getflowdirection), 
[FrameworkElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getlayoutclip), 
[FrameworkElement.GetTemplateChild\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.gettemplatechild), 
[FrameworkElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getuiparentcore), 
[FrameworkElement.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.getvisualchild), 
[FrameworkElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measurecore), 
[FrameworkElement.MeasureOverride\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.measureoverride), 
[FrameworkElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.movefocus), 
[FrameworkElement.OnApplyTemplate\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onapplytemplate), 
[FrameworkElement.OnContextMenuClosing\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuclosing), 
[FrameworkElement.OnContextMenuOpening\(ContextMenuEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oncontextmenuopening), 
[FrameworkElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ongotfocus), 
[FrameworkElement.OnInitialized\(EventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.oninitialized), 
[FrameworkElement.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onpropertychanged), 
[FrameworkElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onrendersizechanged), 
[FrameworkElement.OnStyleChanged\(Style, Style\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onstylechanged), 
[FrameworkElement.OnToolTipClosing\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipclosing), 
[FrameworkElement.OnToolTipOpening\(ToolTipEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.ontooltipopening), 
[FrameworkElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.onvisualparentchanged), 
[FrameworkElement.ParentLayoutInvalidated\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parentlayoutinvalidated), 
[FrameworkElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.predictfocus), 
[FrameworkElement.RegisterName\(string, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.registername), 
[FrameworkElement.RemoveLogicalChild\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.removelogicalchild), 
[FrameworkElement.SetBinding\(DependencyProperty, string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-string\)), 
[FrameworkElement.SetBinding\(DependencyProperty, BindingBase\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setbinding\#system\-windows\-frameworkelement\-setbinding\(system\-windows\-dependencyproperty\-system\-windows\-data\-bindingbase\)), 
[FrameworkElement.SetFlowDirection\(DependencyObject, FlowDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setflowdirection), 
[FrameworkElement.SetResourceReference\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.setresourcereference), 
[FrameworkElement.TryFindResource\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tryfindresource), 
[FrameworkElement.UnregisterName\(string\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unregistername), 
[FrameworkElement.UpdateDefaultStyle\(\)](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.updatedefaultstyle), 
[FrameworkElement.ActualHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualheight), 
[FrameworkElement.ActualWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.actualwidth), 
[FrameworkElement.BindingGroup](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.bindinggroup), 
[FrameworkElement.ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenu), 
[FrameworkElement.Cursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.cursor), 
[FrameworkElement.DataContext](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontext), 
[FrameworkElement.DefaultStyleKey](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.defaultstylekey), 
[FrameworkElement.FlowDirection](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.flowdirection), 
[FrameworkElement.FocusVisualStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.focusvisualstyle), 
[FrameworkElement.ForceCursor](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.forcecursor), 
[FrameworkElement.Height](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.height), 
[FrameworkElement.HorizontalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.horizontalalignment), 
[FrameworkElement.InheritanceBehavior](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inheritancebehavior), 
[FrameworkElement.InputScope](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.inputscope), 
[FrameworkElement.IsInitialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isinitialized), 
[FrameworkElement.IsLoaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.isloaded), 
[FrameworkElement.Language](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.language), 
[FrameworkElement.LayoutTransform](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.layouttransform), 
[FrameworkElement.LogicalChildren](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.logicalchildren), 
[FrameworkElement.Margin](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.margin), 
[FrameworkElement.MaxHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxheight), 
[FrameworkElement.MaxWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.maxwidth), 
[FrameworkElement.MinHeight](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minheight), 
[FrameworkElement.MinWidth](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.minwidth), 
[FrameworkElement.Name](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.name), 
[FrameworkElement.OverridesDefaultStyle](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.overridesdefaultstyle), 
[FrameworkElement.Parent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.parent), 
[FrameworkElement.Resources](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.resources), 
[FrameworkElement.Style](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.style), 
[FrameworkElement.Tag](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tag), 
[FrameworkElement.TemplatedParent](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.templatedparent), 
[FrameworkElement.ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltip), 
[FrameworkElement.Triggers](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.triggers), 
[FrameworkElement.UseLayoutRounding](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.uselayoutrounding), 
[FrameworkElement.VerticalAlignment](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.verticalalignment), 
[FrameworkElement.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.visualchildrencount), 
[FrameworkElement.Width](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.width), 
[FrameworkElement.ContextMenuClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuclosing), 
[FrameworkElement.ContextMenuOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.contextmenuopening), 
[FrameworkElement.DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.datacontextchanged), 
[FrameworkElement.Initialized](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.initialized), 
[FrameworkElement.Loaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.loaded), 
[FrameworkElement.RequestBringIntoView](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.requestbringintoview), 
[FrameworkElement.SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sizechanged), 
[FrameworkElement.SourceUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.sourceupdated), 
[FrameworkElement.TargetUpdated](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.targetupdated), 
[FrameworkElement.ToolTipClosing](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipclosing), 
[FrameworkElement.ToolTipOpening](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.tooltipopening), 
[FrameworkElement.Unloaded](https://learn.microsoft.com/dotnet/api/system.windows.frameworkelement.unloaded), 
[UIElement.AllowDropProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdropproperty), 
[UIElement.AreAnyTouchesCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedproperty), 
[UIElement.AreAnyTouchesCapturedWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithinproperty), 
[UIElement.AreAnyTouchesDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyoverproperty), 
[UIElement.AreAnyTouchesOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesoverproperty), 
[UIElement.BitmapEffectInputProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinputproperty), 
[UIElement.BitmapEffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectproperty), 
[UIElement.CacheModeProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemodeproperty), 
[UIElement.ClipProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clipproperty), 
[UIElement.ClipToBoundsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptoboundsproperty), 
[UIElement.DragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenterevent), 
[UIElement.DragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleaveevent), 
[UIElement.DragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragoverevent), 
[UIElement.DropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dropevent), 
[UIElement.EffectProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effectproperty), 
[UIElement.FocusableProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusableproperty), 
[UIElement.GiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedbackevent), 
[UIElement.GotFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocusevent), 
[UIElement.GotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocusevent), 
[UIElement.GotMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecaptureevent), 
[UIElement.GotStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscaptureevent), 
[UIElement.GotTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcaptureevent), 
[UIElement.IsEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledproperty), 
[UIElement.IsFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocusedproperty), 
[UIElement.IsHitTestVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisibleproperty), 
[UIElement.IsKeyboardFocusedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedproperty), 
[UIElement.IsKeyboardFocusWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinproperty), 
[UIElement.IsManipulationEnabledProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabledproperty), 
[UIElement.IsMouseCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedproperty), 
[UIElement.IsMouseCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinproperty), 
[UIElement.IsMouseDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverproperty), 
[UIElement.IsMouseOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseoverproperty), 
[UIElement.IsStylusCapturedProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedproperty), 
[UIElement.IsStylusCaptureWithinProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinproperty), 
[UIElement.IsStylusDirectlyOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverproperty), 
[UIElement.IsStylusOverProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusoverproperty), 
[UIElement.IsVisibleProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisibleproperty), 
[UIElement.KeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydownevent), 
[UIElement.KeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyupevent), 
[UIElement.LostFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocusevent), 
[UIElement.LostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocusevent), 
[UIElement.LostMouseCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecaptureevent), 
[UIElement.LostStylusCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscaptureevent), 
[UIElement.LostTouchCaptureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcaptureevent), 
[UIElement.ManipulationBoundaryFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedbackevent), 
[UIElement.ManipulationCompletedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompletedevent), 
[UIElement.ManipulationDeltaEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdeltaevent), 
[UIElement.ManipulationInertiaStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastartingevent), 
[UIElement.ManipulationStartedEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartedevent), 
[UIElement.ManipulationStartingEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstartingevent), 
[UIElement.MouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedownevent), 
[UIElement.MouseEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenterevent), 
[UIElement.MouseLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleaveevent), 
[UIElement.MouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondownevent), 
[UIElement.MouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonupevent), 
[UIElement.MouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemoveevent), 
[UIElement.MouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondownevent), 
[UIElement.MouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonupevent), 
[UIElement.MouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseupevent), 
[UIElement.MouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheelevent), 
[UIElement.OpacityMaskProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymaskproperty), 
[UIElement.OpacityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacityproperty), 
[UIElement.PreviewDragEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenterevent), 
[UIElement.PreviewDragLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleaveevent), 
[UIElement.PreviewDragOverEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragoverevent), 
[UIElement.PreviewDropEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdropevent), 
[UIElement.PreviewGiveFeedbackEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedbackevent), 
[UIElement.PreviewGotKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocusevent), 
[UIElement.PreviewKeyDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydownevent), 
[UIElement.PreviewKeyUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyupevent), 
[UIElement.PreviewLostKeyboardFocusEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocusevent), 
[UIElement.PreviewMouseDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedownevent), 
[UIElement.PreviewMouseLeftButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondownevent), 
[UIElement.PreviewMouseLeftButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonupevent), 
[UIElement.PreviewMouseMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemoveevent), 
[UIElement.PreviewMouseRightButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondownevent), 
[UIElement.PreviewMouseRightButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonupevent), 
[UIElement.PreviewMouseUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseupevent), 
[UIElement.PreviewMouseWheelEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheelevent), 
[UIElement.PreviewQueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedragevent), 
[UIElement.PreviewStylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondownevent), 
[UIElement.PreviewStylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonupevent), 
[UIElement.PreviewStylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdownevent), 
[UIElement.PreviewStylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmoveevent), 
[UIElement.PreviewStylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrangeevent), 
[UIElement.PreviewStylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmoveevent), 
[UIElement.PreviewStylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrangeevent), 
[UIElement.PreviewStylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgestureevent), 
[UIElement.PreviewStylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusupevent), 
[UIElement.PreviewTextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinputevent), 
[UIElement.PreviewTouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdownevent), 
[UIElement.PreviewTouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmoveevent), 
[UIElement.PreviewTouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchupevent), 
[UIElement.QueryContinueDragEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedragevent), 
[UIElement.QueryCursorEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursorevent), 
[UIElement.RenderTransformOriginProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformoriginproperty), 
[UIElement.RenderTransformProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformproperty), 
[UIElement.SnapsToDevicePixelsProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixelsproperty), 
[UIElement.StylusButtonDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondownevent), 
[UIElement.StylusButtonUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonupevent), 
[UIElement.StylusDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdownevent), 
[UIElement.StylusEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenterevent), 
[UIElement.StylusInAirMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmoveevent), 
[UIElement.StylusInRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrangeevent), 
[UIElement.StylusLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleaveevent), 
[UIElement.StylusMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmoveevent), 
[UIElement.StylusOutOfRangeEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrangeevent), 
[UIElement.StylusSystemGestureEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgestureevent), 
[UIElement.StylusUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusupevent), 
[UIElement.TextInputEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinputevent), 
[UIElement.TouchDownEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdownevent), 
[UIElement.TouchEnterEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenterevent), 
[UIElement.TouchLeaveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleaveevent), 
[UIElement.TouchMoveEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmoveevent), 
[UIElement.TouchUpEvent](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchupevent), 
[UIElement.UidProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uidproperty), 
[UIElement.VisibilityProperty](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibilityproperty), 
[UIElement.AddHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\)), 
[UIElement.AddHandler\(RoutedEvent, Delegate, bool\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addhandler\#system\-windows\-uielement\-addhandler\(system\-windows\-routedevent\-system\-delegate\-system\-boolean\)), 
[UIElement.AddToEventRoute\(EventRoute, RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.addtoeventroute), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\)), 
[UIElement.ApplyAnimationClock\(DependencyProperty, AnimationClock, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.applyanimationclock\#system\-windows\-uielement\-applyanimationclock\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationclock\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.Arrange\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrange), 
[UIElement.ArrangeCore\(Rect\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.arrangecore), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\)), 
[UIElement.BeginAnimation\(DependencyProperty, AnimationTimeline, HandoffBehavior\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.beginanimation\#system\-windows\-uielement\-beginanimation\(system\-windows\-dependencyproperty\-system\-windows\-media\-animation\-animationtimeline\-system\-windows\-media\-animation\-handoffbehavior\)), 
[UIElement.CaptureMouse\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturemouse), 
[UIElement.CaptureStylus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturestylus), 
[UIElement.CaptureTouch\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.capturetouch), 
[UIElement.Focus\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focus), 
[UIElement.GetAnimationBaseValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getanimationbasevalue), 
[UIElement.GetLayoutClip\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getlayoutclip), 
[UIElement.GetUIParentCore\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.getuiparentcore), 
[UIElement.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[UIElement.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hittestcore\#system\-windows\-uielement\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[UIElement.InputHitTest\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputhittest), 
[UIElement.InvalidateArrange\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatearrange), 
[UIElement.InvalidateMeasure\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatemeasure), 
[UIElement.InvalidateVisual\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.invalidatevisual), 
[UIElement.Measure\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measure), 
[UIElement.MeasureCore\(Size\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.measurecore), 
[UIElement.MoveFocus\(TraversalRequest\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.movefocus), 
[UIElement.OnAccessKey\(AccessKeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onaccesskey), 
[UIElement.OnChildDesiredSizeChanged\(UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onchilddesiredsizechanged), 
[UIElement.OnCreateAutomationPeer\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oncreateautomationpeer), 
[UIElement.OnDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragenter), 
[UIElement.OnDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragleave), 
[UIElement.OnDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondragover), 
[UIElement.OnDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ondrop), 
[UIElement.OnGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongivefeedback), 
[UIElement.OnGotFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotfocus), 
[UIElement.OnGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotkeyboardfocus), 
[UIElement.OnGotMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotmousecapture), 
[UIElement.OnGotStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongotstyluscapture), 
[UIElement.OnGotTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ongottouchcapture), 
[UIElement.OnIsKeyboardFocusedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocusedchanged), 
[UIElement.OnIsKeyboardFocusWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.oniskeyboardfocuswithinchanged), 
[UIElement.OnIsMouseCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturedchanged), 
[UIElement.OnIsMouseCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousecapturewithinchanged), 
[UIElement.OnIsMouseDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onismousedirectlyoverchanged), 
[UIElement.OnIsStylusCapturedChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturedchanged), 
[UIElement.OnIsStylusCaptureWithinChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstyluscapturewithinchanged), 
[UIElement.OnIsStylusDirectlyOverChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onisstylusdirectlyoverchanged), 
[UIElement.OnKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeydown), 
[UIElement.OnKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onkeyup), 
[UIElement.OnLostFocus\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostfocus), 
[UIElement.OnLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostkeyboardfocus), 
[UIElement.OnLostMouseCapture\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlostmousecapture), 
[UIElement.OnLostStylusCapture\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onloststyluscapture), 
[UIElement.OnLostTouchCapture\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onlosttouchcapture), 
[UIElement.OnManipulationBoundaryFeedback\(ManipulationBoundaryFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationboundaryfeedback), 
[UIElement.OnManipulationCompleted\(ManipulationCompletedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationcompleted), 
[UIElement.OnManipulationDelta\(ManipulationDeltaEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationdelta), 
[UIElement.OnManipulationInertiaStarting\(ManipulationInertiaStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationinertiastarting), 
[UIElement.OnManipulationStarted\(ManipulationStartedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarted), 
[UIElement.OnManipulationStarting\(ManipulationStartingEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmanipulationstarting), 
[UIElement.OnMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousedown), 
[UIElement.OnMouseEnter\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseenter), 
[UIElement.OnMouseLeave\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleave), 
[UIElement.OnMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttondown), 
[UIElement.OnMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseleftbuttonup), 
[UIElement.OnMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousemove), 
[UIElement.OnMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttondown), 
[UIElement.OnMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouserightbuttonup), 
[UIElement.OnMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmouseup), 
[UIElement.OnMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onmousewheel), 
[UIElement.OnPreviewDragEnter\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragenter), 
[UIElement.OnPreviewDragLeave\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragleave), 
[UIElement.OnPreviewDragOver\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdragover), 
[UIElement.OnPreviewDrop\(DragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewdrop), 
[UIElement.OnPreviewGiveFeedback\(GiveFeedbackEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgivefeedback), 
[UIElement.OnPreviewGotKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewgotkeyboardfocus), 
[UIElement.OnPreviewKeyDown\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeydown), 
[UIElement.OnPreviewKeyUp\(KeyEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewkeyup), 
[UIElement.OnPreviewLostKeyboardFocus\(KeyboardFocusChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewlostkeyboardfocus), 
[UIElement.OnPreviewMouseDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousedown), 
[UIElement.OnPreviewMouseLeftButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttondown), 
[UIElement.OnPreviewMouseLeftButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseleftbuttonup), 
[UIElement.OnPreviewMouseMove\(MouseEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousemove), 
[UIElement.OnPreviewMouseRightButtonDown\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttondown), 
[UIElement.OnPreviewMouseRightButtonUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouserightbuttonup), 
[UIElement.OnPreviewMouseUp\(MouseButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmouseup), 
[UIElement.OnPreviewMouseWheel\(MouseWheelEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewmousewheel), 
[UIElement.OnPreviewQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewquerycontinuedrag), 
[UIElement.OnPreviewStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttondown), 
[UIElement.OnPreviewStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusbuttonup), 
[UIElement.OnPreviewStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusdown), 
[UIElement.OnPreviewStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinairmove), 
[UIElement.OnPreviewStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusinrange), 
[UIElement.OnPreviewStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusmove), 
[UIElement.OnPreviewStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusoutofrange), 
[UIElement.OnPreviewStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylussystemgesture), 
[UIElement.OnPreviewStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewstylusup), 
[UIElement.OnPreviewTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtextinput), 
[UIElement.OnPreviewTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchdown), 
[UIElement.OnPreviewTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchmove), 
[UIElement.OnPreviewTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onpreviewtouchup), 
[UIElement.OnQueryContinueDrag\(QueryContinueDragEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycontinuedrag), 
[UIElement.OnQueryCursor\(QueryCursorEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onquerycursor), 
[UIElement.OnRender\(DrawingContext\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrender), 
[UIElement.OnRenderSizeChanged\(SizeChangedInfo\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onrendersizechanged), 
[UIElement.OnStylusButtonDown\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttondown), 
[UIElement.OnStylusButtonUp\(StylusButtonEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusbuttonup), 
[UIElement.OnStylusDown\(StylusDownEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusdown), 
[UIElement.OnStylusEnter\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusenter), 
[UIElement.OnStylusInAirMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinairmove), 
[UIElement.OnStylusInRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusinrange), 
[UIElement.OnStylusLeave\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusleave), 
[UIElement.OnStylusMove\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusmove), 
[UIElement.OnStylusOutOfRange\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusoutofrange), 
[UIElement.OnStylusSystemGesture\(StylusSystemGestureEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylussystemgesture), 
[UIElement.OnStylusUp\(StylusEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onstylusup), 
[UIElement.OnTextInput\(TextCompositionEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontextinput), 
[UIElement.OnTouchDown\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchdown), 
[UIElement.OnTouchEnter\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchenter), 
[UIElement.OnTouchLeave\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchleave), 
[UIElement.OnTouchMove\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchmove), 
[UIElement.OnTouchUp\(TouchEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ontouchup), 
[UIElement.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.onvisualparentchanged), 
[UIElement.PredictFocus\(FocusNavigationDirection\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.predictfocus), 
[UIElement.RaiseEvent\(RoutedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.raiseevent), 
[UIElement.ReleaseAllTouchCaptures\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasealltouchcaptures), 
[UIElement.ReleaseMouseCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasemousecapture), 
[UIElement.ReleaseStylusCapture\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasestyluscapture), 
[UIElement.ReleaseTouchCapture\(TouchDevice\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.releasetouchcapture), 
[UIElement.RemoveHandler\(RoutedEvent, Delegate\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.removehandler), 
[UIElement.TranslatePoint\(Point, UIElement\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.translatepoint), 
[UIElement.UpdateLayout\(\)](https://learn.microsoft.com/dotnet/api/system.windows.uielement.updatelayout), 
[UIElement.AllowDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.allowdrop), 
[UIElement.AreAnyTouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescaptured), 
[UIElement.AreAnyTouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchescapturedwithin), 
[UIElement.AreAnyTouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesdirectlyover), 
[UIElement.AreAnyTouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.areanytouchesover), 
[UIElement.BitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffect), 
[UIElement.BitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.bitmapeffectinput), 
[UIElement.CacheMode](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cachemode), 
[UIElement.Clip](https://learn.microsoft.com/dotnet/api/system.windows.uielement.clip), 
[UIElement.ClipToBounds](https://learn.microsoft.com/dotnet/api/system.windows.uielement.cliptobounds), 
[UIElement.CommandBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.commandbindings), 
[UIElement.DesiredSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.desiredsize), 
[UIElement.Effect](https://learn.microsoft.com/dotnet/api/system.windows.uielement.effect), 
[UIElement.Focusable](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusable), 
[UIElement.HasAnimatedProperties](https://learn.microsoft.com/dotnet/api/system.windows.uielement.hasanimatedproperties), 
[UIElement.HasEffectiveKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.haseffectivekeyboardfocus), 
[UIElement.InputBindings](https://learn.microsoft.com/dotnet/api/system.windows.uielement.inputbindings), 
[UIElement.IsArrangeValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isarrangevalid), 
[UIElement.IsEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabled), 
[UIElement.IsEnabledCore](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledcore), 
[UIElement.IsFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isfocused), 
[UIElement.IsHitTestVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisible), 
[UIElement.IsInputMethodEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isinputmethodenabled), 
[UIElement.IsKeyboardFocused](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocused), 
[UIElement.IsKeyboardFocusWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithin), 
[UIElement.IsManipulationEnabled](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismanipulationenabled), 
[UIElement.IsMeasureValid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismeasurevalid), 
[UIElement.IsMouseCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecaptured), 
[UIElement.IsMouseCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithin), 
[UIElement.IsMouseDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyover), 
[UIElement.IsMouseOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismouseover), 
[UIElement.IsStylusCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscaptured), 
[UIElement.IsStylusCaptureWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithin), 
[UIElement.IsStylusDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyover), 
[UIElement.IsStylusOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusover), 
[UIElement.IsVisible](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisible), 
[UIElement.Opacity](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacity), 
[UIElement.OpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.uielement.opacitymask), 
[UIElement.PersistId](https://learn.microsoft.com/dotnet/api/system.windows.uielement.persistid), 
[UIElement.RenderSize](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendersize), 
[UIElement.RenderTransform](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransform), 
[UIElement.RenderTransformOrigin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.rendertransformorigin), 
[UIElement.SnapsToDevicePixels](https://learn.microsoft.com/dotnet/api/system.windows.uielement.snapstodevicepixels), 
[UIElement.StylusPlugIns](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusplugins), 
[UIElement.TouchesCaptured](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescaptured), 
[UIElement.TouchesCapturedWithin](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchescapturedwithin), 
[UIElement.TouchesDirectlyOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesdirectlyover), 
[UIElement.TouchesOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchesover), 
[UIElement.Uid](https://learn.microsoft.com/dotnet/api/system.windows.uielement.uid), 
[UIElement.Visibility](https://learn.microsoft.com/dotnet/api/system.windows.uielement.visibility), 
[UIElement.DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragenter), 
[UIElement.DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragleave), 
[UIElement.DragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.dragover), 
[UIElement.Drop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.drop), 
[UIElement.FocusableChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.focusablechanged), 
[UIElement.GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.givefeedback), 
[UIElement.GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotfocus), 
[UIElement.GotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotkeyboardfocus), 
[UIElement.GotMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotmousecapture), 
[UIElement.GotStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gotstyluscapture), 
[UIElement.GotTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.gottouchcapture), 
[UIElement.IsEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isenabledchanged), 
[UIElement.IsHitTestVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ishittestvisiblechanged), 
[UIElement.IsKeyboardFocusedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocusedchanged), 
[UIElement.IsKeyboardFocusWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.iskeyboardfocuswithinchanged), 
[UIElement.IsMouseCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturedchanged), 
[UIElement.IsMouseCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousecapturewithinchanged), 
[UIElement.IsMouseDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.ismousedirectlyoverchanged), 
[UIElement.IsStylusCapturedChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturedchanged), 
[UIElement.IsStylusCaptureWithinChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstyluscapturewithinchanged), 
[UIElement.IsStylusDirectlyOverChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isstylusdirectlyoverchanged), 
[UIElement.IsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.uielement.isvisiblechanged), 
[UIElement.KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keydown), 
[UIElement.KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.keyup), 
[UIElement.LayoutUpdated](https://learn.microsoft.com/dotnet/api/system.windows.uielement.layoutupdated), 
[UIElement.LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostfocus), 
[UIElement.LostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostkeyboardfocus), 
[UIElement.LostMouseCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.lostmousecapture), 
[UIElement.LostStylusCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.loststyluscapture), 
[UIElement.LostTouchCapture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.losttouchcapture), 
[UIElement.ManipulationBoundaryFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationboundaryfeedback), 
[UIElement.ManipulationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationcompleted), 
[UIElement.ManipulationDelta](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationdelta), 
[UIElement.ManipulationInertiaStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationinertiastarting), 
[UIElement.ManipulationStarted](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarted), 
[UIElement.ManipulationStarting](https://learn.microsoft.com/dotnet/api/system.windows.uielement.manipulationstarting), 
[UIElement.MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousedown), 
[UIElement.MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseenter), 
[UIElement.MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleave), 
[UIElement.MouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttondown), 
[UIElement.MouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseleftbuttonup), 
[UIElement.MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousemove), 
[UIElement.MouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttondown), 
[UIElement.MouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouserightbuttonup), 
[UIElement.MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mouseup), 
[UIElement.MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.mousewheel), 
[UIElement.PreviewDragEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragenter), 
[UIElement.PreviewDragLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragleave), 
[UIElement.PreviewDragOver](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdragover), 
[UIElement.PreviewDrop](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewdrop), 
[UIElement.PreviewGiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgivefeedback), 
[UIElement.PreviewGotKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewgotkeyboardfocus), 
[UIElement.PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeydown), 
[UIElement.PreviewKeyUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewkeyup), 
[UIElement.PreviewLostKeyboardFocus](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewlostkeyboardfocus), 
[UIElement.PreviewMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousedown), 
[UIElement.PreviewMouseLeftButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttondown), 
[UIElement.PreviewMouseLeftButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseleftbuttonup), 
[UIElement.PreviewMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousemove), 
[UIElement.PreviewMouseRightButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttondown), 
[UIElement.PreviewMouseRightButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouserightbuttonup), 
[UIElement.PreviewMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmouseup), 
[UIElement.PreviewMouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewmousewheel), 
[UIElement.PreviewQueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewquerycontinuedrag), 
[UIElement.PreviewStylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttondown), 
[UIElement.PreviewStylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusbuttonup), 
[UIElement.PreviewStylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusdown), 
[UIElement.PreviewStylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinairmove), 
[UIElement.PreviewStylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusinrange), 
[UIElement.PreviewStylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusmove), 
[UIElement.PreviewStylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusoutofrange), 
[UIElement.PreviewStylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylussystemgesture), 
[UIElement.PreviewStylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewstylusup), 
[UIElement.PreviewTextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtextinput), 
[UIElement.PreviewTouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchdown), 
[UIElement.PreviewTouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchmove), 
[UIElement.PreviewTouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.previewtouchup), 
[UIElement.QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycontinuedrag), 
[UIElement.QueryCursor](https://learn.microsoft.com/dotnet/api/system.windows.uielement.querycursor), 
[UIElement.StylusButtonDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttondown), 
[UIElement.StylusButtonUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusbuttonup), 
[UIElement.StylusDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusdown), 
[UIElement.StylusEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusenter), 
[UIElement.StylusInAirMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinairmove), 
[UIElement.StylusInRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusinrange), 
[UIElement.StylusLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusleave), 
[UIElement.StylusMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusmove), 
[UIElement.StylusOutOfRange](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusoutofrange), 
[UIElement.StylusSystemGesture](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylussystemgesture), 
[UIElement.StylusUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.stylusup), 
[UIElement.TextInput](https://learn.microsoft.com/dotnet/api/system.windows.uielement.textinput), 
[UIElement.TouchDown](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchdown), 
[UIElement.TouchEnter](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchenter), 
[UIElement.TouchLeave](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchleave), 
[UIElement.TouchMove](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchmove), 
[UIElement.TouchUp](https://learn.microsoft.com/dotnet/api/system.windows.uielement.touchup), 
[Visual.AddVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.addvisualchild), 
[Visual.FindCommonVisualAncestor\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.findcommonvisualancestor), 
[Visual.GetVisualChild\(int\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.getvisualchild), 
[Visual.HitTestCore\(GeometryHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-geometryhittestparameters\)), 
[Visual.HitTestCore\(PointHitTestParameters\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.hittestcore\#system\-windows\-media\-visual\-hittestcore\(system\-windows\-media\-pointhittestparameters\)), 
[Visual.IsAncestorOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isancestorof), 
[Visual.IsDescendantOf\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.isdescendantof), 
[Visual.OnDpiChanged\(DpiScale, DpiScale\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.ondpichanged), 
[Visual.OnVisualChildrenChanged\(DependencyObject, DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualchildrenchanged), 
[Visual.OnVisualParentChanged\(DependencyObject\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.onvisualparentchanged), 
[Visual.PointFromScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointfromscreen), 
[Visual.PointToScreen\(Point\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.pointtoscreen), 
[Visual.RemoveVisualChild\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.removevisualchild), 
[Visual.TransformToAncestor\(Visual3D\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-media3d\-visual3d\)), 
[Visual.TransformToAncestor\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtoancestor\#system\-windows\-media\-visual\-transformtoancestor\(system\-windows\-media\-visual\)), 
[Visual.TransformToDescendant\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtodescendant), 
[Visual.TransformToVisual\(Visual\)](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.transformtovisual), 
[Visual.VisualBitmapEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffect), 
[Visual.VisualBitmapEffectInput](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapeffectinput), 
[Visual.VisualBitmapScalingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualbitmapscalingmode), 
[Visual.VisualCacheMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcachemode), 
[Visual.VisualChildrenCount](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualchildrencount), 
[Visual.VisualClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualcleartypehint), 
[Visual.VisualClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualclip), 
[Visual.VisualEdgeMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualedgemode), 
[Visual.VisualEffect](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualeffect), 
[Visual.VisualOffset](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualoffset), 
[Visual.VisualOpacity](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacity), 
[Visual.VisualOpacityMask](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualopacitymask), 
[Visual.VisualParent](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualparent), 
[Visual.VisualScrollableAreaClip](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualscrollableareaclip), 
[Visual.VisualTextHintingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtexthintingmode), 
[Visual.VisualTextRenderingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtextrenderingmode), 
[Visual.VisualTransform](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualtransform), 
[Visual.VisualXSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualxsnappingguidelines), 
[Visual.VisualYSnappingGuidelines](https://learn.microsoft.com/dotnet/api/system.windows.media.visual.visualysnappingguidelines), 
[DependencyObject.ClearValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencyproperty\)), 
[DependencyObject.ClearValue\(DependencyPropertyKey\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.clearvalue\#system\-windows\-dependencyobject\-clearvalue\(system\-windows\-dependencypropertykey\)), 
[DependencyObject.CoerceValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.coercevalue), 
[DependencyObject.Equals\(object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.equals), 
[DependencyObject.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.gethashcode), 
[DependencyObject.GetLocalValueEnumerator\(\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getlocalvalueenumerator), 
[DependencyObject.GetValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.getvalue), 
[DependencyObject.InvalidateProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.invalidateproperty), 
[DependencyObject.OnPropertyChanged\(DependencyPropertyChangedEventArgs\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.onpropertychanged), 
[DependencyObject.ReadLocalValue\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.readlocalvalue), 
[DependencyObject.SetCurrentValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setcurrentvalue), 
[DependencyObject.SetValue\(DependencyProperty, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencyproperty\-system\-object\)), 
[DependencyObject.SetValue\(DependencyPropertyKey, object\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.setvalue\#system\-windows\-dependencyobject\-setvalue\(system\-windows\-dependencypropertykey\-system\-object\)), 
[DependencyObject.ShouldSerializeProperty\(DependencyProperty\)](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.shouldserializeproperty), 
[DependencyObject.DependencyObjectType](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.dependencyobjecttype), 
[DependencyObject.IsSealed](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject.issealed), 
[DispatcherObject.Dispatcher](https://learn.microsoft.com/dotnet/api/system.windows.threading.dispatcherobject.dispatcher), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Constructors

### <a id="RichCanvas_RichCanvas__ctor"></a> RichCanvas\(\)

Creates a new instance of <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>

```csharp
public RichCanvas()
```

## Fields

### <a id="RichCanvas_RichCanvas_AppliedTransformProperty"></a> AppliedTransformProperty

Identifies the read-only <xref href="RichCanvas.RichCanvas.AppliedTransform" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty AppliedTransformProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_AppliedTransformPropertyKey"></a> AppliedTransformPropertyKey

Identifies the <xref href="RichCanvas.RichCanvas.AppliedTransform" data-throw-if-not-resolved="false"></xref> dependency property key.

```csharp
protected static readonly DependencyPropertyKey AppliedTransformPropertyKey
```

#### Field Value

 [DependencyPropertyKey](https://learn.microsoft.com/dotnet/api/system.windows.dependencypropertykey)

### <a id="RichCanvas_RichCanvas_AutoPanSpeedProperty"></a> AutoPanSpeedProperty

Identifies the <xref href="RichCanvas.RichCanvas.AutoPanSpeed" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty AutoPanSpeedProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_AutoPanTickRateProperty"></a> AutoPanTickRateProperty

Identifies the <xref href="RichCanvas.RichCanvas.AutoPanTickRate" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty AutoPanTickRateProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_CanSelectMultipleItemsProperty"></a> CanSelectMultipleItemsProperty

Identifies the <xref href="RichCanvas.RichCanvas.CanSelectMultipleItems" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty CanSelectMultipleItemsProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_DisableCacheProperty"></a> DisableCacheProperty

Identifies the <xref href="RichCanvas.RichCanvas.DisableCache" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty DisableCacheProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_DisableZoomProperty"></a> DisableZoomProperty

Identifies the <xref href="RichCanvas.RichCanvas.DisableZoom" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty DisableZoomProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_DrawingEndedCommandProperty"></a> DrawingEndedCommandProperty

Identifies the <xref href="RichCanvas.RichCanvas.DrawingEndedCommand" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty DrawingEndedCommandProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_DrawingEndedEvent"></a> DrawingEndedEvent

Identifies the <xref href="RichCanvas.RichCanvas.DrawingEnded" data-throw-if-not-resolved="false"></xref> routed event.

```csharp
public static readonly RoutedEvent DrawingEndedEvent
```

#### Field Value

 [RoutedEvent](https://learn.microsoft.com/dotnet/api/system.windows.routedevent)

### <a id="RichCanvas_RichCanvas_EnableAutoPanningProperty"></a> EnableAutoPanningProperty

Identifies the <xref href="RichCanvas.RichCanvas.EnableAutoPanning" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty EnableAutoPanningProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_EnableSnappingProperty"></a> EnableSnappingProperty

Identifies the <xref href="RichCanvas.RichCanvas.EnableSnapping" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty EnableSnappingProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_GridSpacingProperty"></a> GridSpacingProperty

Identifies the <xref href="RichCanvas.RichCanvas.GridSpacing" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty GridSpacingProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_IsDraggingProperty"></a> IsDraggingProperty

Identifies the read-only <xref href="RichCanvas.RichCanvas.IsDragging" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty IsDraggingProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_IsDraggingPropertyKey"></a> IsDraggingPropertyKey

Identifies the <xref href="RichCanvas.RichCanvas.IsDragging" data-throw-if-not-resolved="false"></xref> dependency property key.

```csharp
protected static readonly DependencyPropertyKey IsDraggingPropertyKey
```

#### Field Value

 [DependencyPropertyKey](https://learn.microsoft.com/dotnet/api/system.windows.dependencypropertykey)

### <a id="RichCanvas_RichCanvas_IsSelectingProperty"></a> IsSelectingProperty

Identifies the read-only <xref href="RichCanvas.RichCanvas.IsSelecting" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty IsSelectingProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_IsSelectingPropertyKey"></a> IsSelectingPropertyKey

Identifies the <xref href="RichCanvas.RichCanvas.IsSelecting" data-throw-if-not-resolved="false"></xref> dependency property key.

```csharp
protected static readonly DependencyPropertyKey IsSelectingPropertyKey
```

#### Field Value

 [DependencyPropertyKey](https://learn.microsoft.com/dotnet/api/system.windows.dependencypropertykey)

### <a id="RichCanvas_RichCanvas_ItemsExtentProperty"></a> ItemsExtentProperty

Identifies the <xref href="RichCanvas.RichCanvas.ItemsExtent" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty ItemsExtentProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_MaxScaleProperty"></a> MaxScaleProperty

Identifies the <xref href="RichCanvas.RichCanvas.MaxScale" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty MaxScaleProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_MinScaleProperty"></a> MinScaleProperty

Identifies the <xref href="RichCanvas.RichCanvas.MinScale" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty MinScaleProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_MousePositionProperty"></a> MousePositionProperty

Identifies the <xref href="RichCanvas.RichCanvas.MousePosition" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty MousePositionProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_RealTimeDraggingEnabledProperty"></a> RealTimeDraggingEnabledProperty

Identifies the <xref href="RichCanvas.RichCanvas.RealTimeDraggingEnabled" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty RealTimeDraggingEnabledProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_RealTimeSelectionEnabledProperty"></a> RealTimeSelectionEnabledProperty

Identifies the <xref href="RichCanvas.RichCanvas.RealTimeSelectionEnabled" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty RealTimeSelectionEnabledProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ScaleFactorProperty"></a> ScaleFactorProperty

Identifies the <xref href="RichCanvas.RichCanvas.ScaleFactor" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty ScaleFactorProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ScrollFactorProperty"></a> ScrollFactorProperty

Identifies the <xref href="RichCanvas.RichCanvas.ScrollFactor" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty ScrollFactorProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_SelectedItemsProperty"></a> SelectedItemsProperty

Identifies the <xref href="RichCanvas.RichCanvas.SelectedItems" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty SelectedItemsProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_SelectionRectangleProperty"></a> SelectionRectangleProperty

Identifies the read-only <xref href="RichCanvas.RichCanvas.SelectionRectangle" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty SelectionRectangleProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_SelectionRectanglePropertyKey"></a> SelectionRectanglePropertyKey

Identifies the <xref href="RichCanvas.RichCanvas.SelectionRectangle" data-throw-if-not-resolved="false"></xref> dependency property key.

```csharp
protected static readonly DependencyPropertyKey SelectionRectanglePropertyKey
```

#### Field Value

 [DependencyPropertyKey](https://learn.microsoft.com/dotnet/api/system.windows.dependencypropertykey)

### <a id="RichCanvas_RichCanvas_SelectionRectangleStyleProperty"></a> SelectionRectangleStyleProperty

Identifies the <xref href="RichCanvas.RichCanvas.SelectionRectangleStyle" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty SelectionRectangleStyleProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ViewportLocationProperty"></a> ViewportLocationProperty

Identifies the <xref href="RichCanvas.RichCanvas.ViewportLocation" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty ViewportLocationProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ViewportSizeProperty"></a> ViewportSizeProperty

Identifies the <xref href="RichCanvas.RichCanvas.ViewportSize" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static readonly DependencyProperty ViewportSizeProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ViewportZoomProperty"></a> ViewportZoomProperty

Identifies the <xref href="RichCanvas.RichCanvas.ViewportZoom" data-throw-if-not-resolved="false"></xref> dependency property.

```csharp
public static DependencyProperty ViewportZoomProperty
```

#### Field Value

 [DependencyProperty](https://learn.microsoft.com/dotnet/api/system.windows.dependencyproperty)

### <a id="RichCanvas_RichCanvas_ZoomingEvent"></a> ZoomingEvent

Identifies the <xref href="RichCanvas.RichCanvas.Zooming" data-throw-if-not-resolved="false"></xref> routed event.

```csharp
public static readonly RoutedEvent ZoomingEvent
```

#### Field Value

 [RoutedEvent](https://learn.microsoft.com/dotnet/api/system.windows.routedevent)

## Properties

### <a id="RichCanvas_RichCanvas_AppliedTransform"></a> AppliedTransform

Gets the transform that is applied to all child controls.

```csharp
public TransformGroup AppliedTransform { get; }
```

#### Property Value

 [TransformGroup](https://learn.microsoft.com/dotnet/api/system.windows.media.transformgroup)

### <a id="RichCanvas_RichCanvas_AutoPanSpeed"></a> AutoPanSpeed

Gets or sets the <xref href="RichCanvas.RichCanvas.ItemsHost" data-throw-if-not-resolved="false"></xref> translate speed.
Default is 1.

```csharp
public float AutoPanSpeed { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="RichCanvas_RichCanvas_AutoPanTickRate"></a> AutoPanTickRate

Gets or sets <xref href="System.Windows.Threading.DispatcherTimer" data-throw-if-not-resolved="false"></xref> interval value.
Default is 1.

```csharp
public float AutoPanTickRate { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="RichCanvas_RichCanvas_CanHorizontallyScroll"></a> CanHorizontallyScroll

Gets or sets a value that indicates whether scrolling on the horizontal axis is possible.

```csharp
public bool CanHorizontallyScroll { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_CanSelectMultipleItems"></a> CanSelectMultipleItems

Gets or sets whether you can select multiple elements or not.
Default is <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a>.

```csharp
public bool CanSelectMultipleItems { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_CanVerticallyScroll"></a> CanVerticallyScroll

Gets or sets a value that indicates whether scrolling on the vertical axis is possible.

```csharp
public bool CanVerticallyScroll { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_CurrentState"></a> CurrentState

Gets the current state telling the action that happens on <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.

```csharp
public CanvasState CurrentState { get; }
```

#### Property Value

 [CanvasState](RichCanvas.States.CanvasState.md)

### <a id="RichCanvas_RichCanvas_DisableCache"></a> DisableCache

Gets or sets whether caching is disabled.
Default is <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a>.

```csharp
public bool DisableCache { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_DisableZoom"></a> DisableZoom

Gets or sets whether zooming operation is disabled.
Default is enabled.

```csharp
public bool DisableZoom { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_DrawingEndedCommand"></a> DrawingEndedCommand

Invoked when drawing opertation is completed. <br />
Parameter is <xref href="System.Windows.Point" data-throw-if-not-resolved="false"></xref>, representing the mouse position when drawing has finished.

```csharp
public ICommand DrawingEndedCommand { get; set; }
```

#### Property Value

 [ICommand](https://learn.microsoft.com/dotnet/api/system.windows.input.icommand)

### <a id="RichCanvas_RichCanvas_EnableAutoPanning"></a> EnableAutoPanning

Gets or sets whether Auto-Panning is enabled.
Default is disabled.

```csharp
public bool EnableAutoPanning { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_EnableSnapping"></a> EnableSnapping

Gets or sets whether grid snap correction on <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref> is applied.
Default is disabled.

```csharp
public bool EnableSnapping { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_ExtentHeight"></a> ExtentHeight

Gets the vertical size of the extent.

```csharp
public double ExtentHeight { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ExtentWidth"></a> ExtentWidth

Gets the horizontal size of the extent.

```csharp
public double ExtentWidth { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_GridSpacing"></a> GridSpacing

Gets or sets grid drawing viewport size.
Default is 10.

```csharp
public float GridSpacing { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="RichCanvas_RichCanvas_HorizontalOffset"></a> HorizontalOffset

Gets the horizontal offset of the scrolled content.

```csharp
public double HorizontalOffset { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_IsDragging"></a> IsDragging

Gets whether the operation in progress is dragging.

```csharp
public bool IsDragging { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_IsPanning"></a> IsPanning

Get or set whether panning is currently in progress.

```csharp
public bool IsPanning { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_IsSelecting"></a> IsSelecting

Gets whether the operation in progress is selection.

```csharp
public bool IsSelecting { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_ItemsExtent"></a> ItemsExtent

The area covered by the <xref href="RichCanvas.RichCanvasContainer" data-throw-if-not-resolved="false"></xref>s present on <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref>.

```csharp
public Rect ItemsExtent { get; set; }
```

#### Property Value

 [Rect](https://learn.microsoft.com/dotnet/api/system.windows.rect)

### <a id="RichCanvas_RichCanvas_MaxScale"></a> MaxScale

Gets or sets maximum scale for <xref href="RichCanvas.RichCanvas.ScaleTransform" data-throw-if-not-resolved="false"></xref>.
Default is 2.

```csharp
public double MaxScale { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_MinScale"></a> MinScale

Gets or sets minimum scale for <xref href="RichCanvas.RichCanvas.ScaleTransform" data-throw-if-not-resolved="false"></xref>.
Default is 0.1d.

```csharp
public double MinScale { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_MousePosition"></a> MousePosition

Gets or sets mouse position relative to <xref href="RichCanvas.RichCanvas.ItemsHost" data-throw-if-not-resolved="false"></xref>.

```csharp
public Point MousePosition { get; set; }
```

#### Property Value

 [Point](https://learn.microsoft.com/dotnet/api/system.windows.point)

### <a id="RichCanvas_RichCanvas_RealTimeDraggingEnabled"></a> RealTimeDraggingEnabled

Gets or sets whether real-time selection is enabled.
Default is <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

```csharp
public bool RealTimeDraggingEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_RealTimeSelectionEnabled"></a> RealTimeSelectionEnabled

Gets or sets whether real-time selection is enabled.
Default is <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

```csharp
public bool RealTimeSelectionEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="RichCanvas_RichCanvas_ScaleFactor"></a> ScaleFactor

Gets or sets the factor used to change <xref href="RichCanvas.RichCanvas.ScaleTransform" data-throw-if-not-resolved="false"></xref> on zoom.
Default is 1.1d.

```csharp
public double ScaleFactor { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ScrollFactor"></a> ScrollFactor

Gets or sets the scrolling factor applied when scrolling.
Default is 10.

```csharp
public double ScrollFactor { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ScrollOwner"></a> ScrollOwner

Gets or sets a <xref href="System.Windows.Controls.ScrollViewer" data-throw-if-not-resolved="false"></xref> element that controls scrolling behavior.

```csharp
public ScrollViewer ScrollOwner { get; set; }
```

#### Property Value

 [ScrollViewer](https://learn.microsoft.com/dotnet/api/system.windows.controls.scrollviewer)

### <a id="RichCanvas_RichCanvas_SelectedItems"></a> SelectedItems

Gets or sets the items in the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> that are selected.

```csharp
public IList SelectedItems { get; set; }
```

#### Property Value

 [IList](https://learn.microsoft.com/dotnet/api/system.collections.ilist)

### <a id="RichCanvas_RichCanvas_SelectionRectangle"></a> SelectionRectangle

Gets the selection area as <xref href="System.Windows.Rect" data-throw-if-not-resolved="false"></xref>.

```csharp
public Rect SelectionRectangle { get; }
```

#### Property Value

 [Rect](https://learn.microsoft.com/dotnet/api/system.windows.rect)

### <a id="RichCanvas_RichCanvas_SelectionRectangleStyle"></a> SelectionRectangleStyle

Gets or sets selection <xref href="System.Windows.Shapes.Rectangle" data-throw-if-not-resolved="false"></xref> style.

```csharp
public Style SelectionRectangleStyle { get; set; }
```

#### Property Value

 [Style](https://learn.microsoft.com/dotnet/api/system.windows.style)

### <a id="RichCanvas_RichCanvas_VerticalOffset"></a> VerticalOffset

Gets the vertical offset of the scrolled content.

```csharp
public double VerticalOffset { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ViewportHeight"></a> ViewportHeight

Gets the vertical size of the viewport for this content.

```csharp
public double ViewportHeight { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ViewportLocation"></a> ViewportLocation

Gets current viewport rectangle.

```csharp
public Point ViewportLocation { get; set; }
```

#### Property Value

 [Point](https://learn.microsoft.com/dotnet/api/system.windows.point)

### <a id="RichCanvas_RichCanvas_ViewportSize"></a> ViewportSize

Gets the size of the viewport.

```csharp
public Size ViewportSize { get; set; }
```

#### Property Value

 [Size](https://learn.microsoft.com/dotnet/api/system.windows.size)

### <a id="RichCanvas_RichCanvas_ViewportWidth"></a> ViewportWidth

Gets the horizontal size of the viewport for this content.

```csharp
public double ViewportWidth { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="RichCanvas_RichCanvas_ViewportZoom"></a> ViewportZoom

Gets or sets the current <xref href="RichCanvas.RichCanvas.ScaleTransform" data-throw-if-not-resolved="false"></xref> value.
Default is 1.

```csharp
public double ViewportZoom { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="RichCanvas_RichCanvas_GetContainerForItemOverride"></a> GetContainerForItemOverride\(\)

Creates or identifies the element that is used to display the given item.

```csharp
protected override DependencyObject GetContainerForItemOverride()
```

#### Returns

 [DependencyObject](https://learn.microsoft.com/dotnet/api/system.windows.dependencyobject)

The element that is used to display the given item.

### <a id="RichCanvas_RichCanvas_GetDefaultState"></a> GetDefaultState\(\)

Used to returns the implementation of a <xref href="RichCanvas.States.CanvasState" data-throw-if-not-resolved="false"></xref> used to orchestrate interactions between all defined states.
<br />
Note: <i>This state is always present on the states stack.</i>

```csharp
public virtual CanvasState GetDefaultState()
```

#### Returns

 [CanvasState](RichCanvas.States.CanvasState.md)

A new <xref href="RichCanvas.States.CanvasState" data-throw-if-not-resolved="false"></xref>

### <a id="RichCanvas_RichCanvas_GetElementsInArea_System_Windows_Rect_"></a> GetElementsInArea\(Rect\)

Returns the elements that intersect with <code class="paramref">area</code>

```csharp
public List<object> GetElementsInArea(Rect area)
```

#### Parameters

`area` [Rect](https://learn.microsoft.com/dotnet/api/system.windows.rect)

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[object](https://learn.microsoft.com/dotnet/api/system.object)\>

### <a id="RichCanvas_RichCanvas_IsItemItsOwnContainerOverride_System_Object_"></a> IsItemItsOwnContainerOverride\(object\)

Determines if the specified item is (or is eligible to be) its own container.

```csharp
protected override bool IsItemItsOwnContainerOverride(object item)
```

#### Parameters

`item` [object](https://learn.microsoft.com/dotnet/api/system.object)

The item to check.

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

<a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">true</a> if the item is (or is eligible to be) its own container; otherwise, <a href="https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool">false</a>.

### <a id="RichCanvas_RichCanvas_LineDown"></a> LineDown\(\)

Scrolls down within content by one logical unit.

```csharp
public void LineDown()
```

### <a id="RichCanvas_RichCanvas_LineLeft"></a> LineLeft\(\)

Scrolls left within content by one logical unit.

```csharp
public void LineLeft()
```

### <a id="RichCanvas_RichCanvas_LineRight"></a> LineRight\(\)

Scrolls right within content by one logical unit.

```csharp
public void LineRight()
```

### <a id="RichCanvas_RichCanvas_LineUp"></a> LineUp\(\)

Scrolls up within content by one logical unit.

```csharp
public void LineUp()
```

### <a id="RichCanvas_RichCanvas_MakeVisible_System_Windows_Media_Visual_System_Windows_Rect_"></a> MakeVisible\(Visual, Rect\)

Forces content to scroll until the coordinate space of a <xref href="System.Windows.Media.Visual" data-throw-if-not-resolved="false"></xref> object is visible.

```csharp
public Rect MakeVisible(Visual visual, Rect rectangle)
```

#### Parameters

`visual` [Visual](https://learn.microsoft.com/dotnet/api/system.windows.media.visual)

A <xref href="System.Windows.Media.Visual" data-throw-if-not-resolved="false"></xref> that becomes visible.

`rectangle` [Rect](https://learn.microsoft.com/dotnet/api/system.windows.rect)

A bounding rectangle that identifies the coordinate space to make visible.

#### Returns

 [Rect](https://learn.microsoft.com/dotnet/api/system.windows.rect)

A <xref href="System.Windows.Rect" data-throw-if-not-resolved="false"></xref> that is visible.

### <a id="RichCanvas_RichCanvas_MouseWheelDown"></a> MouseWheelDown\(\)

Scrolls down within content after a user clicks the wheel button on a mouse.

```csharp
public void MouseWheelDown()
```

### <a id="RichCanvas_RichCanvas_MouseWheelLeft"></a> MouseWheelLeft\(\)

Scrolls left within content after a user clicks the wheel button on a mouse.

```csharp
public void MouseWheelLeft()
```

### <a id="RichCanvas_RichCanvas_MouseWheelRight"></a> MouseWheelRight\(\)

Scrolls right within content after a user clicks the wheel button on a mouse.

```csharp
public void MouseWheelRight()
```

### <a id="RichCanvas_RichCanvas_MouseWheelUp"></a> MouseWheelUp\(\)

Scrolls up within content after a user clicks the wheel button on a mouse.

```csharp
public void MouseWheelUp()
```

### <a id="RichCanvas_RichCanvas_OnApplyTemplate"></a> OnApplyTemplate\(\)

When overridden in a derived class, is invoked whenever application code or internal processes call <xref href="System.Windows.FrameworkElement.ApplyTemplate" data-throw-if-not-resolved="false"></xref>.

```csharp
public override void OnApplyTemplate()
```

### <a id="RichCanvas_RichCanvas_OnCreateAutomationPeer"></a> OnCreateAutomationPeer\(\)

Returns class-specific <xref href="System.Windows.Automation.Peers.AutomationPeer" data-throw-if-not-resolved="false"></xref> implementations for the Windows Presentation Foundation (WPF) infrastructure.

```csharp
protected override AutomationPeer OnCreateAutomationPeer()
```

#### Returns

 [AutomationPeer](https://learn.microsoft.com/dotnet/api/system.windows.automation.peers.automationpeer)

The type-specific <xref href="System.Windows.Automation.Peers.AutomationPeer" data-throw-if-not-resolved="false"></xref> implementation.

### <a id="RichCanvas_RichCanvas_OnItemsChanged_System_Collections_Specialized_NotifyCollectionChangedEventArgs_"></a> OnItemsChanged\(NotifyCollectionChangedEventArgs\)

Updates the current selection when an item in the <xref href="System.Windows.Controls.Primitives.Selector" data-throw-if-not-resolved="false"></xref> has changed.

```csharp
protected override void OnItemsChanged(NotifyCollectionChangedEventArgs e)
```

#### Parameters

`e` [NotifyCollectionChangedEventArgs](https://learn.microsoft.com/dotnet/api/system.collections.specialized.notifycollectionchangedeventargs)

The event data.

### <a id="RichCanvas_RichCanvas_OnKeyDown_System_Windows_Input_KeyEventArgs_"></a> OnKeyDown\(KeyEventArgs\)

Invoked when the <xref href="System.Windows.UIElement.KeyDown" data-throw-if-not-resolved="false"></xref> event is received.

```csharp
protected override void OnKeyDown(KeyEventArgs e)
```

#### Parameters

`e` [KeyEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.keyeventargs)

Information about the event.

### <a id="RichCanvas_RichCanvas_OnKeyUp_System_Windows_Input_KeyEventArgs_"></a> OnKeyUp\(KeyEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Keyboard.KeyUp" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnKeyUp(KeyEventArgs e)
```

#### Parameters

`e` [KeyEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.keyeventargs)

The <xref href="System.Windows.Input.KeyEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_RichCanvas_OnMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> OnMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseDown" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. This event data reports details about the mouse button that was pressed and the handled state.

### <a id="RichCanvas_RichCanvas_OnMouseMove_System_Windows_Input_MouseEventArgs_"></a> OnMouseMove\(MouseEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseMove" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnMouseMove(MouseEventArgs e)
```

#### Parameters

`e` [MouseEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mouseeventargs)

The <xref href="System.Windows.Input.MouseEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_RichCanvas_OnMouseUp_System_Windows_Input_MouseButtonEventArgs_"></a> OnMouseUp\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.MouseUp" data-throw-if-not-resolved="false"></xref> routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnMouseUp(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that the mouse button was released.

### <a id="RichCanvas_RichCanvas_OnPreviewMouseDown_System_Windows_Input_MouseButtonEventArgs_"></a> OnPreviewMouseDown\(MouseButtonEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.PreviewMouseDown" data-throw-if-not-resolved="false"></xref> attached routed event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnPreviewMouseDown(MouseButtonEventArgs e)
```

#### Parameters

`e` [MouseButtonEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousebuttoneventargs)

The <xref href="System.Windows.Input.MouseButtonEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data. The event data reports that one or more mouse buttons were pressed.

### <a id="RichCanvas_RichCanvas_OnPreviewMouseWheel_System_Windows_Input_MouseWheelEventArgs_"></a> OnPreviewMouseWheel\(MouseWheelEventArgs\)

Invoked when an unhandled <xref href="System.Windows.Input.Mouse.PreviewMouseWheel" data-throw-if-not-resolved="false"></xref> attached event reaches an element in its route that is derived from this class. Implement this method to add class handling for this event.

```csharp
protected override void OnPreviewMouseWheel(MouseWheelEventArgs e)
```

#### Parameters

`e` [MouseWheelEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.input.mousewheeleventargs)

The <xref href="System.Windows.Input.MouseWheelEventArgs" data-throw-if-not-resolved="false"></xref> that contains the event data.

### <a id="RichCanvas_RichCanvas_OnRenderSizeChanged_System_Windows_SizeChangedInfo_"></a> OnRenderSizeChanged\(SizeChangedInfo\)

Raises the <xref href="System.Windows.FrameworkElement.SizeChanged" data-throw-if-not-resolved="false"></xref> event, using the specified information as part of the eventual event data.

```csharp
protected override void OnRenderSizeChanged(SizeChangedInfo sizeInfo)
```

#### Parameters

`sizeInfo` [SizeChangedInfo](https://learn.microsoft.com/dotnet/api/system.windows.sizechangedinfo)

Details of the old and new size involved in the change.

### <a id="RichCanvas_RichCanvas_OnSelectionChanged_System_Windows_Controls_SelectionChangedEventArgs_"></a> OnSelectionChanged\(SelectionChangedEventArgs\)

Called when the selection changes.

```csharp
protected override void OnSelectionChanged(SelectionChangedEventArgs e)
```

#### Parameters

`e` [SelectionChangedEventArgs](https://learn.microsoft.com/dotnet/api/system.windows.controls.selectionchangedeventargs)

The event data.

### <a id="RichCanvas_RichCanvas_PageDown"></a> PageDown\(\)

Scrolls down within content by one page.

```csharp
public void PageDown()
```

### <a id="RichCanvas_RichCanvas_PageLeft"></a> PageLeft\(\)

Scrolls left within content by one page.

```csharp
public void PageLeft()
```

### <a id="RichCanvas_RichCanvas_PageRight"></a> PageRight\(\)

Scrolls right within content by one page.

```csharp
public void PageRight()
```

### <a id="RichCanvas_RichCanvas_PageUp"></a> PageUp\(\)

Scrolls up within content by one page.

```csharp
public void PageUp()
```

### <a id="RichCanvas_RichCanvas_PopState"></a> PopState\(\)

Pops the current state from the stack without removing the default one defined by <xref href="RichCanvas.RichCanvas.GetDefaultState" data-throw-if-not-resolved="false"></xref> method.

```csharp
public void PopState()
```

### <a id="RichCanvas_RichCanvas_PushState_RichCanvas_States_CanvasState_"></a> PushState\(CanvasState\)

Pushes a new state into the stack.

```csharp
public void PushState(CanvasState state)
```

#### Parameters

`state` [CanvasState](RichCanvas.States.CanvasState.md)

The new state.

### <a id="RichCanvas_RichCanvas_SetHorizontalOffset_System_Double_"></a> SetHorizontalOffset\(double\)

Sets the amount of horizontal offset.

```csharp
public void SetHorizontalOffset(double offset)
```

#### Parameters

`offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

The degree to which content is horizontally offset from the containing viewport.

### <a id="RichCanvas_RichCanvas_SetVerticalOffset_System_Double_"></a> SetVerticalOffset\(double\)

Sets the amount of vertical offset.

```csharp
public void SetVerticalOffset(double offset)
```

#### Parameters

`offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

The degree to which content is vertically offset from the containing viewport.

### <a id="RichCanvas_RichCanvas_ZoomAtPosition_System_Windows_Point_System_Double_"></a> ZoomAtPosition\(Point, double\)

Zooms the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> at the specified <code class="paramref">mousePosition</code> using the given <code class="paramref">delta</code>.

```csharp
public void ZoomAtPosition(Point mousePosition, double delta)
```

#### Parameters

`mousePosition` [Point](https://learn.microsoft.com/dotnet/api/system.windows.point)

Mouse position where to zoom at.

`delta` [double](https://learn.microsoft.com/dotnet/api/system.double)

Value of each zooming step.

### <a id="RichCanvas_RichCanvas_ZoomIn"></a> ZoomIn\(\)

Zooms in the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> using its <xref href="RichCanvas.RichCanvas.MousePosition" data-throw-if-not-resolved="false"></xref> and its <xref href="RichCanvas.RichCanvas.ScaleFactor" data-throw-if-not-resolved="false"></xref>.

```csharp
public void ZoomIn()
```

### <a id="RichCanvas_RichCanvas_ZoomOut"></a> ZoomOut\(\)

Zooms out the <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> using its <xref href="RichCanvas.RichCanvas.MousePosition" data-throw-if-not-resolved="false"></xref> and its <xref href="RichCanvas.RichCanvas.ScaleFactor" data-throw-if-not-resolved="false"></xref>.

```csharp
public void ZoomOut()
```

### <a id="RichCanvas_RichCanvas_DrawingEnded"></a> DrawingEnded

Occurs whenever <xref href="RichCanvas.RichCanvas.OnMouseUp(System.Windows.Input.MouseButtonEventArgs)" data-throw-if-not-resolved="false"></xref> is calld after drawing operation is finished.

```csharp
public event RoutedEventHandler DrawingEnded
```

#### Event Type

 [RoutedEventHandler](https://learn.microsoft.com/dotnet/api/system.windows.routedeventhandler)

### <a id="RichCanvas_RichCanvas_Zooming"></a> Zooming

Occurs whenever <xref href="RichCanvas.RichCanvas" data-throw-if-not-resolved="false"></xref> is zooomed in or out.

```csharp
public event RoutedEventHandler Zooming
```

#### Event Type

 [RoutedEventHandler](https://learn.microsoft.com/dotnet/api/system.windows.routedeventhandler)

