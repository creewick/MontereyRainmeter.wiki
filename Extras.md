Extra feature is just anything than a widget, ex. a skin that shows an animation every time you unlock your PC

## Files and Folders

Extra features are stored in a folder that matches their's name, inside `Monterey\Extras\` <br/>
That folder can contains any `.ini` files you need, but the main file (entry point) should have a name that matches folder's name, ex.:

```
Monterey\Extras\YourExtraFeature

- YourExtraFeature.ini
- SomeOther.ini
- AndAnother.ini
```

## Includes

### Use predefined modules

Just like for widget, you can include any predefined modules from `Monterey/@Resources/Scripts/Includes/` or create your own modules in that directory.

You'll find information about modules in the [Includes](https://github.com/creewick/MontereyRainmeter/wiki/Includes) section

### Store script file

Just like for widget, you can create an `.inc` file in this folder: `Monterey/@Resources/Scripts/Extras/` and store some code in it to avoid code repetition. <br/>
The file name should match your feature's name.

Then you can import this file to your `.ini`s. 

## Variables

### Use provided global variables

The list of all variables is located in [Variables](https://github.com/creewick/MontereyRainmeter/wiki/Variables) section

### Store variables file

If you need to store some variables for your feature, create an `.inc` file in this folder: `Monterey/@Resources/Variables/`. <br/>
The file name should match your feature's name.

If you created a variables file, remember to add it's path into `Monterey/Variables.txt` so these variables would save between suite's updates

## Media

If you need to store some images or sounds, put them into `/Monterey/@Resources/Images` or `/Monterey/@Resources/Sounds` respectfuly

## Localization

If you need to display some text on your widget, remember to use localization files. <br/>
Inside each folder in `Monterey/Languages/` search for `Extras/` subfolder and create an `.inc` file that matches your feature's name.<br/>
Put all your strings of text as variables with a key started with `t` prefix, ex. `tAppearence=Оформление`