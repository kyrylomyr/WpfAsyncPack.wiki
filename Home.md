# WPF Async Pack
**_The updating of the current documentation to version 1.4.0 is in progress._**

An asynchronous implementations of delegate command and other base common classes for WPF.

Its not a framework for creating asynchronous applications. This library was created to be small, without any dependencies, and provide only essentials features for quick development of asynchronous UI in WPF.

***

Th package is available through the NuGet by running the command

```
PM> Install-Package WpfAsyncPack
```

***

The following classes are available:

1. ```AsyncCommand``` - asynchronous delegate command with convenient bindable properties.
1. ```ProgressiveAsyncCommand``` - an extended version of ```AsyncCommand``` that provides a possibility to report progress.
1. ```AsyncBindableBase``` - a base class that provides everything usually needed in objects that are bound to the UI.
1. ```BoolToVisibilityConverter``` - a flexible converter from ```bool``` to ```Visibility``` that is needed to bind commands.

***

A quick demo what is possible to do:
