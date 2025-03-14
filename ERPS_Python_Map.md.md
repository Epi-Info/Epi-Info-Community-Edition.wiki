#### Place Epi Info data observations on a map with Python
This example reads the FoodHistory dataset from the EColi project that is packaged with Epi Info 7. It uses that dataset's "Latitude" and "Longitude" and other variables to show locations of records on a US map.<br><br>
This example follows the recommended practice of writing a Python function to perform one or more data tasks and storing that function along with any necessary package imports in a .PY file. The function is then executed from Classic Analysis using a small number of Python commands that may be saved in a .PGM7 file.<br><br>
Paste this .PGM7 code into Classic Analysis. The PGM7 may be modified for any dataset containing a Latitude and a Longitude variable.<br><br>
The map produced by this code is opened in the default web browser in the final line.<br><br>
<b>The .PGM7</b><br>
* Edit the READ statement to point to your data source.
* Edit the PYTHONPATH value to point to your local installation of Python.
* Edit the value of output_path for the location and name of the HTML file that will display the map.
* The value for map_center is appropriate for the EColi FoodHistory dataset and will likely need to be changed for other data.
* The value of map_zoom is appropriate for the geographic area of EColi FoodHistory and can be changed as needed for other data.
* The list plot_vars is values that will be displayed on map points in addition to the main variable. The value of plot_vars may be an empty list [].
* The main variable in this example is "ILL".
* The 1 after "ILL" is the value of ILL for which map points will be red. Other map points will be blue.
* The value in sys.path.append is a full path to a folder.
   * In this example, that folder contains the sub-folder EI_python_maps.
   * The EI_python_maps folder contains the file EI_python_maps.py.
   * (These are the period.separated values in the final import statement.)
   * EI_python_maps.py codes the function streetMapWithPoints, which is imported.
* The final two lines of this .PGM7 import and execute that function.<br>
```
READ {config:EColi.prj}:FoodHistory 
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="ecolifh"
>>> import os
>>> import sys
>>> output_path = "C:\\Temp\\maps\\temp_map.html"
>>> sys.path.append("C:\\Path\\Python")
>>> map_center = [33.7490, -84.3880] 
>>> map_zoom = 6
>>> plot_vars = ["CaseID", "Age", "Sex"]
>>> from EI_python_maps.EI_python_maps import streetMapWithPoints
>>> streetMapWithPoints(ecolifh, "Latitude", "Longitude", map_center, map_zoom, "ILL", 1, plot_vars, output_path)
END-PYTHON
```
<b>EI_python_maps.PY</b><br>
This is the function that is executed with the above PGM7 code. Save this code in a .PY file and edit the PGM7 to import the streetMapWithPoints function from the file's location. This function uses the <a href="https://python-visualization.github.io/folium/latest/index.html">folium</a> Python package to produce the map.
```
import os
import pandas as pd
import folium
from folium.plugins import MarkerCluster
import webbrowser

def streetMapWithPoints(lod, latvar, lonvar, map_center, map_zoom, eventvar, eventvalue, plot_vars, output_path):
    df = pd.DataFrame(lod)
    m = folium.Map(location=map_center, zoom_start=map_zoom)
    marker_cluster = MarkerCluster().add_to(m)
    legend_html = f"""
        <div style="position: fixed; 
                    bottom: 50px; right: 50px; width: 120px; height: 90px; 
                    border:2px solid grey; z-index:9999; font-size:14px;
                    ">&nbsp; {eventvar} <br>
            &nbsp; <i class="fa fa-map-marker fa-lg" style="color:red"></i>&nbsp; {eventvalue} <br>
            &nbsp; <i class="fa fa-map-marker fa-lg" style="color:deepskyblue"></i>&nbsp; Not {eventvalue}
        </div>
    """
    m.get_root().html.add_child(folium.Element(legend_html))
    for _, row in df.iterrows():
        lat = row[latvar]
        lon = row[lonvar]
        eventhappened = row[eventvar]
        if pd.isna(lat) or pd.isna(lon):
            continue
        if eventhappened == eventvalue:
            color = "red"
        else:
            color = "blue"
        tooltip_text = f"{eventvar}: {eventhappened}"
        for addvar in plot_vars:
            tooltip_text += f"<br>{addvar}: {row[addvar]}"
        folium.Marker(
            location=[lat, lon], icon=folium.Icon(color=color), tooltip=tooltip_text
        ).add_to(marker_cluster)
    m.save(output_path)
    webbrowser.open('file://' + os.path.realpath(output_path))
```
