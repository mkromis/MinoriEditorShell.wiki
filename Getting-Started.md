# Getting started

If you are creating a new WPF application, follow these steps:

* Create a core project [MvvmCross TipCalc.Core](https://www.mvvmcross.com/documentation/tutorials/tipcalc/the-core-project)
* Create a wpf project [MvvmCross TipCalc.WPF](https://www.mvvmcross.com/documentation/tutorials/tipcalc/a-wpf-ui-project)

* For the wpf project add the [MinoriShell](http://nuget.org/packages/MinoriShell/) nuget package.
* Update the setup type in App.xmal.cs to use MisWpfSetup.
    * *Note: Some Objects are prefixed with Mes (Minori Editor Shell)*
* Most of the library is setup in the MvvmCross style for various platforms. For wpf items they are in Platforms\Wpf\Views etc.

```csharp
 protected override void RegisterSetup() => this.RegisterSetupType<MesWpfSetup<Core.App>>();
```

* Create a MainView object that inherits from MvxWpfView. See SimpleDemo from source for an example.

By far the easiest way to get started with MinoriEditorShell is to use the various NuGet packages.
First, install the base MinoriEditorShell package:

Then add any other modules you are interested in (note that some modules have dependencies
on other modules, but this is taken care of by the NuGet package dependency system):

* [MinoriEditorShell](http://nuget.org/packages/MinoriEditorShell/)
* [MinoriEditorShell.Ribbon](http://nuget.org/packages/MinoriEditorShell.Ribbon/)
* [MinoriEditorShell.VirtualCanvas](http://nuget.org/packages/MinoriEditorShell.VirtualCanvas/)


### Documents

Documents are (usually) displayed in the main area in the middle of the window. To create a new document
type, simply inherit from the `MesDocument` class:

```csharp
public class SceneViewModel : MesDocument
{
	public override string DisplayName => "3D Scene";

	private Vector3 _position;
	public Vector3 Position
	{
            get => _position;
            set => SetProperty(ref _position, value)
	}
}
```

To open a document, navigate to it MvvmCross style. The is dependent that the ```MesSetup``` class is initialized.

```csharp
NavigationService.Navigate<[IMesDocument/IMesTool]>();
```

