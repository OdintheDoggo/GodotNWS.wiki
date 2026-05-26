# Setup
Before anything, be sure to enable the Godot NWS plugin in the project settings.

To initialize the plugin, run `Nws.setup(lat: float, lon: float)` to use a specific location or `Nws.setup_ip()` to grab the location of the device using its IP address. Wait for the `location_setup_complete` signal and continue from there. Example:

```gdscript
func _ready() -> void:
	Nws.setup_ip()
	Nws.location_setup_complete.connect(func():
		pass # Fetch things here!
	)
```

# Fetching forecasts and observations
Once the plugin is initialized, you can begin fetching things like forecasts and alerts. To fetch forecasts, use `Nws.fetch_forecast(fetch_images: bool)` for the daily forecast and `Nws.fetch_hourly_forecast(fetch_images: bool)` for the hourly forecast. Wait for the respective `forecast_fetched()` or `hourly_forecast_fetched()` signals to continue. These two signals will provide an array of [`ForecastPeriod`](https://github.com/OdintheDoggo/GodotNWS/wiki/List-of-Classes,-Signals-and-Methods#forecastperiod) or [`HourlyForecastPeriod`](https://github.com/OdintheDoggo/GodotNWS/wiki/List-of-Classes,-Signals-and-Methods#hourlyforecastperiod) objects that contain information about the periods. If `fetch_images` is true, `ImageTextures` are included within these objects. Forecast fetching example:
```gdscript
func FetchForecast():
	Nws.fetch_forecast(false)
	Nws.forecast_fetched.connect(func(periods: Array[ForecastPeriod]):
		print(periods[0].windSpeed)
		)

```

To fetch the current observations, call `Nws.fetch_current_observations(fetch_icon: bool)`. Wait for `Nws.observations_fetched()` to aquire an [`ObservationPacket`](https://github.com/OdintheDoggo/GodotNWS/wiki/List-of-Classes,-Signals-and-Methods#observationpacket) object that includes the current information and an `ImageTexture` of the icon if `fetch_icon` is true. Example:
```gdscript
func FetchObservations():
	Nws.fetch_current_observations(true)
	Nws.observations_fetched.connect(func(observations: ObservationPacket):
		$Sprite2D.texture = observations.icon
		)
```

# Fetching Alerts
To fetch the currently active alerts for the location, use `Nws.fetch_alerts()` and wait for `Nws.alerts_fetched()` for a returned array of [`Alert`](https://github.com/OdintheDoggo/GodotNWS/wiki/List-of-Classes,-Signals-and-Methods#alert) objects containing information about the active alerts. Example:
```gdscript
func FetchAlerts():
	Nws.fetch_alerts()
	Nws.alerts_fetched.connect(func(alerts: Array[Alert]):
		print(alerts[0].instruction)
		)
```


# Fetching images and GIFs

It is recommended to use a GIF rendering plugin with this one because some of the following functions return GIFs.
* To fetch a graphicast, use `Nws.fetch_graphicast(index: int)` where `index` is the specific graphicast number. Wait for `Nws.graphicast_fetched()` for a returned `ImageTexture`.
* To fetch a list of weather stories, use `Nws.fetch_weather_stories()` and wait for `weather_stories_fetched(stories: Array[WeatherStory])` for an array of [`WeatherStory`](https://github.com/OdintheDoggo/GodotNWS/wiki/List-of-Classes,-Signals-and-Methods#weatherstory) objects.
* To fetch the current drought monitor, use `Nws.fetch_drought_monitor()` and wait for `Nws.drought_fetched` for the returned `ImageTexture`.
* To fetch the current radar GIF, use `Nws.fetch_radar_gif(velocity: bool)` where `velocity` is whether to grab the velocity or reflectivity radar image. Wait for `Nws.radar_fetched()` for a returned PackedByteArray that can be parsed into a GIF by another plugin.
* To fetch a forecast chart, use `Nws.fetch_forecast_chart(index: int)` where `index` is the specific index number of the forecast chart. Wait for `Nws.chart_fetched()` for a returned PackedByteArray that can be parsed into a GIF by another plugin.
* To fetch the current U.S. warning map, use `Nws.fetch_us_warning_map()` and wait for `Nws.us_map_fetched()` for the returned `ImageTexture`. 
* To fetch the latest radio broadcast script for the area, use `Nws.fetch_radio_broadcast()` and wait for `radio_broadcast_fetched(Paragraphs: Array[String])` for an array of paragraph strings.