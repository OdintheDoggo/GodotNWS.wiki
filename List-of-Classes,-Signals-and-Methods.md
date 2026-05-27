# Methods
| Method | Description | Accompanying Signal |
| --- | --- | --- |
| `setup_ip()` | Initializes the plugin by using the user's IP to get their coordinates | `location_setup_complete()` |
| `setup(latitude: float, longitude: float)` | Manually initializes the plugin with the specific latitude and longitude. | `location_setup_complete()` |
| `fetch_alerts()` | Fetches active alerts for the area. | `alerts_fetched(alerts: Array[Alert])` |
| `fetch_current_observations(fetch_icon: bool)` | Fetches current observations for the area. Fetches icon if `fetch_icon` is true. | `observations_fetched(observations: ObservationPacket)` |
| `fetch_drought_monitor()` | Fetches the drought monitor image. | `drought_fetched(image: ImageTexture))` |
| `fetch_us_warning_map()` | Fetches the [weather.gov](weather.gov) front page U.S. warning map image. | `us_map_fetched(image: ImageTexture)` |
| `fetch_forecast(fetch_images: bool)` | Fetches the daily forecast. Additionally fetches images if `fetch_images` is true. | `forecast_fetched(periods: Array[ForecastPeriod])` |
| `fetch_forecast_chart(index: int)` | Fetches the forecast chart image of a specific index. | `chart_fetched(image_buffer: PackedByteArray)` |
| `fetch_graphicast(index: int)` (**Depricated. Use `fetch_weather_stories` instead in the future.**) | Fetches the graphicast image of a specific index. | `graphicast_fetched(image: ImageTexture, index: int, last_modified: String)` |
| `fetch_weather_stories()` | Fetches active weather stories (the same as graphicasts, but this function takes longer to parse) | `weather_stories_fetched(stories: Array[WeatherStory])` |
| `fetch_hourly_forecast(fetch_images: bool)` | Fetches the hourly forecast. Includes images if `fetch_images` is true. | `hourly_forecast_fetched(periods: Array[HourlyForecastPeriod])` |
| `fetch_radar_gif(velocity: bool)` | Fetches the area's radar gif. Returns base velocity radar if `velocity` is true, and returns the reflectivity radar GIF otherwise. | `radar_fetched(image_buffer: PackedByteArray)` |
| `fetch_radio_broadcast()` | Fetches the radio broadcast script for the area. | `radio_broadcast_fetched(Paragraphs: Array[String])` |

# Signals

| Signal | Description |
| --- | --- |
| `location_setup_complete()` | Emitted when the setup of location is complete. |
| `graphicast_fetched(image: ImageTexture, index: int, last_modified: String)` | Emitted when a graphicast is finished fetching and returns the graphicast image along with its index and when it was last modified. |
| `weather_stories_fetched(stories: Array[WeatherStory])` | Emitted when all weather stories have been fetched. Returns an array of `WeatherStory` objects. |
| `forecast_fetched(periods: Array[ForecastPeriod])` | Emitted when the forecast is finished fetching. Returns an array of `ForecastPeriod` objects. |
| `hourly_forecast_fetched(periods: Array[HourlyForecastPeriod])` | Emitted when the hourly forecast is finished fetching. Returns an array of `HourlyForecastPeriod` objects. |
| `observations_fetched(observations: ObservationPacket)` | Emitted when the observations are finished fetching. Returns an `ObservationPacket` object. |
| `alerts_fetched(alerts: Array[Alert])` | Emitted when alerts are finished fetching. Returns and array of `Alert` objects. |
| `radar_fetched(image_buffer: PackedByteArray)` | Emitted when the radar GIF is finished fetching. Returns a `PackedByteArray` that can be parsed later. |
| `chart_fetched(image_buffer: PackedByteArray)` | Emitted when the forecast chart is finished fetching. Returns a `PackedByteArray` that can be parsed later. |
| `drought_fetched(image: ImageTexture)` | Emitted when the drought monitor image is fetched. |
| `us_map_fetched(image: ImageTexture)` | Emitted when the warning map image is fetched. |
| `radio_broadcast_fetched(Paragraphs: Array[String])` | Emitted when the radio broadcast script is fetched. Returns an array of paragraphs. |
# Classes

### ObservationPacket

| Variable | Type |
| --- | --- |
| raw | `Dictionary` |
| station | `String` |
| timestamp | `String` |
| rawMessage | `String` |
| textDescription | `String` |
| icon | `ImageTexture` |
| iconUrl | `String` |
| presentWeather | `String` |
| temperature | `float` |
| dewpoint | `float` |
| windDirection | `float` |
| windSpeed | `float` |
| windGust | `float` |
| barometricPressure | `float` |
| seaLevelPressure | `float` |
| visibility | `float` |
| maxTempLast24 | `float` |
| minTempLast24 | `float` |
| precipitationLastHour | `float` |
| precipitationLast3Hours | `float` |
| precipitationLast6Hours | `float` |
| relativeHumidity | `float` |
| windChill | `float` |
| heatIndex | `float` |
| cloudLayers | `String` |
| baseCloudHeight | `float` |

### ForecastPeriod

| Variable | Type |
| --- | --- |
| raw | `Dictionary` |
| number | `int` |
| name | `String` |
| startTime | `Dictionary` |
| endTime | `Dictionary` |
| isDay | `bool` |
| temperature | `float` |
| temperatureUnit | `String` |
| precipitationChance | `float` |
| windSpeed | `float` |
| windDirection | `float` |
| icon | `ImageTexture` |
| iconUrl | `String` |
| shortForecast | `String` |
| detailedForecast | `String` |

### HourlyForecastPeriod

| Variable | Type |
| --- | --- |
| raw | `Dictionary` |
| number | `int` |
| name | `String` |
| startTime | `Dictionary` |
| endTime | `Dictionary` |
| isDay | `bool` |
| temperature | `float` |
| temperatureUnit | `String` |
| precipitationChance | `float` |
| dewpoint | `float` |
| relativeHumidity | `float` |
| windSpeed | `float` |
| windDirection | `float` |
| icon | `ImageTexture` |
| iconUrl | `String` |
| shortForecast | `String` |
| detailedForecast | `String` |

### WeatherStory

| Variable | Type |
| --- | --- |
| startTime | `Dictionary` |
| endtTime | `Dictionary` |
| updateTime | `Dictionary` |
| title | `String` |
| description | `String` |
| altText | `String` |
| priority | `bool` |
| order | `int` |
| downloadUrl | `String` |
| image | `ImageTexture` |

### Alert

| Variable | Type |
| --- | --- |
| raw | `Dictionary` |
| sent | `Dictionary` |
| effective | `Dictionary` |
| onset | `Dictionary` |
| expires | `Dictionary` |
| ends | `String` |
| status | `String` |
| messageType | `String` |
| category | `String` |
| severity | `String` |
| certainty | `String` |
| urgency | `String` |
| event | `String` |
| sender | `String` |
| senderName | `String` |
| headline | `String` |
| description | `String` |
| instruction | `String` |
| response | `String` |
| capitalHeadline | `String` |
| id | `String` |
| references | `Dictionary` |
| replacedBy | `String` |
| replacedAt | `Dictionary` |