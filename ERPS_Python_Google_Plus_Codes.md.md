#### Google Plus Address Codes with Python
This example reads the FoodHistory dataset from the EColi project that is packaged with Epi Info 7. It uses that dataset's "Latitude" and "Longitude" variables to add a new variable, "gplus" to the FoodHistory dataset.<br><br>
Paste the code into Classic Analysis. Edit the READ statement to point to your Epi Info data source. Edit the PYTHONPATH value to point to your local installation of Python. Edit the names of the latitude and longitude variables if necessary. The openlocationcode package must be installed.<br><br>
```
READ {config:EColi.prj}:FoodHistory 
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="fh"
>>> from openlocationcode import openlocationcode as olc
>>> for fhrow in fh:
>>>     if fhrow['Latitude'] != None:
>>>         fhrow['gplus'] = olc.encode(float(fhrow['Latitude']), float(fhrow['Longitude']))
>>>     else:
>>>         fhrow['gplus'] = None
END-PYTHON REPLACEDATA=YES
