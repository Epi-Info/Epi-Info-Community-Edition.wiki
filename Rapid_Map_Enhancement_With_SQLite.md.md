# Rapid Map Enhancement with SQLite
Many will find data management with SQLite easier and more efficient than data management with MDB files. This can be one of the advantages of using 
SQLite as the data repository.<br><br>
This example shows how to take a <a href="Maps_With_Epi_Info_7.md">frequently-demonstrated</a> Epi Info map and use SQLite to have it present more information.<br><br>
The Sample.mdb database that is packaged and shipped with Epi Info 7 contains two tables of data from the famous 1854 London Soho Cholera Epidemic, 
SohoDead and SohoPump. These tables are used to demonstrate Epi Info Maps, showing the locations of cholera deaths and nearby public water pumps.<br><br>
SampleDB.db in the same folder is a SQLite version of the same database. With these two tables, we can produce this map showing those locations.<br><br>
![Soho Cholera Data](https://github.com/zfj4/Epi-Info-iOS/blob/master/soho_dead_and_pumps.png)<br>
This map shows the likely source of cholera, one pump amidst all of the deaths. But it doesn't tell or confirm which specific pump this is. We can use the ease of creating and populating SQLite tables to add more information to the map. We can add another layer that points to another table containing a single row, the row that is the source pump.<br><br>
SampleDB.db contains these two tables:
```
sqlite> .schema SohoDead
CREATE TABLE SohoDead(ADDRESS, X_COORD, Y_COORD);
sqlite> .schema SohoPump
CREATE TABLE SohoPump(PUMP_ID, NAME, X_COORD, Y_COORD);
```
And these are the sources of the two data layers in the above map.<br><br>
SohoPump contains these rows:
```
sqlite> select * from SohoPump;
1.0|Great Marlborough Street Pump|-0.13915|51.51682
2.0|Oxford Street Pump #1|-0.1354|51.51837
3.0|Oxford Street Pump #2|-0.13411|51.51853
4.0|Warwick Street Pump|-0.13779|51.51237
5.0|Bridle Lane Pump|-0.13576|51.51273
6.0|South Soho Pump|-0.13318|51.51331
7.0|Dean Street Pump|-0.13107|51.51356
8.0|Coventry Street Pump|-0.13351|51.51099
9.0|Vigo Street Pump|-0.13918|51.51117
10.0|Broad Street Pump|-0.13629|51.51489
11.0|Craven Chapel Pump|-0.13915|51.51565
```
We use SQL to create a new table containing just the Broad Street Pump row.
```
CREATE TABLE BroadStreetPump(PUMP_ID, NAME, X_COORD, Y_COORD);
sqlite> INSERT INTO BroadStreetPump SELECT * FROM SohoPump WHERE NAME='Broad Street Pump';
sqlite> select * from BroadStreetPump;
10.0|Broad Street Pump|-0.13629|51.51489
```
Now we simply add this table as an additional layer, with a differently colored circle as its marker, and use the Map Layers tab's arrows to move the SohoPump layer to the top. This confirms that the Broad Street Pump is indeed the one closest to the majority of the cholera deaths:<br><br>
![Soho Cholera Data](https://github.com/zfj4/Epi-Info-iOS/blob/master/soho_dead_and_specific_pump.png)<br>