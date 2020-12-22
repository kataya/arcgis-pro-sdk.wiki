This guide demonstrates how to code your own custom states and conditions. 

```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```

**Background**

If you want a refresher or need help on how to build an add-in, read [ProGuide: Build Your 1st Add-in](ProGuide-Build-Your-First-Add-in).<br/>
**Overview**

There are three basic steps to creating and using states and conditions. 

1. Define the condition (based on a state or combination of states)
2. Create a method or property to toggle the state
3. Link the condition to a UI element 

Use the method or property created in step 2 to modify the state value in response to some application change. This forces the condition to be re-evaluated and the UI to update.

Assume you have an add-in that contains two buttons on the UI. The first is a toggle button that controls the status of the state. The second button responds to the state through a condition.  

[Using Esri Defined Conditions](#using-esri-defined-conditions)

**Step 1**: Define the condition

Define the condition in the DAML. Remember that conditions live outside the module tags. Our condition depends on a single state - "example_state". When it is true the condition will be true. When it is false the condition will be false.

```xml
  <conditions>
    <!-- our custom condition -->
    <insertCondition id="example_state_condition" caption="Example state">
      <!-- our condition is set true or false based on this underlying state -->
      <state id="example_state" />
    </insertCondition>
  </conditions>
```

**Note:** Set autoLoad = true if your Module needs to evaluate the initial condition (true, false) at startup.

```xml
...
  <modules>
    <insertModule id="ConditionsAndStates_Module" className="Module1" 
	              autoLoad="true" caption="Module1">
...
```

More complex conditions can be constructed that apply boolean operators such as "and", "not", "or" to its underlying states. To see examples, examine the Pro daml files and search for `conditions`. For example [ADCore.daml.xml](https://github.com/esri/arcgis-pro-sdk/blob/master/DAML/ADCore.daml.xml)


**Step 2**: Create a method to toggle the state

```C#

#region Toggle State
/// <summary>
/// Activate or Deactivate the specified state. State is identified via
/// its name. Listen for state changes via the DAML <b>condition</b> attribute
/// </summary>
/// <param name="stateID"></param>
public static void ToggleState(string stateID) 
{
   if (FrameworkApplication.State.Contains(stateID)) 
   {
      FrameworkApplication.State.Deactivate(stateID);
   } 
   else 
   {
      FrameworkApplication.State.Activate(stateID);
   }
}

#endregion Toggle State
```

**Step 3**: Link the condition to a UI element

In this instance, the condition is linked to a button on the ribbon.

```xml
<!-- associate our condition with the enabled state of the button 
     via the "condition" attribute -->
<button id="esri_sdk_RespondToAppStateBtn" caption="Respond to state" 
        className="RespondToStateButton" loadOnClick="true" 
		smallImage="Images\GenericButtonBlack16.png"
		largeImage="Images\GenericButtonBlack32.png"
		condition="example_state_condition">
   <tooltip heading="Respond To State Button">
        Listens for the condition named <b>example_state_condition</b>
	 <disabledText>The <b>example_state_condition</b> is False
	 </disabledText>
   </tooltip>
</button>
```

In this example, modifying the state value is achieved through an additional button whose OnClick event calls the ToggleState method with the _example_state_ parameter.

<br/>

### Using Esri Defined Conditions

It is possible to build complex conditions based off of a number of states.   For example

```xml
<insertCondition id="myCondition" caption="My Condition">
   <or>
      <state id="state1"/>
      <state id="state2"/>
   </or>
</insertCondition>

<insertCondition id="myCondition2" caption="My Condition 2">
   <and>
      <not>
         <state id="state1"/>
      </not>
      <not>
         <state id="state3"/>
      </not>
   </and>
</insertCondition>
```

You can use your own states or any of the Esri defined states in your conditions. 

To use Esri defined conditions, you need to determine their state definition.  You can accomplish this by searching for the condition in the appropriate module daml file.   For example esri_mapping_xxx condition can be found in the (install_folder)\bin\Extensions\Mapping\ADMapping.daml file. However, the [ArcGIS Pro DAML ID Reference](ArcGIS-Pro-DAML-ID-Reference) wiki page provides you links to all DAML entries in all the public extensions online if you prefer.

Note: There are some special Esri conditions - such as `esri_mapping_mapPane` and `esri_mapping_layoutPane` that are based off **pane ids**. In this way, a condition can be set true or false depending on whether or not a given view type is active or not.