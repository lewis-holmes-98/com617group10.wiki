## Aspects of the solution proposal
### PWA?

---

### Other Technology?

---

### Accessing Weather data
We require two forms of data to meet the project requirements: <br>
*  Current data with high resolution, and historical data at lower resolution.

We will retrieve current data using an available Weather API<br>
and explore further options when considering historical data.

#### Evaluating Popular Weather APIs
* [AccuWeather](https://developer.accuweather.com/?gclid=Cj0KCQiAr5iQBhCsARIsAPcwROM3pVrP2gs8P4VhBI9xpTtYzMArJMxkJ3G0Nl2tMAB_3t7rEvJxRT0aAmn8EALw_wcB)
   * 50 API calls per day, with access the previous 24 hours of data. 
   * This does not meet the current requirements, so using this API will require sourcing the previous 3 years of <br> 
     data externally, and adding the daily weather to a database as soon as possible.
* [Aerisweather](https://www.aerisweather.com/develop/api/)
   * **Only free for a 30-day trial.**
   * Has [historical data](https://www.aerisweather.com/wizard/product/api/options?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJvcHRpb25zIjp7fSwiZW5kcG9pbnQiOiJjb25kaXRpb25zIiwiYWN0aW9uIjoiaWQiLCJpYXQiOjE2NDQ2MDUwOTJ9.47Kloe6wlaJQMwfF1W7vLLBpSHycruPtNr1_5eihY7E), but potentially not for the correct location. 
   * Has the correct weather data (temp, humidity, weather type).
   * Includes geospatial imagery.
* [OpenWeatherMap](https://openweathermap.org/api)
   * 60 calls/minute free.
   * Current weather (10 minute intervals).
   * Forecast data available.
   * historical data available.
   * **FREE** Developer plan for current weather data and Medium Plan for Historical data [for students.](https://openweathermap.org/price#history)
      * This only provides us with 1 year of historical data.
      * 40 year historical data for per location is £7.
* [Ambee](https://www.getambee.com/)
   * Free plan only available for 15 days, so unsuitable for this university project.

[World Weather Data](https://www.worldweatheronline.com/developer/signup.aspx) may work as a 1-time use solution for the bulk download of historical data. <br>
[Ekapope Viriyakovithya](https://towardsdatascience.com/obtain-historical-weather-forecast-data-in-csv-format-using-python-5a6c090fc828) Used this API to access 5 years of historical data in 2019.

### API solution proposal
Data requirements can be partitioned as such:
1. Historical data for annual ideal condition predictions;
1. Current/Recent weather data for customer use.

OpenWeatherMap allows us to meet requirement 2, providing us with an API<br>
from which we can access current weather data, up to 1 year of historical data,<br>
and future forecast data at a rate which will meet our need. To meet requirement 1<br>
we need over 3 years of historical weather data (from 01/03/2019).<br>
This data does can be downloaded from a suitable location as a bulk dataset,<br>
and hosted elsewhere such as MongoDB Atlas. This historical data<br>
can then be supplemented using API data daily.

Weather data may be queried by using either location names or lat/longs.<br>
The following table contains lat/longs which approximate the resort locations.

Name | Latitude | Longitude
---|---|---
Val Thorens | 6.580011 | 45.298721
Courchevel | 6.620386 | 45.430893
Orelle | 6.545390 | 45.207662
Meribel | 6.565651 | 45.398883
Les Menuires | 6.537450 | 45.324114
Brides-les-Bains| 6.566388 | 45.452280 
Saint-Martin-de-Belleville | 6.50551 | 45.379172


---

## WireFrames

### Interactive Map
![Map](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/Map.PNG?raw=true)
### Generic Resort Page
![Resort ](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/Resort%20Page.PNG?raw=true)
### Toolbar/Navigation Pane
![Toolbar](https://github.com/lewis-holmes-98/com617group10/blob/dev/documentation/images/Toolbar.PNG?raw=true)
