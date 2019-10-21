## What does it do

Assists in using the ribbon framework and setting appropriate theme support.

![Screenshot - Ribbon Demo](https://raw.github.com/TorisanKitsune/MinoriEditorShell/master/Images/Ribbon-Demo.png)

## Supported Platforms
* WPF (Framework)

## Modules Used

* [MinoriEditorShell.Ribbon](http://nuget.org/packages/MinoriEditorShell.Ribbon/)

## Main Services Provided

* MesRibbonWindow - Main window for ribbon, use in place of MesWindow/MvxWindow for main window.

## Main Usage

Use this for the main window in the root of the project.
This will tie into the appropriate themes and setup main window.

```xaml
<mes:MesRibbonWindow
    ....
    x:Class="...MainWindow"
    xmlns:mes="clr-namespace:MinoriEditorShell.Ribbon.Platforms.Wpf.Views;assembly=MinoriEditorShell.Ribbon"
    ....>
    <Grid>
        
    </Grid>
</mes:MesRibbonWindow>
```

## Acknowledgements

* [Fluent.Ribbon](https://github.com/fluentribbon/Fluent.Ribbon) for haveing a great ribbon setup. 
* [Documentation](https://fluentribbon.github.io/) for ribbon.