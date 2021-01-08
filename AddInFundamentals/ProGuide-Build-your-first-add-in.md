<!--This guide demonstrates how to build an ArcGIS Pro add-in. -->
このガイドでは ArcGIS Pro アドイン のビルド方法を説明します。

```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```
<!--**Prerequisite:** Before you can build your first add-in, you have to install ArcGIS Pro and the corresponding version of the ArcGIS Pro SDK on your development machine. For details on how to install the ArcGIS Pro SDK you can follow the installation instructions in this ProGuide: [Install ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#install-arcgis-pro-sdk-for-net).  -->
**前提条件:** 初めてアドインをビルドする前に、ArcGIS Pro と対応するバージョンの ArcGIS Pro SDK を開発用マシンにインストールする必要があります。ArcGIS Pro SDK のインストール方法の詳細については、[Install ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#install-arcgis-pro-sdk-for-net) のインストール手順に従ってください。  

<!--**Note:** The process to create a new project has changed in Visual Studio 2019.  This guide shows the steps to create a new project using Visual Studio 2017.  To create a new project using Visual Studio 2019, refer to this link: [Create new project using Visual Studio 2019](FAQ#how-can-i-create-a-new-arcgis-pro-sdk-visual-studio-project-with-visual-studio-2019)-->
**注:** Visual Studio 2019 では新規プロジェクトを作成する手順が変更されました。 このガイドでは、Visual Studio 2017 を使用して新規プロジェクトを作成する手順を説明します。 Visual Studio 2019 を使用して新規プロジェクトを作成するには、こちらのリンク（[Create new project using Visual Studio 2019](FAQ#how-can-i-create-a-new-arcgis-pro-sdk-visual-studio-project-with-visual-studio-2019)）を参照してください。

**Step 1**

<!--Open Visual Studio and select New Project.-->
Visual Studio を起動して、新規プロジェクトを選択します。

![New Project](https://Esri.github.io/arcgis-pro-sdk/images/Common/NewProject.png "New Project")

**Step 2**

<!--On the New Project dialog box, expand the Templates\Visual C#\ArcGIS or Templates\Visual Basic\ArcGIS folder. Select the ArcGIS Pro Add-ins folder (you may have other folders there if you also have the ArcObjects 10.x SDK for .NET installed).-->
新規プロジェクトのダイアログで、 Templates\Visual C#\ArcGIS もしくは Templates\Visual Basic\ArcGIS フォルダを展開します。ArcGIS Pro Add-ins フォルダを選択します (ArcObjects 10.x SDK for .NET がインストールされている場合は、他のフォルダがあるかもしれません)。

**Step 3**

<!--The ArcGIS Pro Module Add-in Visual Studio project item template displays. Select it and type _ProAppModule_ for the name. Change the location or accept the default. Click OK.-->
ArcGIS Pro モジュール アドイン Visual Studio プロジェクト アイテム テンプレートが表示されます。これを選択し、名前に _ProAppModule_ と入力します。場所を変更するか、デフォルトのままにします。[OK] をクリックします。

![pro-app-module2](https://Esri.github.io/arcgis-pro-sdk/images/Common/pro-app-module2.png "Module")

**Step 4**

<!--Visual Studio creates a new Visual C# or Visual Basic project for you. For the purposes of this document, Visual C# will be assumed; however, the procedure is almost identical for Visual Basic. You will notice the following content in your new project:-->
Visual Studioで、新しいVisual C# またはVisual Basic プロジェクトを作成します。このドキュメントでは、Visual C# を想定していますが、手順は Visual Basic の場合もほぼ同じです。新しいプロジェクトでは以下の内容が含まれていることに気づくでしょう。

![project-content2](https://Esri.github.io/arcgis-pro-sdk/images/Common/project-content2.png "Add-in Project content")


<!--The Config.daml file opens (by default) in Visual Studio. The Module1.cs file contains your add-in module code. The code will be similar to this:-->
(デフォルトでは) Config.daml ファイルがVisual Studio 内で開きます。Module1.cs ファイルにはアドイン モジュールのコードが含まれています。コードは以下のようになっています。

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

<!--Note that the module contains a private reference to your module instance, which is a singleton. The string ProAppModule_Module is your module ID. Framework uses this ID to reference your module in the DAML file and to find your associated module instance in the FindModule method of the FrameworkApplication module. By default, your module class is called Module1. The default namespace is the name you entered on the New Project dialog box, which in this case, is ProAppModule. -->
モジュールには、シングルトンであるモジュール インスタンスへのプライベート参照が含まれていることに注意してください。"ProAppModule_Module" の文字列はモジュール ID です。Framework はこの ID を使用して、DAML ファイル内のモジュールを参照し、FrameworkApplication モジュールの FindModule メソッドで関連するモジュールのインスタンスを見つけます。デフォルトでは、モジュールクラスは Module1 と呼ばれています。デフォルトの名前空間は、新規プロジェクトのダイアログボックスで入力した名前で、この場合は ProAppModule です。 

<!--Note also in the Config.daml file that the id attribute of the insertModule tag matches the ID within the Module1.cs file and the className attribute also matches the class name of the module.-->
Config.daml ファイルでは、insertModule タグの id 属性が Module1.cs ファイル内の ID と一致し、className 属性がモジュールのクラス名と一致していることにも注意してください。

```xml

<modules>
    <insertModule id="ProAppModule_Module" className="Module1" autoLoad="false" caption="Module1">

```

**Step 5**

<!--Compile and build the project. If you have errors in your output window, check that you have the ArcGIS Pro application and the ArcGIS Pro SDK for .NET correctly installed. As long as you have not changed the syntax in any of the generated files (from the Project template), there should be no compilation errors.-->
プロジェクトをコンパイルしてビルドします。出力ウィンドウにエラーが表示される場合は、ArcGIS Pro アプリケーションと ArcGIS Pro SDK for .NET が正しくインストールされていることを確認してください。（プロジェクト テンプレートから）生成されたファイルの構文を変更していない限り、コンパイル エラーは発生しないはずです。

**Step 6**

<!--Open Windows Explorer. Navigate to the `C:\Users\<Your user name>\Documents\ArcGIS\AddIns\ArcGISPro` folder. You should see the add-in folder for your newly compiled add-in. The name of the folder corresponds to the ID (GUID) of your add-in.-->
エクスプローラーを開きます。`C:\Users\<ユーザー名>\Documents\ArcGISAddInsArcGISPro` フォルダに移動します。新しくコンパイルしたアドイン フォルダが表示されているはずです。フォルダ名は、アドインのID (GUID) に対応しています。

```xml
<AddInInfo id="{8e95b131-d203-4775-9617-07481fbdfa32}" ...
```
<!--Double-click the folder. You will see your add-in file within the folder.-->
フォルダをダブルクリックします。フォルダ内にアドイン ファイルが表示されます。

![guid-folder2](https://Esri.github.io/arcgis-pro-sdk/images/Common/guid-folder2.png "Add-in guid")

**Step 7**
<!--Right-click the project title within Visual Studio and select Add > New Item from the Project Context menu.-->
Visual Studio 内のプロジェクト タイトルを右クリックし、プロジェクト コンテキスト メニューから[Add] → [New Item] （日本語UI：[追加] → [新しい項目]）を選択します。

![new-item2](https://Esri.github.io/arcgis-pro-sdk/images/Common/new-item2.png "Add new item")

<!--From the Visual Studio Add New Item dialog box, choose ArcGIS Pro Button from the list of available ArcGIS Pro SDK Item templates. Keep the default name Button1.cs and click OK.-->
Visual Studio の新しい項目の追加 ダイアログ ボックスで、使用可能な ArcGIS Pro SDK アイテム テンプレートから ArcGIS Pro ボタン を選択します。デフォルトの名前 Button1.cs のままにして、[Add]（日本語UI：[追加]） をクリックします。

![item-template2](https://Esri.github.io/arcgis-pro-sdk/images/Common/item-template2.png "Item template")

<!--Note: If your Config.daml file is open in Visual Studio, you get the following prompt:

![config-daml-warning](https://Esri.github.io/arcgis-pro-sdk/images/Common/config-daml-warning.png "DAML warning")

Click Yes or Yes to All. -->

**Step 8**

<!--Within Visual Studio you should now see a new file, Button1.cs, that has been added to your project. Double-click that file and type the following code into the OnClick method:-->
Visual Studio 内でプロジェクトに追加された Button1.cs という新しいファイルが表示されているはずです。そのファイルをダブルクリックし、次のコードを OnClick メソッドに入力してください。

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

<!--Build and compile your add-in.-->
アドインをビルドし、コンパイルします。

**Step 10**

<!--Place a breakpoint in the margin of your OnClick method and run your add-in in the Visual Studio debugger.-->
OnClick メソッドの余白にブレークポイントを設定し、Visual Studio デバッガでアドインを実行します。

![debug2](https://Esri.github.io/arcgis-pro-sdk/images/Common/debug2.png "Break point")

**Step 11**

<!--ArcGIS Pro starts. Allow ArcGIS Pro to complete its initialization. Create a new empty project using the template of your choice or open one of your existing projects.-->
ArcGIS Pro が起動します。ArcGIS Pro の初期化が完了するまで待ちます。任意のテンプレートを使用して新しい空のプロジェクトを作成するか、既存のプロジェクトの 1 つを開きます。
![new-pro-project2](https://Esri.github.io/arcgis-pro-sdk/images/Common/new-pro-project2.png "New ArcGIS Pro Project")

**Step 12**

<!--Click Add-In tab and click the Button 1 add-in button.-->
アドイン タブをクリックして、Button 1 のアドイン ボタンをクリックします。

![add-in-tab2](https://Esri.github.io/arcgis-pro-sdk/images/Common/add-in-tab2.png "Add-in tab")

**Step 13**

<!--Your breakpoint will be hit in Visual Studio. Press F5 or click the Continue button to continue execution. The following message box displays.-->
Visual Studio でブレークポイントがヒットします。[F5] を押すか、[続行] ボタンをクリックして実行を続けます。以下のメッセージ・ボックスが表示されます。

![code-break-point2](https://Esri.github.io/arcgis-pro-sdk/images/Common/code-break-point2.png "Code break point")
![msg-box2](https://Esri.github.io/arcgis-pro-sdk/images/Common/msg-box2.png "Message Box")

<!--Click OK. Stop debugging.-->
[OK]をクリックし、その後、デバッグを停止します。