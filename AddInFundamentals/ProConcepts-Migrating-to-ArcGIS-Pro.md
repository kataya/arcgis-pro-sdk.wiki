<!--This document is an overview of approaches, best practices, and implementation considerations for migrating ArcMap customizations to ArcGIS Pro, using the ArcGIS Pro SDK for Microsoft .NET. -->
このドキュメントは、ArcGIS Pro SDK for Microsoft .NET を使用して ArcMap のカスタマイズを ArcGIS Pro に移行する際のアプローチ、ベストプラクティス、および実装上の考慮事項の概要を説明しています。 

```
    Language:      C#
    Subject:       Framework
    Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
    Organization:  Esri, http://www.esri.com
    Date:          11/24/2020 
    ArcGIS Pro:    2.7  
    Visual Studio: 2017, 2019
```

<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [概要](#概要)
 * [カスタマイズ パターン](#カスタマイズ-パターン)
   * [アドイン パターン](#アドイン-パターン)
   * [アドイン と 構成 の比較](#アドイン-と-構成-の比較)
   * [ライセンスの実装](#ライセンスの実装)
 * [プログラミング パターン](#プログラミング-パターン)
   * [WPF と MVVM](#wpf-と-mvvm)
   * [デスクトップ アプリケーション マークアップ言語, DAML](#デスクトップ-アプリケーション-マークアップ言語-daml)
   * [非同期プログラミング](#非同期プログラミング)
   * [スタイル](#スタイル)
 * [ArcGIS Pro への移行](#arcgis-pro-への移行)
   * [ArcGIS Pro SDKの習得](#arcgis-pro-sdkの習得)
   * [User Feedback](#user-feedback)
   * [The ArcGIS Marketplace](#the-arcgis-marketplace)


## 概要 <!--Overview-->
<!--This document covers common, high-level approaches for migrating traditional desktop customizations for developers and managers who are new to the ArcGIS Pro SDK and are approaching initial strategy, architecture and application design decisions.-->
このドキュメントでは、ArcGIS Pro SDK を初めて使用し、初期戦略, アーキテクチャ, およびアプリケーション設計の決定に取りかかる開発者や管理者のために、従来のデスクトップのカスタマイズを移行するための一般的なハイレベルなアプローチについて説明しています。

<!--The ArcGIS Pro SDK is released along with each new release of ArcGIS Pro.  The Pro SDK is based on the add-in extensibility pattern, first introduced with ArcGIS 10.0, and leverages modern Microsoft .NET features and patterns. These customizations known as "add-ins" are packaged within a single, compressed, zip file which can be easily shared and installed.  Add-ins are flexible, and can provide for different levels of customization which tailor ArcGIS Pro for specific users’ needs, such as providing a new set of custom Pro tools for a complex editing workflow, or a custom spatial analysis processing routine.-->
ArcGIS Pro SDK は、ArcGIS Pro の新しいリリースごとにリリースされます。Pro SDK は、ArcGIS 10.0 で初めて導入されたアドイン 拡張パターンに基づいており、最新の Microsoft .NET の機能とパターンを活用しています。"アドイン" として知られるこれらのカスタマイズは、1 つの圧縮された zip ファイルにパッケージ化されており、簡単に共有してインストールすることができます。アドインは柔軟性があり、ArcGIS Pro を特定のユーザのニーズに合わせ、複雑な編集ワーク フローのための新しいカスタム Pro ツールセットを提供したり、カスタム空間解析処理ルーチンを提供したり、というようなさまざまなレベルのカスタマイズを提供することができます。

<!--This document is divided into four sections:-->
このドキュメントは4つのセクションに分かれています。
<!--* **Customization Patterns** – The common patterns for customizing ArcGIS Pro.  This includes approaches and considerations such as when to use an add-in or a solution configuration.

* **Programming Patterns** – The main patterns used when programming with the Pro SDK, such as WPF, MVVM, and asynchronous programming.

* **Learning ArcGIS Pro** – Tips and resources for learning ArcGIS Pro, as having a good understanding of Pro and its new capabilities is essential for your customization work.

* **Learning the ArcGIS Pro SDK** – Tips and resources for learning the Pro SDK, with suggestions on the key concepts to focus on when getting started.-->

* **Customization Patterns** – ArcGIS Pro をカスタマイズするための一般的なパターン。 アドイン や ソリューション構成 を使用するタイミングなど、アプローチや考慮すべき点が含まれています。

* **Programming Patterns** – WPF、MVVM、非同期プログラミングなど、Pro SDKでプログラミングする際に使用する主なパターンを紹介します。

* **Learning ArcGIS Pro** – カスタマイズ作業には、Pro とその新しい機能を十分に理解しておくことが不可欠であるため、ArcGIS Pro を学習するための ティップス や リソース を紹介しています。

* **Learning the ArcGIS Pro SDK** – 始める際に注目すべきキーコンセプトを提案している、Pro SDK を学習するための ティップス や リソース を紹介しています。


## カスタマイズ パターン <!--Customization Patterns-->

<!--When approaching ArcGIS Pro customization, it’s helpful to consider the level of extensibility you need.  The following are three approaches to extending ArcGIS Pro, listed from lowest to highest complexity:-->
ArcGIS Pro のカスタマイズに取りかかる際には、必要な拡張性のレベルを考慮すると役に立ちます。 以下に、ArcGIS Pro を拡張するための 3 つのアプローチを、難易度の低いものから高いものまで順に示します。


<!--* **Configure UI through settings, and workflows through Tasks.** This low complexity approach works best when the functionality you need is covered by existing Pro tools and capabilities, and you want to organize your Pro project and workflow. In this case you may just need to make some modifications to the UI, such as in [customizing the Pro ribbon](https://pro.arcgis.com/en/pro-app/get-started/customize-the-ribbon.htm). You can also use Pro [Tasks](http://pro.arcgis.com/en/pro-app/help/tasks/whatistask.htm), which allow you to configure repeatable workflows and embed Pro's out of the box tools, geoprocessing tools, and your own geoprocessing models.

* **Automate using geoprocessing and Python.** The next approach, is the creation of geoprocessing models with [ModelBuilder](http://pro.arcgis.com/en/pro-app/help/analysis/geoprocessing/modelbuilder/what-is-modelbuilder-.htm), and the development of Python scripts using [ArcPy](http://pro.arcgis.com/en/pro-app/arcpy/get-started/what-is-arcpy-.htm). With this approach, you can create powerful, repeatable scripts for the automating of common tasks and operations.

* **Extend with your own custom tools and solutions using the Pro SDK.**  The most advanced approach is development of your own add-ins with the Pro SDK.  Using Microsoft Visual Studio and .NET, it’s possible to develop sophisticated Pro add-ins which integrate your tools and workflows directly into the Pro UI to provide a seamless user experience.  Also, developers can build solution configurations, a more advanced form of add-in, which can provide users with a custom start-up experience tailored for your organization or industry.-->
* **設定によるUI の構成とタスク によるワークフローの実現** この複雑さの少ないアプローチは、必要な機能が既存のProツールや機能でカバーされており、Pro プロジェクトやワークフローを整理したい場合に最適です。この場合は、[Customizing the Pro ribbon](https://pro.arcgis.com/en/pro-app/get-started/customize-the-ribbon.htm)のように、UI に若干の変更を加える必要があるかもしれません。また、Pro の [Tasks](http://pro.arcgis.com/en/pro-app/help/tasks/whatistask.htm)を使用して、繰り返し可能なワークフローを設定したり、Pro のツールやジオプロセシングツール、独自のジオプロセシングモデル を埋め込むこともできます。

* **ジオプロセシング とPython を使って自動化** 次のアプローチは、[ModelBuilder](http://pro.arcgis.com/en/pro-app/help/analysis/geoprocessing/modelbuilder/what-is-modelbuilder-.htm)でジオプロセシングモデルを作成し、[ArcPy](http://pro.arcgis.com/en/pro-app/arcpy/get-started/what-is-arcpy-.htm)を使ってPython スクリプトを開発する方法です。このアプローチでは、一般的なタスクや操作を自動化するための強力で再現性の高いスクリプトを作成することができます。

* **Pro SDK を使用して、独自のカスタム ツール や ソリューションで拡張**  最も高度なアプローチは、Pro SDK を使用して独自のアドイン を開発することです。Microsoft Visual Studio と .NET を使用して、ツールやワークフローを直接Pro UI に統合し、シームレスなユーザーエクスペリエンスを提供する洗練されたPro アドイン を開発することができます。また、開発者は、より高度なアドインの形態であるソリューション 構成を構築することができ、組織や業界に合わせたカスタム起動エクスペリエンスをユーザーに提供することができます。

![ArcGIS Pro SDK - Pro extending options](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Migrating-to-ArcGIS-Pro/ArcGIS%20Pro%20SDK%20-%20Pro%20extending%20options.jpg)
 
<!--In evaluating these options, there are some implementation trade-offs with each. For example, the lower-complexity "Configure" option will leverage core, out-of-the-box tools with some configuration steps, such as using Tasks. This approach can be easier and faster to implement and maintain.  Sometimes, using a set of core, out of the box tools configured in a set of steps within a task may be all you require.  From a project standpoint, this approach usually is the easiest (of the three) to implement and maintain.  No programming or development time is required and future upgrades of Pro will not require rework as there are no custom code changes to consider.  -->
これらのオプションを評価する際には、それぞれの実装上のトレードオフがあります。例えば、複雑さの低い「構成（設定）」によるオプションは、タスクの使用など、いくつかの設定ステップを伴うコアのすぐに使えるツールを活用します。このアプローチは、実装と保守がより簡単かつ迅速になります。場合によっては、タスク内の一連のステップで構成されたコア ツールのセットを使用するだけで十分な場合もあります。プロジェクトの観点から見ると、このアプローチは通常、（3つのアプローチの中で）実装と保守が最も簡単です。プログラミングや開発に時間をかける必要がなく、カスタムコードの変更を考慮する必要がないため、将来的にPro をアップグレードする際に手直しをする必要がありません。  

<!--Also, configuration may be a simple way for a small team to get started quickly, confirm if the workflow steps and information products are indeed required for the solution, and then later consider improvements.  However, if your workflow is used frequently, or involves a large number of complex steps, it may become somewhat unwieldy for your users. They may prefer a solution that is more tailored, allowing them to complete their tasks faster, and in a more automated way. This is a good opportunity to consider advancing your approach and automate steps with Python or geoprocessing, or consider developing a custom add-in with the Pro SDK.-->
また、設定は少人数のチームがすぐに始められ、ワークフローのステップや情報製品がソリューションに本当に必要なものかどうかを確認し、後から改善を検討するための、簡単な方法かもしれません。しかし、ワークフローが頻繁に使用されたり、複雑なステップが多数含まれていたりすると、ユーザーにとっては扱いにくいものになる可能性があります。ユーザーは、より迅速に、より自動化された方法でタスクを完了できるような、よりカスタマイズされたソリューションを好むかもしれません。これは、アプローチを進化させ、Python やジオプロセシング でステップを自動化したり、Pro SDKを使ったカスタム アドインの開発を検討する良い機会です。

<!--Developers, analysts and managers are encouraged to opt for a lean approach which will give users the efficiency and functionality needed for the least amount of development.  In some cases, the right option may be a combination of all three approaches. For example, if a single team's project requires a streamlined UI with a data management function, it's possible that simply [customizing the Pro ribbon](http://pro.arcgis.com/en/pro-app/get-started/customize-the-ribbon.htm) and providing a [geoprocessing tool in the Pro favorites](http://pro.arcgis.com/en/pro-app/help/analysis/geoprocessing/basics/save-geoprocessing-tools-in-your-project.htm) as part of a shared project could be a viable approach, rather than the more involved development of an add-in or solution configuration.-->
開発者、アナリスト、管理者は、最小限の開発で必要な効率と機能をユーザーに提供するリーン開発の手法を選択することをお勧めします。場合によっては、3つのアプローチをすべて組み合わせたものが適切な選択肢となることもあります。例えば、単一チームのプロジェクトでデータ管理機能を備えた合理化されたUI が必要な場合、アドイン や ソリューション構成 の開発に手間取るよりも、共有プロジェクトの一部として [Customizing the Pro ribbon](http://pro.arcgis.com/en/pro-app/get-started/customize-the-ribbon.htm) と [Geoprocessing tool in the Pro favorites](http://pro.arcgis.com/en/pro-app/help/analysis/geoprocessing/basics/save-geoprocessing-tools-in-your-project.htm) を提供するだけの方が、実行可能なアプローチになる可能性があります。

<!--Still, when you require new Pro tools which involve interaction with maps, scenes, etc. and go beyond basic configuration and automation, or require customizing the Pro UI, this is when you will need to consider developing an add-in using the Pro SDK.  Developing an add-in with the SDK can be an excellent choice for accuracy and productivity.  Also, when you want to consistently refine or streamline the Pro UI, and provide new, unique and time-saving capabilities, this is where an add-in can be very beneficial. -->
それでも、マップやシーンなどとの対話的な操作を伴う新しいPro ツールが必要で、基本的な設定や自動化を超えている場合や、Pro UI のカスタマイズが必要な場合は、Pro SDK を使用したアドイン の開発を検討する必要があります。SDK を使用してアドイン を開発することは、精度と生産性の面で優れた選択となります。また、Pro UI を一貫して改良または合理化し、新しくユニークで時間を節約できる機能を提供したい場合にも、アドイン は非常に有益なものとなります。  

### アドイン パターン <!--Add-in Patterns-->

<!--There are three customization patterns for Pro add-ins:-->
Pro アドインのカスタマイズ パターンは3つあります。

<!--* Traditional add-ins (.esriAddinX file) – which provide extensive Pro customization capabilities

* Solution Configurations (.proConfigX file) – which provide the capabilities of traditional add-ins, plus additional start-up capabilities for custom branding, UI and user experience.

* Plugin Data Sources (.esriPlugin) - a specialized add-in pattern which allows developers to wrap custom (unsupported) data sources to allow them to be used in Pro. Consult [ProConcepts Geodatabase](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase) and [ProGuide Plugin Datasource](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-Plugin-Datasources) for more information.-->
* 従来のアドイン (.esriAddinX ファイル) – 豊富なPro のカスタマイズ機能を提供します

* ソリューション構成 (.proConfigX ファイル) – 従来のアドイン機能に加え、カスタムブランディング、UI、ユーザーエクスペリエンスのための、追加のスタートアップ機能を提供します。

* Plugin データソース (.esriPlugin) - 開発者に（サポートされていない）カスタムデータソースをラップして、Proで使用できるようにする特殊なアドイン のパターンを提供します。詳細については、[ProConcepts Geodatabase](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase) と [ProGuide Plugin Datasource](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-Plugin-Datasources) を参照してください。

<!--The development of traditional add-ins are discussed in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) document, which introduces foundational concepts for new developers.-->
従来のアドインの開発については、新規開発者のための基礎的な概念が [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) のドキュメントで説明されています。

<!--Solution Configurations are discussed in detail in the [ProConcepts Configurations](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations) document, and provide:-->
ソリューション構成については、[ProConcepts Configurations](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Configurations) のドキュメントで詳しく説明されており、次が提供されています。

<!--* _Solution branding of the Pro UI_ – you can create a highly customized UI and start-up user experience for Pro, with a custom splash screen, start up page, application icon, and more

* _Conditional / role-based customization_ – allows you to build logic into the Pro start-up experience and tailor the Pro UI ribbon based on conditions, logins, etc.

* _Add-in capabilities_ – configurations provide the standard customization capabilities of add-ins

* _Control over add-ins_ – you can choose how and which add-ins are loaded in Pro-->
* _Solution branding of the Pro UI_ – カスタムのスプラッシュ画面、スタートアップページ、アプリケーション アイコンなどを使用して、高度にカスタマイズされたUI とPro のスタートアップ ユーザー エクスペリエンスを作成することができます。

* _Conditional / role-based customization_ – Pro の起動時のエクスペリエンスにロジックを組み込み、状態やログインなどに基づいて Pro UI リボンを合わせることができます。

* _Add-in capabilities_ – 構成は、アドインの標準的なカスタマイズ機能を提供します。

* _Control over add-ins_ – どのアドインをどのようにロードするかを選択することができます。

<!--The following screenshot shows an example of a solution configuration, with a streamlined UI and workflow. This is the [ConfigWithMap solution configuration community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap) which is one of many [Pro SDK community samples](https://github.com/esri/arcgis-pro-sdk-community-samples) which are available for developers to build from.-->
次のスクリーンショットは、合理化された UI とワークフローを持つ ソリューション構成 の例を示しています。これは、開発者がビルドして利用できる多くの [Pro SDK community samples](https://github.com/esri/arcgis-pro-sdk-community-samples) の中の 1 つである [ConfigWithMap solution configuration community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/ConfigWithMap) です。

![Pro Solution Configuration](https://Esri.github.io/arcgis-pro-sdk/images/ProConcepts-Migrating-to-ArcGIS-Pro/ArcGIS%20Pro%20SDK%20-%20Solution%20configuration.jpg)

### アドイン と 構成 の比較 <!--Add-ins and Configurations compared-->

<!--The following is a brief comparison of the capabilities of add-ins and configurations:-->
アドインや設定の機能を簡単に比較すると以下のようになります。

<!--* Similarities
  * Built from Pro SDK project templates
  * Allow for customization of the Pro UI
  * Compiled and deployed with the standard double-click installation

* Differences
  * Add-in:
    * Multiple add-ins allowed per Pro session

  * Configuration:
    * One configuration per Pro session
    * Custom start-up experience – splash screen and startup page, conditional start-up logic, e.g. user roles, etc.-->
* 共通点
  * Pro SDK プロジェクトテンプレートからビルド
  * Pro UI のカスタマイズを可能にする
  * 標準のダブルクリック インストールでコンパイルと配置

* 相違点
  * アドイン:
    * Pro のセッションごとに複数のアドインを許可

  * 構成:
    * Pro のセッションごとに1つの構成（設定）
    * カスタム起動のエクスペリエンス - スプラッシュ画面と起動ページ、条件付き起動ロジック（ユーザーロールなど）。

<!--Configurations are intended for developers looking to provide a complete "solution" experience (which may or may not support multiple user roles). It requires a much more extensive amount of customization effort than an add-in. Add-ins are intended for more focused functionality, such as a specific tool or set of tools, a custom UI, or a specific custom workflow.-->
構成は、完全な「ソリューション」エクスペリエンスを提供したい開発者のためのものです（複数のユーザーロールをサポートしているかどうかは別として）。アドインよりもはるかに広範囲のカスタマイズ作業が必要となります。アドインは、特定のツールやツール セット、カスタム UI、特定のカスタムワークフローなど、より焦点を絞った機能を提供することを目的としています。

<!--Although only one solution configuration can be used per Pro session, the same Pro session can include multiple add-ins.  This can provide more flexible extensibility options within your Pro sessions. Also, as a solution configuration can define the loading order of add-ins, this allows you another level of control over how those add-ins get used and displayed within the Pro UI.  -->
1つのPro セッションにつき 1つのソリューション構成 しか使用できませんが、同じPro セッションには複数のアドインを含めることができます。 これにより、Pro セッション内でより柔軟な拡張性のオプションを提供することができます。また、ソリューション構成 では、アドインの読み込み順序を定義できるため、Pro UI 内でアドインがどのように使用され、どのように表示されるかを制御することができます。  

<!--This brings up the topic of how to implement a solution with multiple add-ins, which you may want to do in order to enhance the capabilities of an existing add-in, or perhaps incrementally release functionality across a set of add-ins.  This is described in the [ProConcepts Advanced Topics](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics) document.-->
これは、既存のアドインの機能を強化するために、あるいはアドインのセットにまたがって機能を段階的にリリースするために、複数のアドインを使用してソリューションを実装する方法についての話題が出てきます。 これについては、[ProConcepts Advanced Topics](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Advanced-Topics) のドキュメントで説明されています。

### ライセンスの実装 <!--Implementing Licensing-->

<!--The two main approaches for implementing licensing on your add-ins and solution configurations include:-->
アドイン や ソリューション構成 にライセンスを実装するための主なアプローチとしては、以下の2つがあります。

<!--* Use the Pro SDK for enabling your add-in
* Leverage your existing ArcMap solution licensing process-->
* アドイン を有効にするためにPro SDK を使用します
* 既存の ArcMap ソリューションのライセンス プロセスを活用

<!--If you would like to create an add-in licensing procedure specifically for ArcGIS Pro, the following options are available:  -->
ArcGIS Pro 専用のアドイン ライセンス手順を作成する場合は、以下のオプションを使用できます。  

<!--* Add-in:  Use the [IExtensionConfig](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10297.html) interface
     * Resources:  [ProGuide: License Your Add-In](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-License-Your-Add-in), and the [Licensing Community Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/Licensing)
* Solution Configuration:  Use the [OnValidateLicense](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14872.html) method of the [ConfigurationManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10384.html) class-->
* アドイン:  [IExtensionConfig](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10297.html) インターフェイスを使用
     * リソース:  [ProGuide: License Your Add-In](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-License-Your-Add-in) と [Licensing Community Sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/Licensing)
* ソリューション構成:  [ConfigurationManager](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic10384.html) クラスの [OnValidateLicense](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic14872.html) メソッドを使用

<!--If you plan to package and deploy your ArcMap customization with your ArcGIS Pro add-in, and you have already developed a licensing approach for your ArcMap customization, it may be possible to incorporate and leverage this licensing approach for the enabling of your new Pro add-in.-->
ArcGIS Pro アドインを使用して ArcMap のカスタマイズをパッケージ化して展開する予定がある場合や、ArcMap のカスタマイズのためのライセンスアプローチを既に開発している場合、
新しいProアドインを有効にするために、このライセンスアプローチを取り入れて活用することができるかもしれません。


## プログラミング パターン <!--Programming Patterns-->

<!--This section will provide general information on some of the key programming patterns which developers use in writing Pro add-ins.-->
このセクションでは、開発者がPro アドインを書く際に使用する主要なプログラミング パターンについて一般的な情報を提供します。

### WPF と MVVM <!--WPF and MVVM-->

<!--The ArcGIS Pro SDK is built on Microsoft .NET.  Development is performed within the Microsoft Visual Studio Integrated Development Environment (IDE).  Within Visual Studio, developers create Desktop applications using [Windows Presentation Foundation (WPF)](https://www.visualstudio.com/vs/wpf/) which provides key capabilities for modern desktop application development.-->
ArcGIS Pro SDK は Microsoft .NET 上に構築されています。開発は、Microsoft Visual Studio 統合開発環境 (IDE) で行います。Visual Studio 内では、開発者は、最新のデスクトップ アプリケーション開発のための主要な機能を提供する [Windows Presentation Foundation (WPF)](https://www.visualstudio.com/vs/wpf/) を使用してデスクトップ アプリケーションを作成します。

<!--The Pro SDK takes advantage of WPF, as well as Model-View-ViewModel (MVVM). These patterns can be seen implemented within the Pro SDK documentation and samples.-->
Pro SDK は、MVVM (Model-View-ViewModel) と同様に WPF を活用しています。これらのパターンは、Pro SDK のドキュメントやサンプルで実装されているのを確認できます。

<!--MVVM is a popular design pattern for XAML-based development and separates the UI components of your add-in from the data and business logic components.  The Pro SDK uses MVVM to implement custom panes, dockpanes, dialogs, property sheets, and embedded controls. The ArcGIS Pro SDK item templates generate much of the required boiler plate code for the MVVM pattern.  A good introduction is provided in this [Microsoft document](https://msdn.microsoft.com/en-us/library/hh848246.aspx), which describes how MVVM makes applications easier to test, maintain, and improves code re-use opportunities.  There are other good sources of information on the MVVM pattern on the web, and the [ProConcept Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework) doc provides some important considerations for the SDK.-->
MVVMは、XAMLベースの開発でよく使われるデザインパターンで、アドインのUIコンポーネントをデータ および ビジネスロジック コンポーネントから分離します。Pro SDK では MVVM を使用して、カスタム ペイン、ドックペイン、ダイアログ、プロパティシート、および埋め込みコントロールを実装します。ArcGIS Pro SDK のアイテム テンプレートは、MVVM パターンに必要なボイラープレートコードの多くを生成します。この [Microsoft document](https://msdn.microsoft.com/en-us/library/hh848246.aspx) には、MVVM を使用することで、アプリケーションのテストやメンテナンスが容易になり、コードの再利用機会が向上することが説明されています。MVVM パターンに関する他の良い情報源はウェブ上にあり、[ProConcept Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework)のドキュメントは、SDK のための重要な考慮事項をいくつか提供しています。


### デスクトップ アプリケーション マークアップ言語, DAML <!--Desktop Application Markup Language, DAML-->

<!--Desktop Application Markup Language (DAML) is introduced and discussed in depth in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#introduction-to-daml-desktop-application-markup-language) document. DAML is defined in an add-in project's Config.daml file. It is used to declare the buttons, tools, menus, dockpanes, tabs, etc. that your add-in contains and will be used to customize the Pro UI.  Their implementation lives in separate "code-behind" files that are automatically added in to the project by the Pro SDK item templates.-->
デスクトップ アプリケーション マークアップ言語（DAML）については、[ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#introduction-to-daml-desktop-application-markup-language) のドキュメントで詳しく紹介されています。DAML はアドインプロジェクトの Config.daml ファイルで定義されます。これは、アドイン に含まれるボタン、ツール、メニュー、ドックペイン、タブなどを宣言するために使用され、Pro UI をカスタマイズするために使用されます。これらの実装は、Pro SDK アイテム テンプレートによってプロジェクトに自動的に追加される別個の「コードバインディング」ファイルにあります。

<!--With the Config.daml, you can also develop contextual behavior in the Pro UI using States and Conditions.  These are introduced in their own section in the [ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#declaring-state-and-condition) document, and there is a walk-through provided in the [ProGuide Code Your Own States and Conditions](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Code-Your-Own-States-and-Conditions).-->
Config.daml を使用すると、State と Conditions を使用して Pro UI のコンテキスト動作を開発することもできます。これらについては、[ProConcepts Framework](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#declaring-state-and-condition) のドキュメントで独自のセクションで紹介されており、[ProGuide Code Your Own States and Conditions](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Code-Your-Own-States-and-Conditions) でウォークスルーが提供されています。

### 非同期プログラミング <!--Asynchronous Programming-->

<!--One of the key features of the Pro SDK is asynchronous development.  This pattern is still new for many GIS developers.  It’s an important place to get started in learning the capabilities of Pro, and how you can keep the UI responsive, building a great user experience.-->
Pro SDK の主な機能の1つに非同期開発があります。 このパターンは、多くのGIS開発者にとってまだ新しいものです。 これは、Pro の機能を学ぶ上で、どのようにして応答性の高いUIを維持し、優れたユーザーエクスペリエンスを構築するかを学ぶ上で重要な箇所です。

<!--The best resource is the [Working with Multithreading in ArcGIS Pro](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#working-with-multithreading-in-arcgis-pro) section of the ProConcepts Framework document.  It is important to become familiar with using the [QueuedTask class](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#using-queuedtask). Most of your custom code will be executed using QueuedTask and will run in the background on Pro's Main CIM Thread (MCT), also called the background/worker thread. Functionality executed using QueuedTask is "queued" and executed _sequentially_ (but still in the background leaving the UI responsive). Whatever is being executed on the QueuedTask must complete before anything else on the QueuedTask can be executed. In other words, your functionality will execute asynchronously _but_ in a predictable, sequential, order which is crucial when coding multi-step workflows.-->
最良のリソースは、ProConcepts Framework ドキュメントの [Working with Multithreading in ArcGIS Pro](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#working-with-multithreading-in-arcgis-pro) のセクションです。[QueuedTask class](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#using-queuedtask) の使用に慣れておくことが重要です。
カスタム コードのほとんどは QueuedTask を使用して実行され、バックグラウンド / ワーカー スレッドとも呼ばれる Pro のメイン CIM スレッド (MCT) 上でバックグラウンドで実行されます。QueuedTask を使用して実行される機能は、「キューイング」され、_sequentially_ (ただし、バックグラウンドでは UI が応答性を維持したまま) で実行されます。QueuedTask上で実行されているものは何であれ、QueuedTask上の他の何かを実行する前に完了しなければなりません。言い換えれば、機能は非同期的に実行されますが、予測可能なシーケンシャルな順序で実行されます。


<!--Microsoft also has a number of resources including [this article](https://docs.microsoft.com/en-us/dotnet/csharp/async) on asynchronous programming. -->
Microsoftには、非同期プログラミングに関する [this article](https://docs.microsoft.com/en-us/dotnet/csharp/async) などのリソースがあります。 

### スタイル <!--Styling-->

<!--The Pro SDK provides a number of styles, brushes, and colors that you can use in your custom UIs. Use the ArcGIS Pro SDK styles on your WPF UI elements to the greatest extent possible to have your add-ins blend in with Pro.  Pro styles will automatically flip to the correct color scheme whenever the corresponding light or dark theme of Pro is changed. The resources listed below provide specifics to consider on styling the main WPF controls with Pro styles in a custom UI:-->
Pro SDK には、カスタム UI で使用できる多数のスタイル、ブラシ、およびカラーが用意されています。アドインが Pro に溶け込むように、可能な限り WPF UI 要素に ArcGIS Pro SDK のスタイルを使用してください。Pro の対応するライトまたはダークのテーマを変更すると、Pro スタイルは自動的に正しい配色に切り替わります。以下のリソースでは、カスタム UI でメインの WPF コントロールを Pro スタイルでスタイリングする際に考慮すべき詳細を説明しています。

<!--* [ProGuide Style Guide](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-style-guide) – This ProGuide provides styling considerations for each of the different WPF UI controls.

* [Esri Brushes](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html) – This page lists the Esri XAML brushes.

* [Esri Colors](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html) – This page lists the Esri XAML colors.

* [ProGuide – Applying Custom Styles](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-applying-custom-styles) – This ProGuide provides a walk-through of custom styling to support both light and dark themes.

* [Custom Styling community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CustomStyling) – This community sample provides a dockpane with a custom Pro user control which has been styled to support both light and dark themes.-->
* [ProGuide Style Guide](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-style-guide) – このProGuide では、異なるWPF UI コントロールのそれぞれのスタイリングに関する考慮事項を説明しています。

* [Esri Brushes](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html) – このページでは、Esri XAML ブラシの一覧を表示します。

* [Esri Colors](https://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html) – このページでは、 Esri XAML カラーの一覧を表示します。

* [ProGuide – Applying Custom Styles](https://github.com/esri/arcgis-pro-sdk/wiki/proguide-applying-custom-styles) – このProGuide では、ライトとダークの両方のテーマをサポートするカスタムスタイリングのウォークスルーを提供しています。

* [Custom Styling community sample](https://github.com/Esri/arcgis-pro-sdk-community-samples/tree/master/Framework/CustomStyling) – このコミュニティ サンプルでは、ライトとダークの両方のテーマをサポートするようにスタイリングされたカスタム Pro ユーザー コントロールを備えたドックペインを提供しています。

## ArcGIS Pro への移行 <!--Transitioning to ArcGIS Pro-->

<!--As you begin to plan your migration, you'll want to consider how you can take advantage of the capabilities in Pro that can enhance your existing solution (e.g., Tasks, 3D scenes).  You should also think about how you might address workflows with core, out-of-the-box functionality where needed.  For example, consider how your users will interact with Pro and how the contextual ribbon UI will change the way in which your UIs need to be implemented. Make sure you have a solid understanding of the Pro application before getting too far into the design of your add-in.-->
移行の計画を立てる際には、既存のソリューション（タスク、3Dシーンなど）を強化できるProの機能をどのように活用するかを検討する必要があります。また、必要に応じて、すぐに使えるコア機能を使ってワークフローにどのように対応するかを考える必要があります。例えば、ユーザーがPro とどのように対話的に操作するか、コンテキスト リボンUI によってUI の実装方法がどのように変わるかを検討します。アドインの設計に踏み込む前に、Pro アプリケーションをしっかりと理解しておきましょう。

<!--To help you get familiar with the new Pro UI elements and terminology, there is a comprehensive set of Pro training, documentation and quick start guide resources:-->
新しいPro UI 要素と用語に慣れるために、Pro のトレーニング、ドキュメント、クイックスタートガイドのリソースの包括的なセットがあります。

<!--* [**ArcGIS Pro Training Catalog**](https://www.esri.com/training/catalog/search/) – Choose from the many Pro training courses

* [**ArcGIS Pro Resources**](http://www.esri.com/en/arcgis/products/arcgis-pro/resources/arcgis-pro-resources) – Leverage quick-start tutorials and migration guides 

* [**Migrating to ArcGIS Pro**](https://www.esri.com/training/catalog/5c75849a80f09e4bb8561394/arcgis-pro-migration-guide/) – Find migration information and videos

* [**ArcGIS Pro Documentation**](https://pro.arcgis.com/en/pro-app/help/main/welcome-to-the-arcgis-pro-app-help.htm) – Get access to all the documentation

* [**ArcGIS Pro Terminology Guide**](https://www.esri.com/training/catalog/5949c0c3debdf6699b595553/arcgis-pro-terminology-guide/) – Learn Pro terminology

* [**Esri Press**](http://esripress.esri.com/display/index.cfm) – Find books on learning ArcGIS Pro-->
* [**ArcGIS Pro Training Catalog**](https://www.esri.com/training/catalog/search/) – Choose from the many Pro training courses

* [**ArcGIS Pro Resources**](http://www.esri.com/en/arcgis/products/arcgis-pro/resources/arcgis-pro-resources) – Leverage quick-start tutorials and migration guides 

* [**Migrating to ArcGIS Pro**](https://www.esri.com/training/catalog/5c75849a80f09e4bb8561394/arcgis-pro-migration-guide/) – Find migration information and videos

* [**ArcGIS Pro Documentation**](https://pro.arcgis.com/en/pro-app/help/main/welcome-to-the-arcgis-pro-app-help.htm) – Get access to all the documentation

* [**ArcGIS Pro Terminology Guide**](https://www.esri.com/training/catalog/5949c0c3debdf6699b595553/arcgis-pro-terminology-guide/) – Learn Pro terminology

* [**Esri Press**](http://esripress.esri.com/display/index.cfm) – Find books on learning ArcGIS Pro


### ArcGIS Pro SDKの習得 <!--Learning the ArcGIS Pro SDK-->

<!--When migrating customizations from ArcObjects, your ArcObjects code will need to be rewritten to use the Pro SDK. Here are some general tips for getting started in learning the Pro SDK and your first programming efforts:-->
ArcObjects からカスタマイズを移行する場合、ArcObjects コードは、Pro SDK を使用するために書き換える必要があります。ここでは、Pro SDK の学習を開始する際の一般的なヒントと、最初のプログラミング作業について説明します。

<!--> * The Pro SDK documentation, community samples and snippets are written in C#.

 * Your UIs will be written using WPF and XAML, not Windows Forms. The primary pattern to become familiar with is MVVM.

 * The Pro SDK is an asynchronous API. This will be new to many desktop developers. Consult the Microsoft [documentation on asynchronous programming](https://docs.microsoft.com/en-us/dotnet/csharp/async) and the Pro SDK documentation on the [use of QueuedTask](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#using-queuedtask).

 * Leverage the Pro SDK community samples for a view of best practices, and integrate the code as needed.

 * Leverage the Pro Concepts, Pro Guides, and Pro Snippets for step-by-step "how to's" as well as code snippets of many common tasks.  Tip: Start with the "Framework" topic found on the margin of the SDK wiki page and work your way through these ProConcepts documents first.
 
 * Use the [GeoNet ArcGIS Pro SDK Group](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk) for both questions on SDK functionality and best practices as well as requests for new feature functions. -->
 * Pro SDK のドキュメント、コミュニティサンプル、スニペットはC#で書かれています。

 * あなたのUI は、Windows Forms ではなく、WPF とXAML を使って書かれます。慣れるべき主要なパターンはMVVM です。

 * Pro SDKは非同期APIです。これは多くのデスクトップ開発者にとっては初めてのことでしょう。Microsoftの [documentation on asynchronous programming](https://docs.microsoft.com/en-us/dotnet/csharp/async) や Pro SDKの [use of QueuedTask](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework#using-queuedtask) を参照してください。

 * Pro SDK community samples を活用してベストプラクティスを確認し、必要に応じてコードを統合します。

 * Pro Concepts、Pro Guides、Pro Snippetsを活用して、ステップ バイ ステップの「ハウツー」や、多くの一般的なタスクのコードスニペットを作成できます。  
ヒント: SDK wiki ページの余白にある "Framework" トピックから始めて、最初にこれらの ProConcepts ドキュメントに沿って作業してください。
 
 *  SDK の機能やベスト プラクティスに関する質問や新機能の要望は、[GeoNet ArcGIS Pro SDK Group](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk) をご利用ください。

<!--The following is a list of the main Pro SDK learning resources:-->
主なPro SDK の学習リソースは以下の通りです。

<!--* [**Pro SDK Documentation**](https://github.com/esri/arcgis-pro-sdk/wiki) - This is the site you are currently on. Consult the Table of Contents, TOC, for many foundational ProConcept and ProGuide documents, code snippets, and resource links. 

* [**Pro SDK Tutorials**](https://developers.arcgis.com/labs/?product=Pro-SDK&topic=any) - The Pro SDK tutorials offer an easy, walk-through format for getting started building add-ins with code samples.

* [**Community Samples**](https://github.com/esri/arcgis-pro-sdk-community-samples) – Samples are categorized by Pro functional area – Framework, Content, Editing, Geodatabase, Map Exploration and so on. Also, download the [sample dataset](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases) for use with the samples. There is a helpful guide on how to begin to use the samples [here](https://github.com/Esri/arcgis-pro-sdk-community-samples/wiki/ProConcepts-ArcGIS-Pro-Add-in-Samples).

* [**Pro SDK Snippets**](https://github.com/esri/arcgis-pro-sdk/wiki/ProSnippets) – This is the full listing of code snippets (in this current github wiki) also by Pro functional area.

* [**FAQ**](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ) – Be sure to review the “Migration from 10x” section.

* [**GeoNet ArcGIS Pro SDK Group**](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk) – This is the Pro SDK developer community space on GeoNet.  Search for answers to your questions from earlier posts, and post your own questions here. 

* [**API Reference**](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic1.html) – The complete ArcGIS Pro API reference.

* [**Videos**](https://www.youtube.com/playlist?list=PLN5okgNxFYJoxDAoJCctC2QHZJlluUfQN) – The recordings of Pro SDK technical sessions at the Esri Developer Summit and User Conference are all available hosted on YouTube at the Esri Events channel.

* [**Formal Training**](https://www.esri.com/training/catalog/5875286780ac1ffc066b76e3/extending-arcgis-pro-with-add-ins/) – Instructor-led training is available in the 3-day Esri course "Extending ArcGIS Pro with Add-Ins".

* [**Blog posts**](https://www.esri.com/arcgis-blog/?s=#ArcGIS+Pro&products=arcgis-pro-net) – The ArcGIS Blog and GeoNet group above contain helpful updates and resource links.-->
* [**Pro SDK Documentation**](https://github.com/esri/arcgis-pro-sdk/wiki) - これは、あなたが現在ご覧になっているサイトです。目次(TOC)を参照して、多くの ProConcept および ProGuide の基礎となるドキュメント、コードスニペット、リソースリンクを参照してください

* [**Pro SDK Tutorials**](https://developers.arcgis.com/labs/?product=Pro-SDK&topic=any) - Pro SDK のチュートリアルでは、コードサンプルを使ってアドインの構築を始めるための簡単なウォークスルー形式を提供しています。

* [**Community Samples**](https://github.com/esri/arcgis-pro-sdk-community-samples) – サンプルは、フレームワーク、コンテンツ、編集、ジオデータベース、地図探索など、Pro の機能領域ごとに分類されています。また、サンプルで使用するための[sample dataset](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases) もダウンロードしてください。サンプルを使い始める際の参考になるガイドがあります [here](https://github.com/Esri/arcgis-pro-sdk-community-samples/wiki/ProConcepts-ArcGIS-Pro-Add-in-Samples)。

* [**Pro SDK Snippets**](https://github.com/esri/arcgis-pro-sdk/wiki/ProSnippets) – これはPro の機能領域でもあるコードスニペット（現在のgithub wikiでは）の完全なリストです。

* [**FAQ**](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ) – “Migration from 10x” を必ず確認してください。

* [**GeoNet ArcGIS Pro SDK Group**](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk) – ここは、GeoNet の Pro SDK 開発者コミュニティスペースです。 以前の投稿から質問に対する回答を検索したり、ご自身の質問をここに投稿したりすることができます。

* [**API Reference**](https://pro.arcgis.com/en/pro-app/latest/sdk/api-reference/#topic1.html) – 完全な ArcGIS Pro API リファレンス。

* [**Videos**](https://www.youtube.com/playlist?list=PLN5okgNxFYJoxDAoJCctC2QHZJlluUfQN) – Esri Developer Summit および User Conference で行われた Pro SDK のテクニカル セッションの録画はすべて、Esri Events チャンネルの YouTube で公開されています。

* [**Formal Training**](https://www.esri.com/training/catalog/5875286780ac1ffc066b76e3/extending-arcgis-pro-with-add-ins/) – インストラクターによるトレーニングは、3 日間の Esri コース「Extending ArcGIS Pro with Add-Ins」で受けることができます。

* [**Blog posts**](https://www.esri.com/arcgis-blog/?s=#ArcGIS+Pro&products=arcgis-pro-net) – 上記の ArcGIS ブログと GeoNet グループには、有用な更新情報とリソースリンクが含まれています。

<!--In general, spending some time getting familiar with each of the above sites can usually help you to find the specific information you need.-->
一般的には、上記の各サイトに詳しくなる時間を費やすことで、必要な具体的な情報を見つけることができるのに役立ちます。

<!--If you’re in need of an ArcGIS Pro trial to get started, you can register for a [free trial here](http://www.esri.com/en/arcgis/products/arcgis-pro/trial).-->
ArcGIS Pro のトライアルが必要な場合は、[free trial here](http://www.esri.com/en/arcgis/products/arcgis-pro/trial) で登録してから始めることができます。

### User Feedback

<!--An important opportunity for providing your feedback is after you have conducted a significant prototyping effort with the Pro SDK.  Like many of our SDKs, the ArcGIS Pro Team is growing the Pro SDK based upon your input on needs and requirements. Please send your feedback in a post via the [ArcGIS Pro SDK Group on GeoNet](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk).  You can also contact your Esri account manager to share your feedback.-->
フィードバックを提供する重要な機会は、Pro SDK で重要なプロトタイピングを実施した後です。 多くの SDK と同様に、ArcGIS Pro チームでは、ニーズや要件に関するお客様からのご意見に基づいて Pro SDK の開発を進めています。フィードバックは、[ArcGIS Pro SDK Group on GeoNet](https://community.esri.com/t5/arcgis-pro-sdk/ct-p/arcgis-pro-sdk) を介して投稿してください。 また、Esri のアカウント マネージャに連絡してフィードバックを共有することもできます。

### The ArcGIS Marketplace

<!--A final note on the [ArcGIS Marketplace](https://marketplace.arcgis.com/) where ArcGIS solutions can be found.  The site now provides listings of [ArcGIS Pro add-ins](https://www.esri.com/en-us/arcgis-marketplace/products?product=ArcGISProAddIn), and helpful information on [becoming a provider](http://doc.arcgis.com/en/marketplace/provider/become-a-provider.htm) and creating a listing.  If you are an Esri Partner and are interested in placing your Pro add-in on the ArcGIS Marketplace, contact your Esri partner manager for more information.-->
ArcGIS ソリューションを検索できる [ArcGIS Marketplace](https://marketplace.arcgis.com/) についての最後のメモ。 
このサイトでは、[ArcGIS Pro アドイン](https://www.esri.com/en-us/arcgis-marketplace/products?product=ArcGISProAddIn) のリスト、および [プロバイダになる](http://doc.arcgis.com/en/marketplace/provider/become-a-provider.htm) とリストの作成に関する役立つ情報が提供されるようになりました。Esri パートナーで、Pro アドインを ArcGIS Marketplace に掲載することに興味がある場合は、Esri パートナー マネージャに連絡して詳細を確認してください。









