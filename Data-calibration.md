# Data calibration

One of the main ideas of the Rain Station was to predict if it was going to rain. So I need something to calibrate against. The following link has a scrapper for us weather data from [www.wunderground.com](www.wunderground.com)

[h[https://github.com/rhiever/Data-Analysis-and-Machine-Learning-Projects/tree/master/us-weather-history](https://github.com/rhiever/Data-Analysis-and-Machine-Learning-Projects/tree/master/us-weather-history)

Basically it uses [https://www.wunderground.com/history/airport/EGFF/2015/12/23/DailyHistory.html?format=1](https://www.wunderground.com/history/airport/EGFF/2015/12/23/DailyHistory.html?format=1) link downloads as CSV file. Airport EGFF is my local at Cardiff. All you need to change is your local airport code and date in format YYYY/MM/DD

There is one problem with this is that the data is in random units?


TemperatureF or TemperatureC?

## Other data source
[http://www.metoffice.gov.uk/public/weather/climate-historic/#?tab=climateHistoric](http://www.metoffice.gov.uk/public/weather/climate-historic/#?tab=climateHistoric)

for Cardiff from 1977 to present by month anything better needs an API-KEY.
[http://www.metoffice.gov.uk/pub/data/weather/uk/climate/stationdata/cardiffdata.txt](http://www.metoffice.gov.uk/pub/data/weather/uk/climate/stationdata/cardiffdata.txt)
