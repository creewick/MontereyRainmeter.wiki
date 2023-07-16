## Introduction

uWidget is a continuation of the MontereyRainmeter project. It is a .NET application that will able the user to set widgets on their desktop.

This guide will provide all the information you need to contribute your custom widget to our application.

## Getting Started

1. Start by cloning the `2.0-net` branch of this repository
2. Create a new project using the `WPF User Control Library` template
3. Add `Shared` project as a dependency
4. Change the project's output path to `..\..\uWidgets\bin\Debug\Widgets\`

`YourProject.csproj`
```
    <PropertyGroup Condition=" '$(Configuration)' == 'Debug' ">
        <OutputPath>..\..\uWidgets\bin\Debug\Widgets\</OutputPath>
    </PropertyGroup>
```

## Solution Structure

`uWidget` solution contains of two main projects:
- `uWidget` project is a WPF application. Consider it as an entry point for the whole application.
- `Shared` project is a class library. It contains classes and interfaces that may be useful for building custom widgets.

### Settings

There are two .json files the project uses to store settings:
- `appSettings.json` contains application's settings. You can access it by using `IAppSettingsProvider`.
- `layout.json` contains an array, where each element represents widget's layout and settings. You can access your widget's settings by using `IWidgetSettingsProvider`.

## Widget Development

Here's an example of widget project's structure:
```
Clock/
  Views/
    AnalogClock.xaml
    AnalogClock.xaml.cs
    DigitalClock.xaml
    DigitalClock.xaml.cs
  Models/
    ClockViewModel.cs
    ClockSettings.cs
```

### Views

Your project can contain multiple view classes. Each of them must be inherited from the `UserControl` class.

Here's example of a view class:

`DigitalClock.xaml`
```
<UserControl ...>
    <!-- Your widget layout here -->
</UserControl>
```
`DigitalClock.xaml.cs`
```
public partial class DigitalClock : UserControl
{
    public DigitalClock()
    {
        InitializeComponent();
    }
}
```

### Settings

You project must contain exactly one Settings class, inherited from the `WidgetSettings` class.