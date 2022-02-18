## Current Data

**TBC**

Current data will be accessed via the [OpenWeatherMap](https://openweathermap.org/api) API and stored for a detailed 2-week historical data view.

## Historical data
3 Year of historical weather data for the 7 towns in the three valleys were accessed from [World Weather Online](https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx). <br>
This data for each location comes in 12 hour intervals (local time), from _16/02/2019_ to _15/02/2022_. <br>
The API returns data in JSON format, included at the bottom of this page. Each JSON is less than 60kb.<br>
We will perform data processing to extract relevant details **TO BE DETERMINED** and then added to a MongoDB cluster,<br> 
which will allow us to predict the best 6 week window as instructed in the brief.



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
    },{
    "time":"1200",
    "tempC":"8",
    "tempF":"46",
    "windspeedMiles":"2",
    "windspeedKmph":"3",
    "winddirDegree":"247",
    "winddir16Point":"WSW",
    "weatherCode":"113",
    "weatherIconUrl":[{"value":"http://cdn.worldweatheronline.com/images/wsymbols01_png_64/wsymbol_0001_sunny.png"}],
    "weatherDesc":[{"value":"Sunny"}],
    "precipMM":"0.0",
    "precipInches":"0.0",
    "humidity":"79",
    "visibility":"10",
    "visibilityMiles":"6",
    "pressure":"1029",
    "pressureInches":"30",
    "cloudcover":"0",
    "HeatIndexC":"8",
    "HeatIndexF":"46",
    "DewPointC":"4",
    "DewPointF":"40",
    "WindChillC":"8",
    "WindChillF":"46",
    "WindGustMiles":"3",
    "WindGustKmph":"5",
    "FeelsLikeC":"8",
    "FeelsLikeF":"46",
    "uvIndex":"3"
    }
]}
```