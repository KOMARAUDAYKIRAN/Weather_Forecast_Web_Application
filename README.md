# Weather forecast

[Search for a city](https://komaraudaykiran.github.io/Weather_Forecast_Web_Application/) · [View the app](index.html)

The public site uses Open-Meteo for city lookup, current conditions and a five-day forecast. Choose a matching city when multiple places share its name. An internet connection is required. No API key is needed.

## Run locally

Serve this directory with `python -m http.server 8000` and open [localhost](http://localhost:8000/). The HTML includes the styling and JavaScript. The original OpenWeatherMap implementation is available in [the previous revision](https://github.com/KOMARAUDAYKIRAN/Weather_Forecast_Web_Application/tree/070b7d1582a74719402feb92943083fe9e0d325c). Keep private keys out of public files.

Weather data by [Open-Meteo](https://open-meteo.com/). Location data by [GeoNames](https://www.geonames.org/).
