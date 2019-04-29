1. We save weather data in the form of temp in, temp out, humidity in, humidity out, pressure, rain, dewpoint, UV, solar radiation, wind speed, and wind direction. For example, 

       2019-04-29T12:16:04,44.1,55.6,90,45,28.689,41.3133263637,5,31,156,893,0.0

   The outside metrics are pulled from the NOAA short (10 foot tall) weather tower just to the NW of the MLSO building. The weather tower consists of a commercial Davis Weather station. The short tower isn't well situated to measure winds coming from the SE; since that puts this short tower in the wind shadow of the MLSO building. Data from the tower is read out via a radio connection to the MLSO Davis Vantage Pro2 base station which sits in the main dome on top of KCor Nema box. Inside temp and humidity are measured within this base station. The Vantage Pro2 location can see direct sunlight during parts of the year so it may give abnormally high inside temps w.r.t to areas of the dome floor that are in shadow.

2.  The Davis Vantage Pro2 is read out via a USB connection to `Hale`.  A cronjob on `hale` owned by `mlso` is triggered every 2 minutes to run `hale:/home/mlso/scripts/weatherLogger.py`.  This script reads out the current values on the Davis Vantage Pro2 and writes them to a file on `kodiak` via an NFS mount as user `mlso` to `kodiak:/data/weather/YYYYMMDD.weather.log` where each run of `weatherlogger.py` adds a new line to the `weather.log` file. The last reading of the weather station is saved in `kodiak:/data/weather/current.log`

3. The weather data is not archived in Boulder, but the dashboard (running as `mgalloy` on `pike`) does copy `kodiak:/data/weather/current.log` to `/hao/acos/thesuntoday/webcam` via the cronjob task:

       */15 * * * * /home/mgalloy/bin/check_weather.sh
