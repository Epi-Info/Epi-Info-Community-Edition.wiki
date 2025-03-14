## Examples of Running Python and R in Classic Analysis
#### Using Python to add Google Plus Codes to a dataset
"<a href='https://maps.google.com/pluscodes/'>Plus Codes</a> are like street addresses for people or places that don’t have one. Instead of addresses with street names and numbers, Plus Codes are based on latitude and longitude, and displayed as numbers and letters. With a Plus Code, people can receive deliveries, access emergency and social services, or just help other people find them."<br><br>
Google's <a href="https://github.com/google/open-location-code">Open Location Code</a> Python package contains methods to map latitude and longitude coordinates to and from Google Plus Codes.<br><br>
The following example shows how to read a dataset containing latitude and longitude variables from an Epi Info 7 project, use Python and the openlocationcode package to compute a Google Plus Code for each observation with nonmissing coordinate data, and return the resulting dataset to the Classic Analysis environment for further analysis with Classic Analysis tools such as LIST.<br><br>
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
LIST Latitude Longitude gplus
```
The READ statement loads the FoodHistory form data from the EColi project, which is one of several example projects packaged with Epi Info 7 for Windows. The PYTHON and END-PYTHON statements together tell Classic Analysis that all statements in between (which must begin with ">>> ") are to be executed using locally-installed Python. The FoodHistory dataset that was loaded by the READ statement is passed to the Python instance as a Python list of Python dict objects whose name, fh in this example, was determined with the DATASET="fh" option.<br><br>
The Python statements use the encode method in the openlocationcode class of Google's openlocationcode package (which has been installed with pip) to get Google Plus Code values for each non-null pair of Latitude and Longitude values in the dataset. It adds each Google Plus value to a new key/value pair, whose key is 'gplus', in each dict in the "fh" list of dict objects.<br><br>
Finally, after execution of this PYTHON/END-PYTHON block and because of the REPLACEDATA=YES option, the variable "gplus" and its values are in the Classic Analysis dataset and availible to Classic Analysis routines such as the LIST command in the example:<br><br>
![Code and output in Classic Analysis](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Plus_Codes_Classic_Analysis_No_Pandas_2.jpg)<br><br>
#### Using Python if-elif-else to add a variable to a dataset
Epi Info 7 analysis tools do not support ELSE-IF logic. The following example shows how to use Python's if-elif-else logic to add a variable to a dataset using more-than-binary conditions. It also demonstrates mimizing the number of Python statements in the Classic Analysis editor by calling a method from a .PY file.<br><br>
In the first screenshot below, of Classic Analysis:<br>
* sys.path.append points to the location of the .PY file.
* Age_Sex_Cat is the name of the .PY file in that folder and its contents are shown in the second and third screenshots below.
* Age_Sex_Cat.py defines a method, addCat, in a class, AgeSexCat.
* The statements in Classic Analysis import and instantiate the class and execute the method, with the required parameters.
* The required parameters are described in the method definition and displayed in the second screenshot.

This defines a new variable called AgeSex which is then availible in FREQ and other Classic Analysis routines.<br><br>
![Code and output in Classic Analysis](https://github.com/zfj4/Epi-Info-iOS/blob/master/Age_Sex_Cat_Classic_Image.jpg)<br><br>
![Python Class and Method Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/Age_Sex_Cat_PY_Image_0.jpg)<br>
![Python Class and Method Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/Age_Sex_Cat_PY_Image_1.jpg)<br><br>
