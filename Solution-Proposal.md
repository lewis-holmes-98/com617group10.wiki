### Potential Weather APIs
*lat 45.484, lng 6.484 can be referenced as a location if necessary.*

* [AccuWeather](https://developer.accuweather.com/?gclid=Cj0KCQiAr5iQBhCsARIsAPcwROM3pVrP2gs8P4VhBI9xpTtYzMArJMxkJ3G0Nl2tMAB_3t7rEvJxRT0aAmn8EALw_wcB)
   * 50 API calls per day, with access the previous 24 hours of data. 
   * This does not meet the current requirements, so using this API will require sourcing the previous 3 years of <br> 
     data externally, and adding the daily weather to a database as soon as possible.
* [Aerisweather](https://www.aerisweather.com/develop/api/)
   * **Only free for a 30-day trial.**
   * Has [historical data](https://www.aerisweather.com/wizard/product/api/options?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJvcHRpb25zIjp7fSwiZW5kcG9pbnQiOiJjb25kaXRpb25zIiwiYWN0aW9uIjoiaWQiLCJpYXQiOjE2NDQ2MDUwOTJ9.47Kloe6wlaJQMwfF1W7vLLBpSHycruPtNr1_5eihY7E), but potentially not for the correct location. 
   * Has the correct weather data (temp, humidity, weather type).
   * Includes geospatial imagery.
TODO:
* [Ambee](https://www.getambee.com/)
* [OpenWeatherMap](https://openweathermap.org/api)
* Look into the APIs that other three valley apps use.