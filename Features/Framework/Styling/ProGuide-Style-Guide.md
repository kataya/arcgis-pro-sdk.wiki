```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```

This guide is a reference for styling UI Components in your add-in and configuration.  ArcGIS Pro provides developers with various XAML Styles to use for styling WPF UI components. ArcGIS Pro Framework will use the correct styling for the Dark and Light themes when the built-in Pro Styles are used.  Refer to the UI Controls listed below for their available ESRI styles.

Certain UI elements such as TextBlocks, radio buttons, etc do not need any styling. ArcGIS Pro will automatically style them using the "Default" style.  Certain UI elements such as Buttons, ListBoxes will have to be styled so that they work well within ArcGIS Pro.

## Contents

* [User Control](#user-control)
* [Windows](#windows)
* [Brushes](#brushes)
* [Button](#button)
* [Check boxes](#check-boxes)
* [Colors](#colors)
* [Combo boxes](#combo-box)
* [DataGrid](#datagrid)
* [Expanders](#expanders)
* [Galleries](#galleries)
* [Hyperlinks](#hyperlinks)
* [Label](#label)
* [List Box](#list-box)
* [List View](#list-view)
* [Message boxes](#message-boxes)
* [Radio Buttons](#radio-buttons)
* [Textblocks](#textblocks)
* [Textbox](#textbox)


***

ArcGIS Pro XAML styles should be used as `DynamicResources` while styling the UI elements in an add-in. Add this code snippet to your xaml so that these Dynamic resources will load in Design mode in Visual Studio.

```xml
<UserControl ...
      xmlns:extensions="clr-namespace:ArcGIS.Desktop.Extensions;assembly=ArcGIS.Desktop.Extensions"
      ...>
<UserControl.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
     <extensions:DesignOnlyResourceDictionary Source="pack://application:,,,/ArcGIS.Desktop.Framework;component\Themes\Default.xaml"/>
            </ResourceDictionary.MergedDictionaries>
      </ResourceDictionary>
 </UserControl.Resources>
```
### User Control

Default Style: Yes

Avoid setting a background brush for a User Control. User controls will automatically inherit the correct background brush for Light and Dark themes. If you do have to set the background, use one of these [Esri brushes](#brushes).

![Dockpane](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/Dockpane.png "Dockpanes")

To style UI elements within the user control, refer to the [TextBlocks](#textblocks), [Brushes](#brushes), [buttons](#buttons), etc., sections in this wiki.

### Windows

Default Style: Yes

Custom windows within add-ins should derive from [ArcGIS.Desktop.Framework.Controls.ProWindow](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15055.html) to inherit a correctly styled Title Bar and background (by default, in Visual Studio a custom window will be derived from `System.Windows.Window`). If you do have to set the window background, use one of these [Esri brushes](#brushes). 

Note that in the example code below the `System.Windows.Window` has been changed to a `ArcGIS.Desktop.Framework.Controls.ProWindow`:

```xml
<controls:ProWindow x:Class="Geocode.GeocodeWindow"
     …
     xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
     …
     Height="150" Width="420" Title="Geocode">
```

```c#
public partial class GeocodeWindow : ProWindow
    {
```

![DarkBackground_DialogColor](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/DarkBackground_DialogColor.png "Pro Window")

### Brushes 

In most cases ArcGIS Pro will set the correct default foreground and background brushes. However, if you do need to explicitly set the foreground or background colors you must use an <a href="https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html" target="_blank">Esri brush</a> . "Esri" brushes will resolve to the correct Light or Dark color variant depending on the corresponding theme of Pro. 

For example, `Esri_TextMenuBrush` uses the color white(#FFFFFF) for Light theme and dark gray (#D1D1D1) (the reverse) for Dark theme. This is true of all the other brushes. Each brush has a light and dark equivalent.

[Available Esri Brushes](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html)

### Button

Default Style: No  
Available Styles:  

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Button</th></tr>
<tr>
<td><i>Esri_Button</i></td><td>Simple button with border</td>
</tr>
<tr>
<td><i>Esri_ButtonBorderless</i></td><td> Simple borderless button</td> 
</tr>
<tr>
<td><i>Esri_ButtonClose</i></td><td>Close button</td> 
</tr>
<tr>
<td><i>Esri_ButtonBack</i></td><td>Back button</td> 
</tr>
<tr>
<td><i>Esri_ButtonBackSmall</i></td><td>Small back button</td>
</tr>
<tr>
<td><i>Esri_ButtonForwardSmall</i></td><td>Small forward button</td>
</tr>
<tr>
<td><i>Esri_ButtonUpSmall</i></td><td>Small up button</td> 
</tr>
<tr>
<td><i>Esri_ButtonDownSmall</i></td><td>Small down button</td>
</tr>
<tr>
<td><i>Esri_ButtonUpSmallBorderless</i></td><td>Borderless up button</td> 
</tr>
<tr>
<td><i>Esri_ButtonForwardSmallBorderless</i></td><td>Borderless forward button</td>
</tr>
</table>

Buttons have no default style. You have to apply one of the available Esri styles listed above to a button element.

Do not specify button attributes such as Foreground, Background, unless you want to override the Esri styles.

#### Buttons
![Buttons](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableButtons/Buttons.png "Buttons")

* Button with border
```xml
 <Button Style="{DynamicResource Esri_Button}">
   Button
 </Button>
```

* Borderless button

```xml
 <Button Style="{DynamicResource Esri_ButtonBorderless}">
   Button
 </Button>
```

* Close button 

```xml
 <Button Style="{DynamicResource Esri_ButtonClose}">
 </Button>
```

#### Arrow Buttons
![Arrow Buttons](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableButtons/Arrow_Buttons.png "Arrow buttons")

* Large Arrow Button

```xml
 <Button Style="{DynamicResource Esri_ButtonBack}">
 </Button>
```

* Small Arrow Buttons

```xml
 <Button Style="{DynamicResource Esri_ButtonBackSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ButtonForwardSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ButtonUpSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ButtonDownSmall}">
 </Button>
```

* Borderless Arrows

```xml
 <Button Style="{DynamicResource Esri_ButtonUpSmallBorderless}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ButtonForwardSmallBorderless}">
 </Button>
```

### Check Boxes

Default Style: Yes
Available Styles:

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Checkbox</th></tr>
<tr>
<td><i>Default</i></td><td>Simple check box.</td>
</tr>
<tr>
<td><i>Esri_CheckboxToggleSwitch</i></td><td>Toggle switch check box</td> 
</tr>
</table>

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes).

![Dockpane](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/CheckandToggles_SDK.png "checkboxes")

#### Default checkbox

```xml
<CheckBox Content="CheckBox" Background="{DynamicResource Esri_BackgroundHoverSelectedBrush}" 
        Foreground="{DynamicResource Esri_TextMenuBrush}" 
        BorderBrush="{DynamicResource Esri_BorderHoverBrush}"></CheckBox>
```

#### Toggle switch checkbox

```xml
<CheckBox Style="{DynamicResource Esri_CheckboxToggleSwitch}"  Content="Toggle Switch"></CheckBox>
```

### Colors
Most of the time colors are already set in the default and explicit control styles. For example, you do not need to set the color for a hyperlink control or a button's hover color. When you do need to set a color, make sure you are using an <a href="https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html" target="_blank">Esri color</a> .

In the majority of cases you will be working with brushes, not with WPF Colors. But in certain situations you may need colors. Esri colors are prefixed with "Esri_Color_".  Example: A drop shadow or other highlight color for custom styling of list box items, hover text colors or tooltips.

[Available Esri Colors](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html)  


```c#
     <Border BorderBrush="{DynamicResource Esri_TextControlBrush}" BorderThickness="1">
       <Border.Effect>
         <DropShadowEffect Color="{DynamicResource Esri_Color_Gray145}" Opacity="0.4"/>
      </Border.Effect>
     ...
    </Border>
```


![Colors](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/colors.png "Colors")


### Combo Box

Default Style: Yes

ArcGIS Pro provides default styling for text content of a Combo box control, including mouse over behavior and selection highlight. If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes).

```xml
<ComboBox Background="{DynamicResource Esri_BackgroundPressedBrush}" 
          Foreground="{DynamicResource Esri_TextMenuBrush}">
                <ComboBoxItem >Item1</ComboBoxItem>
                <ComboBoxItem >Item2</ComboBoxItem>
                <ComboBoxItem >Item3</ComboBoxItem>
</ComboBox>
```

### DataGrid

Default style: No  
Available styles: 

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Data grid</th></tr>
<tr>
<td><i>Esri_DataGrid</i></td><td>Data Grid</td>
</tr>
<tr>
<td><i>Esri_DataGridHeaderless</i></td><td>Turns off both row and column headers</td>
</tr>
<tr>
<td><i>Esri_DataGridRowHeaderless</i></td><td>Turns off Row headers</td>
</tr>
<tr>
<td><i>Esri_DataGridColumnHeader</i></td><td>Applies style to the data grid column header</td>
</tr>
<tr>
<td><i>Esri_DataGridRowHeader</i></td><td>Applies style to the data grid row header</td>
</tr>
<tr>
<td><i>Esri_DataGridRow</i></td><td>Applies style for the entire row such selection, mouseover, keyboard focus</td>
</tr>
<tr>
<td><i>Esri_DataGridCell</i></td><td>Applies style to the individual cell such as selection, mouseover, border</td>
</tr>
</table>

In a DataGrid control, delete any properties setting the AlternateBackgroundColor. The `Esri_DataGrid` style sets these properties so they are NOT needed.


```xml
  <DataGrid Style="{DynamicResource Esri_DataGrid}"
          ScrollViewer.CanContentScroll="True"      
          AutoGenerateColumns="True"
          HorizontalAlignment="Stretch"
          HeadersVisibility="Column"
          ItemsSource="{Binding Path=GdbDefinitions, Mode=OneWay}">
  ..
  />
```

![DataGrid](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/DataGrid.png "DataGrid")

### Expanders

Default Style: No  
Available Styles:  

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Expander</th></tr>
<tr>
<tr>
<td><i>Esri_ExpanderBorderless</i></td><td>Expander without a border</td> 
</tr>
<tr>
<td><i>Esri_Expander</i></td><td>Expander with a border</td> 
</tr>
<tr>
<td><i>Esri_ExpanderGripper</i></td><td>Expander with a gripper</td> 
</tr>
<tr>
<td><i>Esri_ExpanderPlus</i></td><td>Expander with a plus button</td>
</tr>
<tr>
<td><i>Esri_ExpanderGripperPlus</i></td><td>Expander with plus button and gripper</td>
</tr>
</table>

![Expanders](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/Expanders.png "Expanders")

#### Expanders

* Expander without a border

```xml
<Expander Style="{DynamicResource Esri_ExpanderBorderless}">
..
 </Expander>
```

* Expander with a border

```xml
<Expander Style="{DynamicResource Esri_Expander}">
..
 </Expander>
```

* Expander with a gripper

```xml
<Expander Style="{DynamicResource Esri_ExpanderGripper}">
..
 </Expander>
```

* Expander with a plus button

```xml
<Expander Style="{DynamicResource Esri_ExpanderPlus}">
..
 </Expander>
```

* Expander with plus button and gripper

```xml
<Expander Style="{DynamicResource Esri_ExpanderGripperPlus}">
..
 </Expander>
```

### Galleries

Default Style: Yes  
Available styles: [_Esri_GalleryItemBackgroundBrush_](#esri_galleryitembackgroundbrush), [_Esri_TextGalleryItemBrush_](#esri_textgalleryitembrush)

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Gallery</th></tr>
<tr>
<tr>
<td><i>Esri_GalleryItemBackgroundBrush</i></td><td>Background brush of the gallery item</td> 
</tr>
<tr>
<td><i>Esri_TextGalleryItemBrush</i></td><td>Foreground brush of the gallery item text</td> 
</tr>
</table>

#### Default background and text styling for gallery items

By default, each item in a gallery has a transparent background in the light theme and a dark background in the dark theme in Pro. 

![RibbonGalleryDark_Type1](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/RibbonGalleryDark_Type1.png "Default Gallery styling") 


#### Custom background and text styling for gallery items
In some cases, your gallery items will not display clearly in the Dark theme because the items are also dark. You can use the custom Esri Gallery styling in these cases.  For example, in ArcGIS Pro the North Arrow gallery for Layouts displays all the items with a white background.  If you need a white background for each item in a gallery in dark theme, you can style these items using the following Esri styles:

##### Esri_GalleryItemBackgroundBrush
Changes the background brush of the gallery item to 'Esri_ControlBackgroundBrush' (white) in Dark and High Contrast Mode. In the light theme it is transparent.

##### Esri_TextGalleryItemBrush
Changes the foreground brush of the text to a dark gray in light and Dark theme.  System color is used in High Contrast mode.


```xml
<DataTemplate x:Key="InlineGalleryItemTemplate">
    <Grid Background="{DynamicResource Esri_GalleryItemBackgroundBrush}" ..>
        <Grid.RowDefinitions>
           ...
        </Grid.RowDefinitions>         
          <TextBlock Foreground="{DynamicResource Esri_TextGalleryItemBrush}" .../>
   </Grid>
</DataTemplate>
```

![custom-gallery](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/custom-gallery.png "Default and Custom Gallery styling")

### Hyperlinks

Default Style: Yes

ArcGIS Pro will automatically style a WPF Hyperlink element in an add-in.  The styling used by Pro for hyperlinks is listed below.

<table>
<tr>
<th>Style</th>
<th>Type</th>
<th>Weight*</th>
<th>Size*</th>
<th>Color*</th>
</tr>
<tr>
<td width="28%"><img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_Links.png" alt="Links"></td>
<td width="12%">Regular</td>
<td width="6%">12pt</td>
<td width="38%">Use XAML Hyperlink element</td>
<td width="16%">#548953</td>
</tr>
</table>

```xml
        <TextBlock>
            <Hyperlink NavigateUri="http://esri.com/">
                  Esri
             </Hyperlink>
        </TextBlock>
```

### Label

Default Style: Yes  
Default Font Family: Segoe UI

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). 

```xml
<Label Content="My Label" Background="{DynamicResource Esri_BackgroundPressedBrush}" 
                          Foreground="{DynamicResource Esri_TextControlBrush}"></Label>
```

### List Box

Default style: No  
Available Styles:

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>List Box</th></tr>
<tr>
<td><i>Esri_ListBoxItemHighlightBrush</i></td><td>List box item</td> 
</tr>
<tr>
<td><i>Esri_ListBoxPanelIndicator</i></td><td>Horizontal ListBox style for strings with a separator between items</td> 
</tr>
</table>

A ListBox control has no default Esri style. You have to use the available List box styles to style a ListBox control. Pro will provide default styling for the list box items if the content is text.  This includes mouse over behavior and selection highlight. If the list box items need to be styled, [Esri brushes](#brushes) and [colors](#colors) should be used.



##### List Box with Text items

![TextOnlyListBox](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TextOnlyListBox.png "ListBox with Text items")

```xml
<ListBox ItemContainerStyle="{DynamicResource Esri_ListBoxItemHighlightBrush}"
         BorderBrush="{DynamicResource Esri_TextControlBrush}" BorderThickness="2">
         ...
</ListBox>
```

##### List Box with custom items

![CustomItemsListBox](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/CustomItemsListBox.png "ListBox with custom items")

```xml
 <DataTemplate x:Key="BookmarkListItem" DataType="{x:Type mapping:Bookmark}">
        <StackPanel Orientation="Vertical" Background="Transparent">
          <Image Source="{Binding Thumbnail}"
                                Width="96" Height="96" Stretch="Fill" Margin="5"
                                DockPanel.Dock="Left" ToolTip="{Binding Name}">
            <Image.Effect>
              <DropShadowEffect Color="{DynamicResource Esri_Color_Gray145}" BlurRadius="14" ShadowDepth="4.5">
              </DropShadowEffect>
            </Image.Effect>
          </Image>
          <StackPanel Orientation="Horizontal" Margin="5" >
            <TextBlock Text="{Binding Name}" Margin="5,0,0,0" Style="{DynamicResource RegularText}" />
            <Button x:Name="DeleteButton" Width="16" Height="16"  Margin="0" Style="{DynamicResource Esri_SimpleBorderlessButton}" 
                        ToolTip="{Binding RelativeSource={RelativeSource Mode=FindAncestor, AncestorType=UserControl}, Path=DataContext.DelBookmarkToolTip}"
                        Command="{Binding RelativeSource={RelativeSource Mode=FindAncestor, AncestorType=UserControl}, Path=DataContext.DelBookmarkCommand}" >
              <Image Stretch="None" Width="16" Height="16" VerticalAlignment="Top" Source="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/BookmarkRemove16.png"/>
            </Button>
          </StackPanel>
        </StackPanel>
      </DataTemplate>
```

#### List box panel indicator with separators. 

![TextOnlyListBox](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/Listbox_PaneHeader.png "ListBox panel headers")

The Esri_ListBoxPanelIndicator is a custom horizontal ListBox style for strings that adds a separator between the items and draws custom repeat (scroll) buttons when necessary.  The items in the List box are of type TabControl [topic20573.html](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic20573.html). Override the TabControl's Text property to create strings to add to the list box.  You can also override the TabControl class' ToolTip property to provide tooltip information for the items in the Listbox.

This style is often used in conjunction with the [TabIndicator](ProConcepts-Framework#tabindicator ) control. 

<img src="https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/ListBoxPanelIndicator.png" width="40%">

XAML definition of the Listbox:  

```xml 
<ListBox x:Name="primaryNavigator" DockPanel.Dock="Left" 
               Style="{DynamicResource Esri_ListBoxPanelIndicator}"
               ItemsSource="{Binding PrimaryMenuList}" 
               SelectedIndex="{Binding SelectedPanelHeaderIndex, Mode=TwoWay}"
               IsSynchronizedWithCurrentItem="True"/>
```

Initialize the TabControl collection in code:  

```cs
protected Dockpane1ViewModel() //view model constructor
        {
            PrimaryMenuList.Add(new TabControl() { Text = "PaneHeader1", Tooltip = "PaneHeader1 Tooltip" });
            PrimaryMenuList.Add(new TabControl() { Text = "PaneHeader2", Tooltip = "PaneHeader2 Tooltip" });
            //initialize view model to show content when headers are clicked
            _paneH1VM = new PaneHeader1ViewModel();
            _paneH2VM = new PaneHeader2ViewModel();
            _selectedPanelHeaderIndex = 0;
            CurrentPage = _paneH1VM;
        }
```

### List View

Default style: No  
Available Styles:

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>List View</th></tr>
<tr>
<td><i>Esri_ListBoxItemHighlightBrush</i></td><td>List view item</td> 
</tr>
</table>

A List view control has no default Esri style. Pro will provide default styling for the list view items if the content is text. This includes mouse over behavior and selection highlight. If the list view items need to be styled, Esri brushes and colors should be used. To style list view items using an Esri style, use Esri_ListBoxItemHighlightBrush. 

```xml
<ListView ItemContainerStyle="{DynamicResource Esri_ListBoxItemHighlightBrush}"
         BorderBrush="{DynamicResource Esri_TextControlBrush}" BorderThickness="2">
         ...
</ListView >
```

### Message Boxes

Default Style: Yes  

Message boxes cannot be styled.  Use [ArcGIS.Desktop.Framework.Dialogs.MessageBox](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic15146.html) to get the Pro look and feel for Message box functionality.  


![MessageBox](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/MessageBox.png "ArcGIS Pro MessageBox")

```c#
 ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(
                    "Please add the 'States' layer to the TOC from the Pro community samples AdminData.gdb geodatabase.",
                    "Cannot find US States");
```



### Radio Buttons

Default Style: Yes

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes).


```xml
<RadioButton  Content="Add" Background="{DynamicResource Esri_BackgroundPressedBrush}" 
              Foreground="{DynamicResource Esri_TextInfoBrush}" 
              BorderBrush="{DynamicResource Esri_TextStyleSubduedBrush}"></RadioButton>
```

### Textblocks

Default Style:Yes  
Default Font Family: Segoe UI  
Style name: [See table below](#available-styles)

If a style is not specified for a textblock element in an add-in, ArcGIS Pro will use the _Esri_TextBlockRegular_ style.  ArcGIS Pro has many TextBlock styles defined that can be used in an add-in. Refer to the table below for the available styles and the appropriate UI text element for which it should be used.

If needed, style the individual properties of the TextBlock such as Background/Foreground by using [Esri brushes](#brushes). 

#### Available Styles

<table>
<tr>
<th>Style</th>
<th>Description</th>
</tr>
<tr>
<td><i>Esri_TextBlockRegular</i></td>
<td>Default text</td>
</tr>
<tr>
<td><i>Esri_TextBlockH1</i></td>
<td>H1 Content Header</td>
</tr>
<td><i>Esri_TextBlockH2</i></td>
<td>H2 Sub Content Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockH3</i></td>
<td>H3 Content Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockH4</i></td>
<td>H4 Sub Content Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockH5</i></td>
<td>H5 Expander Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockH6</i></td>
<td>H6 Input Fields and table></td>
</tr>
<tr>
<td><i>Esri_TextBlockH7</i></td>
<td>H7 Sub Text</td>
</tr>
<tr>
<td><i>Esri_TextBlockDockPaneHeading</i></td>
<td>Dockpane heading</td>
</tr>
<tr>
<td><i>Esri_TextBlockDockPaneHeader</i></td>
<td>Dockpane Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockDialogHeader</i></td>
<td>Dialog Header</td>
</tr>
<tr>
<td><i>Esri_TextBlockDialog</i></td>
<td>Dialog text</td>
</tr>
<tr>
<td><i>Esri_TextBlockBackStageTitle</i></td>
<td>Backstage title</td>
</tr>
<tr>
<td><i>Esri_TextBlockBackStageHeader</i></td>
</tr>
<tr>
<td><i>Esri_TextBlockBackStageSubHeader</i></td>
</tr>
<tr>
<td><i>Esri_TextBlockBackStageGroupHeader</i></td>
<td>Backstage group header</td>
</tr>
</table>


#### TextBlocks

_*Brush, Weight and Size are for reference only. Font Styles have the correct color applied and should not be modified._

![RegularTextBlocks](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextBlocks.png "TextBlocks")

* Default text
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>12pt</td></tr>
<tr><td>Font weight</td><td>Normal</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockRegular}">Default text</TextBlock>
```

* H1 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>20pt</td></tr>
<tr><td>Font weight</td><td>Bold</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray155</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH1}">H1 TextBlock</TextBlock>
```


* H2 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>15pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH2}">H2 TextBlock</TextBlock>
```

* H3 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>14pt</td></tr>
<tr><td>Font weight</td><td>SemiBold</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray155</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH3}">H3 TextBlock</TextBlock>
```

* H4 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>13pt</td></tr>
<tr><td>Font weight</td><td>SemiBold</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray145</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH4}">H4 TextBlock</TextBlock>
```

* H5 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>12pt</td></tr>
<tr><td>Font weight</td><td>SemiBold</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray160</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH5}">H5 TextBlock</TextBlock>
```

* H6 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>11pt</td></tr>
<tr><td>Font weight</td><td>Normal</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray155</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH6}">H6 TextBlock</TextBlock>
```

* H7 Content Header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>11pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray155</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockH7}">H7 TextBlock</TextBlock>
```

#### Dockpane TextBlocks

![DockpaneTextBlocks](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/DockpaneTextBlocks.png "DockpaneTextBlocks")

* Dockpane heading
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>15pt</td></tr>
<tr><td>Font weight</td><td>Regular</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockDockPaneHeading}">Dockpane heading</TextBlock>
```

* Dockpane header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>15pt</td></tr>
<tr><td>Font weight</td><td>Regular</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockDockPaneHeader}">Dockpane header</TextBlock>
```

#### Dialog TextBlocks

![DialogTextBlocks](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/DialogTextBlocks.png "DialogTextBlocks")

* Dialog header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>16pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray145</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockDialogHeader}">Dialog header</TextBlock>
```

* Dialog text

<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>14pt</td></tr>
<tr><td>Font weight</td><td>Normal</td></tr>
<tr><td>Foreground brush</td><td>Esri_Gray155</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockDialog}">Dialog text</TextBlock>
```

#### Backstage TextBlocks

![BackstageTextBlocks](https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/Backstage.png "BackstageTextBlocks")

* Backstage title

<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>42pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextCaptionActiveBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockBackStageTitle}">Backstage title</TextBlock>
```


* Backstage header

<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>24pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockBackStageHeader}">Backstage header</TextBlock>
```

* Backstage sub-header

<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>20pt</td></tr>
<tr><td>Font weight</td><td>Light</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextCaptionActiveBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockBackStageSubHeader}">Backstage Sub-Header text</TextBlock>
```

* Backstage group header
<table>
<tr>
<th>Attribute</th><th>Value</th>
</tr>
<tr><td>Font Family</td><td>Segoe UI</td></tr>
<tr><td>Font size</td><td>17pt</td></tr>
<tr><td>Font weight</td><td>Normal</td></tr>
<tr><td>Foreground brush</td><td>Esri_TextStyleDefaultBrush</td></tr>
</table>

```xml
<TextBlock Style="{DynamicResource Esri_TextBlockBackStageGroupHeader}">Backstage group header</TextBlock>
```


### Textbox

Default Style: Yes  
Default Font Family: Segoe UI

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes).

```xml
<TextBox Background="{DynamicResource Esri_BackgroundPressedBrush}" 
         Foreground="{DynamicResource Esri_TextStyleDefaultBrush}"></TextBox>
```


[H3ContentHeader]: https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/H3ContentHeader.png "H3 Content Header"
[14Pt]: https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/14pt.png "14 pt Font"
[SemiBold]: https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/SemiBold.png "Semi Bold"
[esriGray155]: https://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/esriGray155.png