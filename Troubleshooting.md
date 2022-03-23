> ### If your problem is not described on this page, you can:
> - [Open an Issue](https://github.com/creewick/MontereyRainmeter/issues/new/choose)
> - [Post on our Rainmeter forum page](https://forum.rainmeter.net/viewtopic.php?t=40206)
> - [Post on our DeviantArt page](https://www.deviantart.com/creewick/art/Monterey-Rainmeter-0-5-910165038)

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

## Error 429

This error significates that API key you're using is out of it's daily limit.

Monterey Rainmeter uses OpenWeatherApp that has a limit for its API keys as 1000 requests per day <br/>

By default, all Monterey Rainmeter users share the same API key <br/>
The key's limit is not enough for handling requests from all users, <br/>
so after the limit is exceeded, they'll see this error

Here's what you can do:

- Wait until tomorrow when widget will start working again
- [Create a personal API key](https://github.com/creewick/MontereyRainmeter/wiki/Get-weather-API-key)

## Error: No Internet connection

This error may rarely occur due to the [WebParser process being hung](https://forum.rainmeter.net/viewtopic.php?f=5&t=26117&p=136507&p136507#p136507).
You can try to:

- Restart Rainmeter (Ctrl-click any widget, select Rainmeter, select Quit)
- Check your firewall and antivirus options