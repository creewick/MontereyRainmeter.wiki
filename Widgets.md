If you have already created some skins with Rainmeter, creating a widget for Monterey Rainmeter would be easy.

Follow this guide to contribute your widgets to our collection.

## Step 1. Prerequisites

We work with GitHub and accept Pull Requests from contributors. 

[**Fork**](https://github.com/creewick/MontereyRainmeter/fork) this repository and clone it to your PC. 
It would be easier to debug, if you clone it into your `/Skins` directory

## Step 2. Prepare a widget directory

Create a directory for your widget: `/Monterey/Widgets/[your_widget_name]` 

Then create `.ini` files in that directory, representing each state of your widget: `Small.ini`, `Medium.ini`, `Wide.ini`, `Large.ini`, `Settings.ini`

## Step 3. Include modules

Widgets have a modular structure. You can import predefined modules from `#@#/Scripts/Includes/` or create your own modules in that directory.

For a basic widget you'll need to import `Widget.inc`. This import also requires you to fill `WidgetName` and `WidgetSize` variables

```
[Variables]
WidgetName=[your_widget_name]
WidgetSize=[Small|Medium|Wide|Large]
@Include=#@#Scripts\Includes\Widget.inc
```

## Step 4. Use included variables

At this point you'll already have a background meter, filled with a theme color.

`Widget.inc` also provides you a lot of variables you can use, such as `WidgetWidth`, `WidgetHeight`, `PaddingSize`, `BackgroundColor`, `ForegroundColor`

## Step 5. Add your meters and measures

Work with modules and variables to create your own widget.

## Step 6. Add variables file

If you need to save your widget settings or variables, you can create a variable file: `#@#/Variables/[your_widget_name].inc` and import it in your `.ini`

## Step 7. Add script file

If your widget states shares a common logic, you can move it into `#@#/Scripts/Widgets/[your_widget_name].inc` and import it in your `.ini`

## Step 8. Create a Pull Request

When you're done, send us a pull request so we can review your work and merge it into the project.