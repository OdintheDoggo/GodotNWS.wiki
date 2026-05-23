# Classes

### ForecastPeriod

| Variable | Type |
| --- | --- |
| number | `int` |
| name | `String` |
| startTime | `String` |
| endTime | `String` |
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

### HourlyastPeriod

| Variable | Type |
| --- | --- |
| number | `int` |
| name | `String` |
| startTime | `String` |
| endTime | `String` |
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

### ObservationPacket

| Variable | Type |
| --- | --- |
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

### Alert

| Variable | Type |
| --- | --- |
| sent | `String` |
| effective | `String` |
| onset | `String` |
| expires | `String` |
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
