This guide demonstrates how to build an ArcGIS Pro add-in. 

```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```
**Prerequisite:** Before you can build your first add-in, you have to install ArcGIS Pro and the corresponding version of the ArcGIS Pro SDK on your development machine. For details on how to install the ArcGIS Pro SDK you can follow the installation instructions in this ProGuide: [Install ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#install-arcgis-pro-sdk-for-net).  

**Note:** The process to create a new project has changed in Visual Studio 2019.  This guide shows the steps to create a new project using Visual Studio 2017.  To create a new project using Visual Studio 2019, refer to this link: [Create new project using Visual Studio 2019](FAQ#how-can-i-create-a-new-arcgis-pro-sdk-visual-studio-project-with-visual-studio-2019)

**Step 1**

Open Visual Studio and select New Project.

![New Project](https://Esri.github.io/arcgis-pro-sdk/images/Common/NewProject.png "New Project")

**Step 2**

On the New Project dialog box, expand the Templates\Visual C#\ArcGIS or Templates\Visual Basic\ArcGIS folder. Select the ArcGIS Pro Add-ins folder (you may have other folders there if you also have the ArcObjects 10.x SDK for .NET installed).

**Step 3**

The ArcGIS Pro Module Add-in Visual Studio project item template displays. Select it and type _ProAppModule_ for the name. Change the location or accept the default. Click OK.

![pro-app-module2](https://Esri.github.io/arcgis-pro-sdk/images/Common/pro-app-module2.png "Module")

**Step 4**

Visual Studio creates a new Visual C# or Visual Basic project for you. For the purposes of this document, Visual C# will be assumed; however, the procedure is almost identical for Visual Basic. You will notice the following content in your new project:

![project-content2](https://Esri.github.io/arcgis-pro-sdk/images/Common/project-content2.png "Add-in Project content")


The Config.daml file opens (by default) in Visual Studio. The Module1.cs file contains your add-in module code. The code will be similar to this:

```cs
internal class Module1 : Module {

    private static Module1 _this = null;

	/// <summary>
    /// Retrieve the singleton instance to this module here
    /// </summary>

    public static Module1 Current {
      get 
	  {
        return _this ?? (_this = (Module1)FrameworkApplication.FindModule("ProAppModule_Module"));
      }
    }
  }
```

Note that the module contains a private reference to your module instance, which is a singleton. The string ProAppModule_Module is your module ID. Framework uses this ID to reference your module in the DAML file and to find your associated module instance in the FindModule method of the FrameworkApplication module. By default, your module class is called Module1. The default namespace is the name you entered on the New Project dialog box, which in this case, is ProAppModule. 

Note also in the Config.daml file that the id attribute of the insertModule tag matches the ID within the Module1.cs file and the className attribute also matches the class name of the module.

```xml

<modules>
    <insertModule id="ProAppModule_Module" className="Module1" autoLoad="false" caption="Module1">

```

**Step 5**

Compile and build the project. If you have errors in your output window, check that you have the ArcGIS Pro application and the ArcGIS Pro SDK for .NET correctly installed. As long as you have not changed the syntax in any of the generated files (from the Project template), there should be no compilation errors.

**Step 6**

Open Windows Explorer. Navigate to the `C:\Users\<Your user name>\Documents\ArcGIS\AddIns\ArcGISPro` folder. You should see the add-in folder for your newly compiled add-in. The name of the folder corresponds to the ID (GUID) of your add-in.

```xml
<AddInInfo id="{8e95b131-d203-4775-9617-07481fbdfa32}" ...
```
Double-click the folder. You will see your add-in file within the folder.

![guid-folder2](https://Esri.github.io/arcgis-pro-sdk/images/Common/guid-folder2.png "Add-in guid")

**Step 7**
Right-click the project title within Visual Studio and select Add > New Item from the Project Context menu.

![new-item2](https://Esri.github.io/arcgis-pro-sdk/images/Common/new-item2.png "Add new item")

From the Visual Studio Add New Item dialog box, choose ArcGIS Pro Button from the list of available ArcGIS Pro SDK Item templates. Keep the default name Button1.cs and click OK.

![item-template2](https://Esri.github.io/arcgis-pro-sdk/images/Common/item-template2.png "Item template")

<!--Note: If your Config.daml file is open in Visual Studio, you get the following prompt:

![config-daml-warning](https://Esri.github.io/arcgis-pro-sdk/images/Common/config-daml-warning.png "DAML warning")

Click Yes or Yes to All. -->

**Step 8**

Within Visual Studio you should now see a new file, Button1.cs, that has been added to your project. Double-click that file and type the following code into the OnClick method:

```cs
 internal class Button1 : Button {

    protected override void OnClick() 
    {
      string uri = ArcGIS.Desktop.Core.Project.Current.URI;
      ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show($"Project uri {uri}");
    }
 }
```

**Step 9**

Build and compile your add-in.

**Step 10**

Place a breakpoint in the margin of your OnClick method and run your add-in in the Visual Studio debugger.

![debug2](https://Esri.github.io/arcgis-pro-sdk/images/Common/debug2.png "Break point")

**Step 11**

ArcGIS Pro starts. Allow ArcGIS Pro to complete its initialization. Create a new empty project using the template of your choice or open one of your existing projects.
![new-pro-project2](https://Esri.github.io/arcgis-pro-sdk/images/Common/new-pro-project2.png "New ArcGIS Pro Project")

**Step 12**

Click Add-In tab and click the Button 1 add-in button.

![add-in-tab2](https://Esri.github.io/arcgis-pro-sdk/images/Common/add-in-tab2.png "Add-in tab")

**Step 13**

Your breakpoint will be hit in Visual Studio. Press F5 or click the Continue button to continue execution. The following message box displays.

![code-break-point2](https://Esri.github.io/arcgis-pro-sdk/images/Common/code-break-point2.png "Code break point")
![msg-box2](https://Esri.github.io/arcgis-pro-sdk/images/Common/msg-box2.png "Message Box")

Click OK. Stop debugging.