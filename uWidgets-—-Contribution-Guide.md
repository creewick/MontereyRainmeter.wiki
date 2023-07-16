## Set up a project

1. Clone this repo
2. Switch to branch `2.0-net`
3. Create a `WPF User Control Library` project
4. Add `Shared` project as a dependency 
5. Modify your `.csproj` file to build into `uWidgets` folder:

```
    <PropertyGroup Condition=" '$(Configuration)' == 'Debug' ">
        <OutputPath>..\..\uWidgets\bin\Debug\Widgets\</OutputPath>
    </PropertyGroup>
```

## Understanding the solution

### Structure

The `uWidgets` solution contains two main projects: `uWidgets` and `Shared`.

- `uWidgets` project is a WPF application. Consider it as an entry point for the application.
- `Shared` project is a class library. It contains classes and interfaces that might be useful for building widgets.

### Settings

Application settings are stored in `uWidgets/appSettings.json`. You can get access to these settings from `IAppSettingsProvider` in your widget.

Information about currently opened widgets is stored in `uWidgets/layout.json`. You can get access to this information from `ILayoutProvider`. It is represented as an array of `WidgetSettings`. Each instance `WidgetSettings` represents a single widget. However, you should not use `ILayoutProvider` in your widget. See `IWidgetSettingsProvider`.

You can get access to information about current widget from `IWidgetSettingsProvider`. It also reads `uWidgets/layout.json` file, but provides only a single instance of `WidgetSettings`, that represents current widget.

### Widgets

Widget is a WPF Window, that shows information on screen. Widget instances are constructed using info from `uWidgets/layout.json`. 

Reflection is used while constructing widgets, so there's some limitations:
- Dll assembly must exist in `<BuildDir>/Widgets/<WidgetSettings.Type>.dll`
- Class that inherits `UserControl` and named `<WidgetSettings.Subtype>` must exist in that assembly
- Class that implements `INotifyPropertyChanged` must exist in that assembly

`Widget` is a base class that wraps UserControls from the Dll assembly, showing its content.
`Widget` is responsible for all interactions, ex. context menu, resizing, moving.

## Understanding the widget structure

Each widget is a `WPF User Control Library` project with a special structure.

For example, that is the structure of a Clock widget:

```
Clock/
  Views/
    AnalogClock.xaml
    AnalogClock.xaml.cs
    DigitalClock.xaml
    DigitalClock.xaml.cs
    ...
  Models/
    CalendarSettings.cs
    CalendarViewModel.cs
```

### Views

Each widget can have multiple views. For example, Clock widget can be analog or digital.

Each view is represented as a separate class with a `.xaml` layout.

Application will store the class name of the active view in `layout.json`.

Each view class must inherit `UserControl` class. Create your widget's layout in `.xaml` inside `<UserControl>`

`AnalogClock.xaml`
```
<UserControl ...>
    <!-- Your widget view layout here -->
</UserControl>
```
`AnalogClock.xaml.cs`
```
public partial class AnalogClock : UserControl
{
    public AnalogClock()
    {
        InitializeComponent();
    }
}
```

### Settings

Each widget has its own set of settings. For example, Clock can show or hide seconds, show or hide AM/PM.

You can describe these settings as properties in a class, like this:

`ClockSettings.cs`
```
public class ClockSettings : WidgetSettings
{
    public bool ShowSeconds { get; set; }
    public bool ShowAmPm { get; set; }
}
```

That class must inherit `WidgetSettings` class. There must be only one Settings class in your project.
  

### ViewModel

ViewModel class is a part of MVVM pattern. It describes the current state of the widget and is used for Data Binding.

That class must implement `INotifyPropertyChanged` interface. There must be only one ViewModel in your project.

#### Data Binding

This is an example of Clock's state:

`ClockViewModel.cs`
```
public class ClockViewModel
{
    public DateTime Time { get; set; }
    public string TimeString => Time.ToString("hh:mm:ss");
}
```

Now you can use these properties in your layout, like this:

`DigitalClock.xaml`
```
<UserControl d:DataContext="{d:DesignInstance Type=models:ClockViewModel}" ...>
    <TextBlock Text="{Binding TimeString}" />
</UserControl>
```

#### Updating the state

ViewModel is also responsible for updating its state. For example, we can start a Timer, that would change displayed time each second.

`ClockViewModel.cs`
```
public class ClockViewModel
{
    public DateTime Time { get; set; }
    public string TimeString => Time.ToString("hh:mm:ss");

    public ClockViewModel() {
        timer = new DispatcherTimer { Interval = TimeSpan.FromSeconds(1) };
        timer.Tick += (_, _) => 
        { 
            Time = DateTime.Now; 
            Update();
        };
        timer.Start();
    }

    protected virtual void Update()
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(string.Empty));
    }
}
```

Every time you change a property's value, you need to raise `INotifyPropertyChanged.PropertyChanged` event with a name of your property.

In the example above, I showed a simpler way to do it — you can pass `string.Empty` to notify that all your properties have been changed.