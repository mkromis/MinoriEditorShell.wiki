## What does it do

Sets up the initial objects to make using multiple editors/documents easier to use.

![Screenshot - Ribbon Demo](https://raw.github.com/TorisanKitsune/MinoriEditorShell/master/Images/BueDemoApp.png)

## Supported Platforms
* WPF (Framework)

## Services Provided
* [MesWindow](MesWindow) -- Main window interface. Sets up themes etc...
* [IMesManager](IMesManager) - Main service class for interacting with the dockable window.
* [IMesStatusBar](IMesStatusBar) - Main status bar interface.
* [IThemeManager](IThemeManager) - Theme Management

## Modules Used

* [MinoriEditorShell](http://nuget.org/packages/MinoriEditorShell/)

## Main Services Provided

* MesWindow - Main window for ribbon, use in place of MvxWindow for main window.
