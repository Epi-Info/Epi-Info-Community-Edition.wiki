# Epi Info, R, Python, SQLite
<b>ERPS: A Tool Set for Epidemiology</b><br>
### Purpose and Audience
This is an overview of the interoperability between Epi Info products and other data tools.<br><br>
The intended audience of this overview is intermediate and advanced users of Epi Info 7 who are experienced with Epi Info Form Designer, Epi Info Enter, Epi Info Classic Analysis, and R, Python, or SQLite.<br>
### Background
* Epi Info, R, Python, and SQLite are free of charge tools.
* Epi Info provides fast and easy design of surveys and forms for data entry and storage.
* Epi Info includes statistical analyses that epidemiologists frequently use.
* R and Python have analysis and data management capabilities beyond those of Epi Info.
* For analysts familiar with SQL, SQLite as a project's data repository may prove more versitile than MS Access as a repository.
* The Epi Info iOS app, new functionality in Classic Analysis, and the addition of SQLite as an Epi Info 7 data repository, provide interoperability between Epi Info and these other tools.

<b>Epi Info, R, Python, and SQLite offer a powerful free-of-charge tool set for end-to-end epidemiological research.</b>

### Epi Info Form Designer and SQLite as a Data Repository
In addition to Microsoft Access (MDB) and Microsoft SQL Server, which have long been the two data repositories available for Epi Info projects, SQLite is now available as a repository. The SQLite repository functions similarly to the Access repository, with the same data, metadata, and codes tables and structure. Choosing this repository results in a local .db file containing the database. Epi Info data entry, analysis, and transport tools interact with this database the same as with a Microsoft Access repository, and the user may also interact with this database with SQLite, Python, R, or other tools that connect with SQLite databases.<br><br>
See <a href="SQLite_as_Repository.md">here</a> for examples of making and using Epi Info projects with SQLite repositories.<br><br>
See <a href="Rapid_Map_Enhancement_With_SQLite.md">here</a> for an example of using SQLite to improve data presentation.
### Epi Info iOS App and Python
* Epi Info mobile apps export datasets as CSV or sync (encrypted XML) files, with sync's being the recommended method for transferring datasets from Epi Info mobile apps to Epi Info 7 for Windows.
* The <a href="https://github.com/Epi-Info/Epi-Info-Python-Package">Epi Info Python Package</a> (epiinfo) has methods to import CSV and sync files.
* Sync encryption uses keys and a password.
* For sync files to be imported by Epi Info 7 for Windows, mobile apps use a single set of encryption/decryption keys.
* For sync files to be imported by the Epi Info Python Package, the <a href="https://github.com/Epi-Info/Epi-Info-iOS">Epi Info iOS app</a> uses keys that are sync-file-specific and shareable.

So a researcher may collect data using the Epi Info iOS app, export the resulting dataset to a CSV file or to a sync file, and use methods in the Epi Info Python package to import the dataset into a Python list of dict objects. See tutorials <a href="https://github.com/Epi-Info/Epi-Info-Python-Package/wiki/Mobile-Sync-Files">here</a> and <a href="https://github.com/Epi-Info/Epi-Info-Python-Package?tab=readme-ov-file#importdata">here</a> for details.
### Epi Info Classic Analysis, Python, R, SQLite
* Epi Info Classic Analysis executes Python or R statements.
* It uses local installs of Python and R.
* R and Python can edit data read by Classic Analysis and make the changes available to Classic Analysis.
* Classic Analysis displays the results of Python and R methods and functions in the output pane.
* This adds data management and analysis opportunities to Classic Analysis

<b>PYTHON END-PYTHON Statements in Classic Analysis</b><br>
```
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="name"
>>> python statement
>>> python statement
>>> ...
END-PYTHON <REPLACEDATA=NO|YES>
```
* Python statements are executed between PYTHON and END-PYTHON statements.
* Lines of Python begin with “>>> “ so that the tokenizer can distinguish them from other tokens.
* PYTHONPATH is the path to the local Python installation.
* DATASET=“name” names a Python data object.
   * A list of dict objects
   * Built from the dataset read into Classic Analysis with the READ statement
* REPLACEDATA=NO|YES instructs whether to replace the Classic Analysis dataset with the results of Python statements (default is NO).
* The requirement to begin statements with “>>> “ quickly becomes tedious.
   * With long programs.
   * With much indentation.
* A solution is to store longer tasks as methods in files and call those from Classic Analysis.
* C:\Path\to\PY\Folder\File_With_Long_Class_Method.py defines doLongMethod() in LongMethodClass:

```
>>> import sys
>>> sys.path.append('C:\\Path\\to\\PY\\Folder')
>>> from File_With_Long_Class_Method import LongMethodClass
>>> longMethodObject = LongMethodClass()
>>> resultofmethod = longMethodObject.doLongMethod()
```
See <a href="ERPS_Examples.md">here</a> for examples of using Python to add a variable to a Classic Analysis dataset.<br><br>
See <a href="ERPS_Classic_Analysis_Sample_Python.md">here</a> for copyable examples of using Python to expand what can be done with Classic Analysis.<br><br>
<b>R END-R Statement in Classic Analysis</b><br>
```
R RPATH="C:\Path\to\Rscript\exe\Rscript" DATAFRAME="name"
>>> R statement
>>> R statement
>>> ...
END-R <REPLACEDATA=NO>
```
* R statements are executed between R and END-R statements.
* Lines of R must also begin with “>>> “.
* RPATH is the path to the local Rscript installation.
* DATAFRAME=“name” names an R dataframe built from the dataset read into Classic Analysis with the READ statement.
* REPLACEDATA=YES is not currently an option in the END-R statement.
* Store longer R programs in .R files and run them with the source(‘path/file.R’) function:
```
>>> source("C:\\Path\\to\\R\\File\\RFile.R")
>>> htmlTable(resultsFromRFile)
```
<b>Epi Info, Python, and SQLite</b><br>
* The epiinfo Python package has a <a href="https://github.com/Epi-Info/Epi-Info-Python-Package?tab=readme-ov-file#makesqlite">method</a> that uses metadata from Classic Analysis to make an SQLite table from a list of dict objects.
* sqldatatypes is a dict created by Classic Analysis when the PYTHON statement is executed.
* SQLite is consumable by many data tools.
```
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="dataobject"
>>> from epiinfo.MakeSQLite import *
>>> makesql = MakeSQLite()
>>> res = makesql.makeTable('C:\\Path\\to\\SQLite\\Database\\File\\sql1.db’, dataobject, 'sqltable', sqldatatypes)
END-PYTHON REPLACEDATA=NO
```
* The first argument to the makeTable function is the path and file name for the SQLite database to which to write or replace the table.<br>
* dataobject is the Python list of dictionaries to be written to SQLite.<br>
* 'sqltable' is the name of the destination SQLite table.<br>
* sqldatatypes is a dict of column names and SQLite data types to be used in creating the SQLite table. This dict, by this name, is automatically created by the Epi Info Classic Analysis PYTHON statement.

### Summary
* The Epi Info suite of products provides many tools for epidemiology research.
* Easy form design, data entry, and data storage are strengths of Epi Info relative to other tools.
* Interoperability of Epi Info products with SQLite, Python, and R add data management and analysis functionality to Epi Info.
* Writing datasets to SQLite via an epiinfo Python method adds to dataset portability.
* Altogether this makes a thorough set of technology tools for end-to-end epidemiological research.
