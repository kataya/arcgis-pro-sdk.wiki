```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```

<!--This ProGuide explains how to install, upgrade and uninstall ArcGIS Pro SDK for .NET.-->
この ProGuide では、ArcGIS Pro SDK for .NET のインストール、アップグレード、およびアンインストール方法について説明します。

##### In this topic

- [ArcGIS Pro SDK for .NET のインストール](#arcgis-pro-sdk-for-net-のインストール)
- [ArcGIS Pro SDK for .NET のアップグレード](#arcgis-pro-sdk-for-net-のアップグレード)
- [ArcGIS Pro SDK for .NET のアンインストール](#arcgis-pro-sdk-for-net-のアンインストール)
- [プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布](#プライベートギャラリーを使用したarcgis-pro-sdk-for-net-の配布)

***
## ArcGIS Pro SDK for .NET のインストール<!--Install ArcGIS Pro SDK for .NET-->

<!--ArcGIS Pro SDK for .NET templates and utilities are available as Visual Studio extensions (.vsix files). You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. -->
ArcGIS Pro SDK for .NET のテンプレートおよびユーティリティは、Visual Studio 拡張機能 (.vsix ファイル) として提供されています。ArcGIS Pro SDK for .NET のインストールには、管理者アクセスや高度なユーザ権限は必要ありません。 

<!--To install ArcGIS Pro SDK for .NET, complete the following steps:-->
ArcGIS Pro SDK for .NET をインストールするには、以下の手順を実行します。

<!--1. Start Visual Studio.
    * _Visual Studio 2017:_ On the **Tools** menu, choose **Extensions and Updates...**.  This will bring up the Extensions and Update dialog.
    * _Visual Studio 2019:_ On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog.-->
1. Visual Studio を起動します。
    * _Visual Studio 2017:_ **[ツール]** メニュー, **[拡張機能と更新プログラム]** を選択します。.  これにより、[拡張機能と更新プログラム]ダイアログが表示されます。  
    * _Visual Studio 2019:_ **[拡張機能]** メニュー, **[拡張機能の管理]** を選択します。  これにより、[拡張機能の管理]ダイアログが表示されます。  
<!--2. Expand the **Online** folder on the left and choose **Visual Studio Marketplace**.  -->
2. 左側の **Online** フォルダを展開し、**Visual Studio Marketplace** を選択します。  
    ![Online_Option1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Marketplace")  
<!--3. Type **ArcGIS Pro SDK** in the search box in the upper right corner.  Among the search results found, the items you will need are ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) as shown in the following screen shot:  -->
3. 右上の検索ボックスに **ArcGIS Pro SDK** と入力します。  検索結果の中で必要なアイテムは、以下のスクリーン ショットのように、**ArcGIS Pro SDK for .NET** と **ArcGIS Pro SDK for .NET (Utilities)** です。  
    ![Search1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  
<!--4. Choose the ArcGIS Pro SDK for .NET package and click the **Download** button. -->
4. ArcGIS Pro SDK for .NET パッケージを選択し、**ダウンロード** ボタンをクリックします。  
<!--5. ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio windows are closed. Click **Close** to dismiss the dialog and exit Visual Studio.  
    ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  -->
5. Visual Studio のウィンドウを閉じると、ArcGIS Pro SDK for .NET のインストールがスケジュールされます。**[Close（日本語UI：閉じる）]** をクリックしてダイアログを閉じ、Visual Studio を終了します。  
    ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  
<!--6. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation. -->
6. VSIX インストーラ ダイアログが表示されます。**[Modify]** をクリックして ArcGIS Pro SDK for .NET をインストールします。VSIX インストール ウィザードを進めて、インストールを完了させます。  
    ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-2.png "ArcGIS Pro SDK Install")    
<!--7. To install **ArcGIS Pro SDK for .NET (Utilities)** from the Visual Studio Marketplace, choose the ArcGIS Pro SDK for .NET (Utilities) package in the **Extensions and Update** (_Visual Studio 2017_) or **Manage Extensions** (_Visual Studio 2019_) dialog. Click the **Download** button. Install the ArcGIS Pro SDK for .NET (Utilities) package in the same manner explained above.  -->
7. Visual Studio Marketplace から **ArcGIS Pro SDK for .NET (Utilities)** をインストールするには、**拡張機能と更新プログラム** (_Visual Studio 2017_) もしくは **拡張機能の管理** (_Visual Studio 2019_) ダイアログで、ArcGIS Pro SDK for .NET (Utilities) パッケージを選択し、**ダウンロード** ボタンをクリックします。上記と同様の方法で ArcGIS Pro SDK for .NET (Utilities) パッケージをインストールします。  
<!--8. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio.  -->
8. ArcGIS Pro SDK for .NET テンプレート および ユーティリティが Visual Studio にインストールされていることを確認します。  
   <!--
    * _Visual Studio 2017:_  You should see an **ArcGIS** folder within the set of New Project templates for Visual C# and Visual Basic. 
    ![ArcGIS_Pro_Addins_CS1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_CS1.png "ArcGIS Pro SDK templates")  
    * _Visual Studio 2019:_ Access the **Create New Project** option from the Visual Studio start window.   
    ![CreateNewProject_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject_VS2019.png "Create New Project")  
    Filter all the available Project templates by using custom **ArcGIS Pro SDK** _Project Type_ Filter.  You should see ArcGIS Pro SDK templates. 
    ![ArcGIS_Pro_Addins_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_VS2019.png "ArcGIS Pro SDK templates filter") -->
 
    * _Visual Studio 2017:_ Visual C# および Visual Basic の新規プロジェクト テンプレートのセットの中に、**ArcGIS** フォルダが表示されているはずです。 
    ![ArcGIS_Pro_Addins_CS1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_CS1.png "ArcGIS Pro SDK templates")  
    * _Visual Studio 2019:_ Visual Studio のスタート画面から **Create New Project（日本語UI：新しいプロジェクトの作成）** オプションにアクセスします。 
    ![CreateNewProject_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject_VS2019.png "Create New Project")  
    利用可能な全てのプロジェクト テンプレートから、**ArcGIS Pro SDK** _プロジェクトタイプ_ フィルターを利用して、テンプレートをフィルタリングします。そうすると、ArcGIS Pro SDK テンプレートが表示されるはずです。 
    ![ArcGIS_Pro_Addins_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_VS2019.png "ArcGIS Pro SDK templates filter")  

<!--Note: After installation, the Manage Extensions (Visual Studio 2019) or Extensions and Update (Visual Studio 2017) dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.-->
注: インストール後、[拡張機能の管理 (Visual Studio 2019)] または [拡張機能と更新 (Visual Studio 2017)] ダイアログ ボックスを使用して、ArcGIS Pro SDK for .NET パッケージの有効化、無効化、更新、またはアンインストールを行うことができます。

<!--See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.   -->
ArcGIS Pro をカスタマイズして拡張するためのアドインの作成方法については [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) を参照してください。  

## ArcGIS Pro SDK for .NET のアップグレード<!--Upgrade ArcGIS Pro SDK for .NET-->

<!--**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you will already have the newer version of ArcGIS Pro SDK for .NET on your machine. -->
**注意**: Visual Studio で **Automatically update extensions（日本語UI：この拡張機能を自動的に更新する）** オプションがチェックされている場合、ご使用のマシンにはすでに新しいバージョンの ArcGIS Pro SDK for .NET がインストールされています。 

 ![auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
<!--**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you will encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  Enable/disable auto-updates per extension in **Tools -> Extensions and Update** (_Visual Studio 2017_) or **Extension -> Manage Extensions** (_Visual Studio 2019_).  Enable/disable auto-updates at a global level through **Tools -> Options**.-->
**この機能をオフにすることを推奨します。** この Visual Studio の拡張機能の自動更新を使用すると、古いバージョンの ArcGIS Pro を新しいバージョンの ArcGIS Pro SDK (Visual Studio で自動的にアップグレードされたもの) で使用している状態になってしまう場合があります。このような場合、SDK を使用して ArcGIS Pro アドインを作成しようとするとエラーが発生します。拡張機能ごとの自動更新の有効 / 無効の切り替えは、 **[ツール] -> [拡張機能と更新]** (_Visual Studio 2017_) もしくは **[拡張機能] -> [拡張機能の管理]** (_Visual Studio 2019_) で行います。グローバル レベルでの自動更新の有効 / 無効の切り替えは、**[ツール] -> [オプション]** で行います。

<!--**Note:** Auto-update of selected extensions can be turned off. We recommend that you use this feature to turn off the update of ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) extension packages.-->
**注:** Auto-update of selected extensions（日本語UI：この拡張機能を自動的に更新する）はオフにすることが可能です。ArcGIS Pro SDK for .NET と ArcGIS Pro SDK for .NET (Utilities) エクステンションパッケージのアップグレードは、この自動的に更新するオプションはオフにして行うことを推奨しています。

 ![turn-off-auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/turn-off-auto-update.png "Automatically update extensions")

<!--If you do not have the **Automatically update extensions** option checked in Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:-->
Visual Studio で **Automatically update extensions（日本語UI：この拡張機能を自動的に更新する）** オプションがチェックされていない場合、以下の手順にしたがって ArcGIS Pro SDK for .NET を新しいバージョンにアップグレードしてください。
<!--

1. Start Visual Studio.
    * _Visual Studio 2017:_ On the **Tools** menu, choose **Extensions and Updates...**.  This will bring up the Extensions and Update dialog.
    * _Visual Studio 2019:_ On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
2. Expand the **Updates** folder on the left and choose **Visual Studio Marketplace**.
3. When an update for these products are available, ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.
4. Choose ArcGIS Pro SDK for .NET and click the **Update** button.
5. ArcGIS Pro SDK for .NET will be scheduled for update when Visual Studio windows are closed. Click Close to dismiss the dialog and exit Visual Studio.  The VSIX Installer dialog will appear. Click Modify to update ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the update installation.
6. Choose the ArcGIS Pro SDK for .NET (Utilities) package from **Visual Studio Marketplace**. Click the **Update** button. Update the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  
7. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are updated in Visual Studio by checking the version of the packages on the **Extensions and Updates** (_Visual Studio 2017_) or the **Manage Extensions** (_Visual Studio 2019_) dialog box in Visual Studio.  
    ![new-version-vsix.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")-->
 
1. Visual Studio を起動します。
    * _Visual Studio 2017:_ **[ツール]** メニュー, **[拡張機能と更新プログラム]** を選択します。.  これにより、[拡張機能と更新プログラム] ダイアログが表示されます。  
    * _Visual Studio 2019:_ **[拡張機能]** メニュー, **[拡張機能の管理]** を選択します。  これにより、[拡張機能の管理] ダイアログが表示されます。  
2. 左の **Updates（日本語UI：更新プログラム）** フォルダを展開し、 **Visual Studio Marketplace** を選択します。
3. これらの製品のアップデートが利用可能になると、ArcGIS Pro SDK for .NET および ArcGIS Pro SDK for .NET (Utilities) がアップデート対象のパッケージとしてリストされます。
4. ArcGIS Pro SDK for .NET を選択して、 **Update（日本語UI：更新）** ボタンをクリックします。
5. ArcGIS Pro SDK for .NET の更新は、Visual Studio のウィンドウが閉じられたときにスケジュールされます。[閉じる] をクリックしてダイアログを閉じ、Visual Studio を終了します。VSIX インストーラ ダイアログが表示されます。[Modify] をクリックして ArcGIS Pro SDK for .NET を更新します。VSIX インストール ウィザードを続行して、更新のインストールを完了します。
6. **Visual Studio Marketplace** から ArcGIS Pro SDK for .NET (Utilities) パッケージを選択します。 **Update（日本語UI：更新）** ボタンをクリックします。ArcGIS Pro SDK for .NET (Utilities) パッケージが同様にアップデートされます。  
7. Visual Studio の **[拡張機能と更新]** (_Visual Studio 2017_) または **[拡張機能の管理]** (_Visual Studio 2019_) ダイアログ ボックスでパッケージのバージョンを確認し、新しい ArcGIS Pro SDK for .NET templates および utilities が Visual Studio で更新されていることを確認します。  
    ![new-version-vsix.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")

<!--**Note:** There is a known issue with using auto updates in the Visual Studio 2019 **Community Edition**.  [Visual Studio 2019 Automatic Update not working](https://developercommunity.visualstudio.com/content/problem/848202/visual-studio-2019-automatic-update-not-working.html)-->
**注意:** Visual Studio 2019 **Community Edition** の拡張機能を自動的に更新する機能は既知の制限があります。詳細は、 [Visual Studio 2019 Automatic Update not working](https://developercommunity.visualstudio.com/content/problem/848202/visual-studio-2019-automatic-update-not-working.html) を参照してください。

<!--If you encounter this issue you can:
* [Uninstall ArcGIS Pro SDK](#uninstall-arcgis-pro-sdk-for-net) using the Manage Extensions dialog.
* [Install ArcGIS Pro SDK](#install-arcgis-pro-sdk-for-net) from the Visual Studio marketplace.-->
この問題が発生した場合は、以下の手順を実行してください。
* [拡張機能の管理]ダイアログから [ArcGIS Pro SDK のアンインストール](#uninstall-arcgis-pro-sdk-for-net)
* Visual Studio Marketplace から [ArcGIS Pro SDK のインストール](#install-arcgis-pro-sdk-for-net)

## ArcGIS Pro SDK for .NET のアンインストール<!--Uninstall ArcGIS Pro SDK for .NET-->

<!--1. Start Visual Studio.  
    * _Visual Studio 2017:_ On the **Tools** menu, choose **Extensions and Updates...**.  This will bring up the Extensions and Update dialog.
    * _Visual Studio 2019:_ On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Expand the **Installed** folder on the left and choose **All**.   
1. Find the ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) packages and click the **Uninstall** button.  
 ![vsix-uninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  -->
1. Visual Studio を起動します。  
    * _Visual Studio 2017:_ **[ツール]** メニュー, **[拡張機能と更新プログラム]** を選択します。これにより、[拡張機能と更新プログラム] ダイアログが表示されます。
    * _Visual Studio 2019:_ **[拡張機能]** メニュー, **[拡張機能の管理]** を選択します。これにより[拡張機能の管理] ダイアログが表示されます。 
1. 左側の **Installed（日本語UI：インストール済み）** フォルダを展開して、**すべて** を選択します。   
1. ArcGIS Pro SDK for .NET と ArcGIS Pro SDK for .NET (Utilities) パッケージを探索して、**Uninstall（日本語UI：アンインストール）** ボタンをクリックします。  
 ![vsix-uninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

##  プライベートギャラリーを使用したArcGIS Pro SDK for .NET の配布<!--Distribute ArcGIS Pro SDK for .NET using a private gallery-->

![private-gallery.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/private-gallery.png "Private gallery")

<!--You can share ArcGIS Pro SDK for .NET by posting the VSIX  packages to a private gallery on the intranet for your organization.  Use the instructions from Visual Studio's [Private Galleries](https://docs.microsoft.com/en-us/visualstudio/extensibility/private-galleries) documentation to set up your own portal from which your users can install ArcGIS Pro SDK for .NET.-->
組織のイントラネット上のプライベートギャラリーに VSIX パッケージを追加することで、ArcGIS Pro SDK for .NET を共有することができます。Visual Studio からユーザーが ArcGIS Pro SDK for .NET をインストールできるように独自のポータルを設定するには、[プライベートギャラリー](https://docs.microsoft.com/ja-jp/visualstudio/extensibility/private-galleries) のドキュメントの説明を参照してください。

<!--You can download ArcGIS Pro SDK for .NET from "My Esri" (http://my.esri.com) or from [Visual Studio Marketplace](https://marketplace.visualstudio.com/).-->
ArcGIS Pro SDK for .NET は、"My Esri" (http://my.esri.com) もしくは　[Visual Studio Marketplace](https://marketplace.visualstudio.com/) からダウンロード可能です。  
