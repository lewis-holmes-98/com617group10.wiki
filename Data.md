## Current Data

**TBC**

Current data will be accessed via the [OpenWeatherMap](https://openweathermap.org/api) API and stored for a detailed 2-week historical data view.

## Current weather data
1- year historical weather data can be accessed from openweathermap using an [api call](https://openweathermap.org/history) formatted as below:
"http://history.openweathermap.org/data/2.5/history/city?lat={lat}&lon={lon}&type=hour&start={start}&end={end}&appid={API key}"


## Historical data
3 Year of historical weather data for the 7 towns in the three valleys were accessed from [World Weather Online](https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx). <br>
This data for each location comes in 12 hour intervals (local time), from _16/02/2019_ to _15/02/2022_. <br>
The API returns data in JSON format, included at the bottom of this page. Each JSON is less than 60kb.<br>
We will perform data processing to extract relevant details **TO BE DETERMINED** and then added to a MongoDB cluster,<br> 
which will allow us to predict the best 6 week window as instructed in the brief.

#### TODO: discuss WorldWeatherOnline conditions of data usage.

```js
{
{
"date":"2019-02-16",
"astronomy":[{
    "sunrise":"07:35 AM",
    "sunset":"06:02 PM",
    }],
"maxtempC":"8",
"mintempC":"-3",
"avgtempC":"3",
"totalSnow_cm":"0.0",
"sunHour":"10.7",
"uvIndex":"2",
"hourly":[{
    "windspeedMiles":"6",
    "winddirDegree":"128",
    "winddir16Point":"SE",
    "weatherDesc":[{"value":"Clear"}],
    "precipMM":"0.0",
    "humidity":"49",
    "visibility":"10",
    "visibilityMiles":"6",
    "cloudcover":"0",
    "WindChillC":"-6",
    "FeelsLikeC":"-6",
    "uvIndex":"1"
    },...
]}
```


---
### Example JSON entry
```js
{
"date":"2019-02-16",
"astronomy":[{
    "sunrise":"07:35 AM",
    "sunset":"06:02 PM",
    "moonrise":"02:15 PM",
    "moonset":"05:00 AM",
    "moon_phase":"Waxing Gibbous",
    "moon_illumination":"78"
    }],
"maxtempC":"8",
"maxtempF":"46",
"mintempC":"-3",
"mintempF":"27",
"avgtempC":"3",
"avgtempF":"37",
"totalSnow_cm":"0.0",
"sunHour":"10.7",
"uvIndex":"2",
"hourly":[{
    "time":"0",
    "tempC":"-2",
    "tempF":"28",
    "windspeedMiles":"6",
    "windspeedKmph":"10",
    "winddirDegree":"128",
    "winddir16Point":"SE",
    "weatherCode":"113",
    "weatherIconUrl":[{"value":"http://cdn.worldweatheronline.com/images/wsymbols01_png_64/wsymbol_0008_clear_sky_night.png"}],
    "weatherDesc":[{"value":"Clear"}],
    "precipMM":"0.0",
    "precipInches":"0.0",
    "humidity":"49",
    "visibility":"10",
    "visibilityMiles":"6",
    "pressure":"1032",
    "pressureInches":"30",
    "cloudcover":"0",
    "HeatIndexC":"-2",
    "HeatIndexF":"28",
    "DewPointC":"-12",
    "DewPointF":"11",
    "WindChillC":"-6",
    "WindChillF":"22",
    "WindGustMiles":"13",
    "WindGustKmph":"21",
    "FeelsLikeC":"-6",
    "FeelsLikeF":"22",
    "uvIndex":"1"
    },...
]}
```