# Using SQLite as a Project Repository
SQLite is available as a project data repository in the current version of Epi Info 7 for Windows, with the same structure and functionality as MS Access (.mdb).<br><br>
Use this guide to get started using SQLite databases as Epi Info data repositories.<br><br>
<b>Make a project (.prj) from an existing SQLite (.db) repository</b><br>
An SQLite (.db) version of the Sample project, one of the several demonstration projects that are included with Epi Info 7, is included in the Sample folder with the current version of Epi Info.<br><br>
You can use the Make PRJ File->From Epi Info 7 project tool in Epi Info's Form Designer. To begin, open Form Designer, click the Tools menu, and then click Make PRJ File and From Epi Info 7 project (SQLite).<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_0.jpg)<br>
In the window that this opens, navigate to the Projects\Sample folder and open the SampleDB (.db) file.<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_1.jpg)<br><br>
And the SampleDB project is created.<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_2.jpg)<br><br>
You can now open the SampleDB project (SampleDB.prj) in Form Designer or other Epi Info 7 tools.<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_3.jpg)<br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_4.jpg)<br><br>
Like Sample.prj, SampleDB.prj contains a Classic Analysis program for teaching and demonstrating Epi Info analysis tools. Click the Open Pgm button in Classic Analysis.<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_5.jpg)<br><br>
Use the ellipsis (...) button to select SampleDB.prj as the Project File. Then select Statistics from the Program drop-down list and click OK.<br><br>
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_6.jpg)<br><br>
This opens the program in the Program Editor. Notice that the program reads form data from the SampleDB.prj project. This is the project whose data repository is SQLite. Run this program and compare its runtime with that of the same program in the Sample.prj project, whose data repository is MS Access (.mdb).
![PRJ from existing SQLite DB](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_SampleDB_PRJ_7.jpg)<br><br>
<b>Make a project (.prj) from an existing SQLite (.db) repository</b><br>
It takes just a few quick steps to make a SQLite copy of an existing Epi Info project.<br><br>
Open the project (in this example, the Salmonellosis project that is packaged with Epi Info) in Form Designer. Right-click on the top node, the name of the project, and select Quick Save Project as Template.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_0.jpg)<br><br>
Close the project and see that the new template is on the list of project templates. Double-click it.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_1.jpg)<br><br>
This opens a window where you can name the new project and select its data repository type. Microsoft Access is the default repository type. Click that list and select SQLite Database.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_2.jpg)<br><br>
Confirm that the value of Provider changes to Epi.Data.SQLite and click OK.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_3.jpg)<br><br>
This creates and opens a new copy of the project.<br><br>
In the Project Explorer tree on the left, click the form to which you wish to import data (in this example that is Survey_Final) and then click the Enter Data button at the top.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_4.jpg)<br><br>
Accept the two questions about creating a new data table for this form and the form will open in Epi Info Enter. To import the records from the Access (.mdb) version of the project, click File->Import Data->From Epi Info 7 Project.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_5.jpg)<br><br>
Click Browse and navigate to the old version of the project and select it. The "From data to import:" field will automatically populate with the form of the same name. Click the Import button at the bottom.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_6.jpg)<br><br>
The import may take several seconds and a status bar will appear.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_7.jpg)<br><br>
When the import is complete, close the import window and see the form displaying data and the same number of records as the original version.<br><br>
![SQLite version of existing Epi Info project](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_Salmonellosis_DB_8.jpg)<br><br>
<b>Create a new project and form with an SQLite Data Repository</b><br>
Making a project with an SQLite Database (.db) repository is nearly identical to making a project with an Access (.mdb) repository.<br><br>
In Form Designer, click the New Project button to open a New Project window. Notice the default repository is Microsoft Access 2002-2003 (.mdb).<br><br>
![New Epi Info project with SQLite repository](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_New_DB_PRJ_0.jpg)<br><br>
Name the new project and change the Data Repository to SQLite Database.<br><br>
![New Epi Info project with SQLite repository](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_New_DB_PRJ_1.jpg)<br><br>
Give the form a name and click OK.<br><br>
![New Epi Info project with SQLite repository](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_New_DB_PRJ_2.jpg)<br><br>
The project with blank form appears and you may add labels and controls as always.<br><br>
![New Epi Info project with SQLite repository](https://github.com/zfj4/Epi-Info-iOS/blob/master/Make_New_DB_PRJ_3.jpg)<br><br>
