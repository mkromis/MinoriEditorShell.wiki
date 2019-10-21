## What does it do

Initializes theme and manages values for them.

![Screenshot - Ribbon Demo](https://raw.github.com/TorisanKitsune/MinoriEditorShell/master/Images/BueDemoApp.png)

## Supported Platforms
* WPF (Framework)

## Modules Used

* [MinoriEditorShell](http://nuget.org/packages/MinoriEditorShell/)

## Associated services

* ITheme

## Main Usage

This sets the blue theme by default, or user saved one thru settings.
The ITheme also has the ability once gotten from IMesThemeManager.Themes 
to add your resource dictionaries to the theme before applying. This can be done in
the setup class.

When calling this from the MainViewModel, resolve IMesThemeManager to interface with UI.
This can be done via direct resolve or constructor injection. 

```csharp
var manager = Mvx.IoCProvider.Resolve<IMesThemeManager>();
```

See MinoriDemo.RibbonWpf for an example.