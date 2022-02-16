## Aspects of the solution proposal
### PWA?
### Other Technology?

### Accessing Weather data
We require two forms of data to meet the project requirements: <br>
*  Current data with high resolution, and historical data at lower resolution.

We will retrieve current data using an available Weather API, and explore further options when considering historical data.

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


### Summary
OpenWeatherMap is the best API choice regarding current weather data, but does not satisfy our requirements<br> for historical data. For this reason further investigation is required to identify a suitable data source.

[World Weather Data](https://www.worldweatheronline.com/developer/signup.aspx) may work as a 1-time use solution for the bulk download of historical data. <br>
[Ekapope Viriyakovithya](https://towardsdatascience.com/obtain-historical-weather-forecast-data-in-csv-format-using-python-5a6c090fc828) Used this API to access 5 years of historical data in 2019.


---



