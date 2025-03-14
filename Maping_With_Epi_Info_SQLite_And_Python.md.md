# Mapping With Epi Info, SQLite, and Python
While Epi Info 7 alone provides mapping, the ERPS toolset offers additional mapping for those knowledgeable of Epi Info, SQLite, and Python.<br><br>
For the Sample database distributed with Epi Info 7, the SQLite version has the 2 Soho cholera tables:
```
sqlite> .schema SohoDead
CREATE TABLE SohoDead(ADDRESS, X_COORD, Y_COORD);
sqlite> .schema SohoPump
CREATE TABLE SohoPump(PUMP_ID, NAME, X_COORD, Y_COORD);
```
These can be used as data layers in Epi Info Maps to <a href="Maps_With_Epi_Info_7.md">produce a map</a> similar to this:<br><br>
![Soho Cholera Data](https://github.com/zfj4/Epi-Info-iOS/blob/master/soho_dead_and_pumps.png)<br><br>
See <a href="Rapid_Map_Enhancement_With_SQLite.md">here</a> for a tutorial on using SQLite and Epi Info Maps to highlight a single pump if the specific pump is known.<br><br>
But with Epi Info, SQLite, and Python, you can produce an interactive map that provides details about each pump and person on the map. Begin by using a SQLite tool to combine the two tables, adding a column to indicate whether a row is a Person's location or a Pump's location:
```
sqlite> CREATE TABLE SohoDeadAndPumps(PersonOrPump TEXT, AddressOrName TEXT, LATITUDE REAL, LONGITUDE REAL);
sqlite> insert into SohoDeadAndPumps select 'Person', ADDRESS, Y_COORD, X_COORD from SohoDead;
sqlite> insert into SohoDeadAndPumps select 'Pump', NAME, Y_COORD, X_COORD from SohoPump;
```
This produces a single table:
```
sqlite> select * from SohoDeadAndPumps;
...
Person|112 Marshall St|51.51442|-0.13715
Person|108 Marshall St|51.51423|-0.13705
Person|106 Marshall St|51.51413|-0.137
Person|275 Carnaby St|51.51365|-0.13755
Person|271 Carnaby St|51.51379|-0.13766
Pump|Great Marlborough Street Pump|51.51682|-0.13915
Pump|Oxford Street Pump #1|51.51837|-0.1354
Pump|Oxford Street Pump #2|51.51853|-0.13411
Pump|Warwick Street Pump|51.51237|-0.13779
Pump|Bridle Lane Pump|51.51273|-0.13576
...
```
Then in Classic, you can use the <a href="https://python-visualization.github.io/folium/latest/index.html">folium</a> Python package:
```
READ {Provider=Epi.Data.SQLite.1.0.0.0;Data Source="C:\Path\To\Projects\Sample\SampleDB.db"}:SohoDeadAndPumps 
PYTHON PYTHONPATH="C:\Path\To\Python\Python312\python" DATASET="soho"
>>> import os
>>> import pandas as pd
>>> import folium
>>> from folium.plugins import MarkerCluster
>>> df = pd.DataFrame(soho)
>>> map_output_dir = 'C:\\Temp\\maps'
>>> map_center = [51.5151, -0.13629] 
>>> map_zoom = 17  # Adjust the zoom level as needed
>>> m = folium.Map(location=map_center, zoom_start=map_zoom)
>>> person_cluster = MarkerCluster().add_to(m)
>>> pump_cluster = MarkerCluster().add_to(m)
>>> for _, row in df.iterrows():
>>>     lat = row["LATITUDE"]
>>>     lon = row["LONGITUDE"]
>>>     Name = row["AddressOrName"]
>>>     MarkerType = row["PersonOrPump"]
>>>     if pd.isna(lat) or pd.isna(lon):
>>>         continue
>>>     color = "darkblue"
>>>     opacity = 0.6
>>>     radius = 8
>>>     tooltip_text = f"{MarkerType}<br>Address: {Name}<br>Latitude: {lat}<br>Longitude: {lon}"
>>>     if MarkerType == "Pump":
>>>         color = "red"
>>>         opacity = 0.9
>>>         tooltip_text = f"{MarkerType}<br>Name: {Name}<br>Latitude: {lat}<br>Longitude: {lon}"
>>>         folium.CircleMarker(
>>>             location = [lat, lon],
>>>             radius = radius,
>>>             color = color,
>>>             stroke = False,
>>>             fill = True,
>>>             fill_opacity = opacity,
>>>             opacity = 1,
>>>             tooltip = tooltip_text
>>>         ).add_to(pump_cluster)
>>>         continue
>>>     folium.CircleMarker(
>>>         location = [lat, lon],
>>>         radius = radius,
>>>         color = color,
>>>         stroke = False,
>>>         fill = True,
>>>         fill_opacity = opacity,
>>>         opacity = 1,
>>>         tooltip = tooltip_text
>>>     ).add_to(person_cluster)
>>> m.save(map_output_dir + '\\soho_cholera_map.html')
END-PYTHON
```
That produces this map:<br><br>
 ![Soho Cholera Data](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_8.png)<br>
 Persons are blue; Pumps are red. Hovering the mouse over the pump that is surrounded by cholera deaths shows information about that pump:<br><br>
 ![Soho Cholera Data](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_9.png)
