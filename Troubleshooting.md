> ### If your problem is not described on this page, you can:
> - [Open an Issue](https://github.com/creewick/MontereyRainmeter/issues/new/choose)
> - [Post on our Rainmeter forum page](https://forum.rainmeter.net/viewtopic.php?t=40206)
> - [Post on DeviantArt page](https://www.deviantart.com/creewick/art/Monterey-Rainmeter-0-5-910165038)

# ☀️ Weather widget

## Error 401

This error significates that you have problems with your API key. There's why it happens:

- Your API key is not activated yet. Within the next couple of hours, it will be activated and ready to use.

- You are using wrong API key. Check it in the widget settings

## Error 404

This error significates that you have problems with location you've selected. There's what you can do:

- Check your location in widget settings

- Manually enter location's Latitude and Longitude by following this instruction:
  - Visit [LatLong.net](https://www.latlong.net/)
  - Enter your location name, click **Find**
  - Copy your location's Latitude and Longitude values from the site
  - Open `Rainmeter\Skins\Monterey\@Resources\Variables\Weather.inc` with any text editor
  - Paste your values after `Latitude=` and `Longitude=` respectively, then **Save**

### Error 429

This error significates that API key you're using is out of it's daily limit

- Wait until tommorow when widget will start to work
