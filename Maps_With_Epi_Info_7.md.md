# Making Maps With Epi Info 7
Epi Info includes several sample projects, databases, and datasets for training and demonstrations. We will here use one of these to show how to plot events and items on a map.<br><br>
One of these databases has long been the Sample.mdb database in the Projects\Sample folder. That database contains the SohoDead and SohoPump tables, which list latitude and longitude locations of the dead and the pumps associated with the 1854 London Soho Cholera Epidemic. This example will use Epi Info Maps to display these items on a map, but will use the SQLite versions of these tables in the SampleDB.db database.<br><br>
Begin by clicking the Create Map button on the Epi Info main menu.<br><br>
![Epi Info Main Menu](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_main_menu.jpg)<br><br>
Click the map icon to add the base layer, the map.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_0.jpg)<br><br>
This example uses the map service in the tool's example.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_1.jpg)<br><br>
Next click the database icon to add a data layer. This layer will show the locations of the homes of cholera victims.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_2.jpg)<br><br>
Select the Case Cluster style for this layer.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_3.jpg)<br><br>
Select "SQLite Database" as the data type. Browse to SampleDB in the Projects\Sample directory and select it. Select the SohoDead table and select the appropriate latitude and longitude variables from the SohoDead table.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_4.jpg)<br><br>
Clusters of cases will appear on the map.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_5.jpg)<br><br>
Repeat this process to add a layer displaying the pump locations. But select the Spot Map style. Select the SohoPump table from the SampleDB database. And choose a shape and color that are easily distinguished from the case clusters.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_6.jpg)<br><br>
The dead and the pumps are shown on the same map.<br><br>
![Epi Info Main Map](https://github.com/zfj4/Epi-Info-iOS/blob/master/epi_info_map_7.jpg)<br>
