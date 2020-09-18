# Welcome to the WeatherBridgeDataArchive wiki!

## Allows users to archive their Weatherbridge/Meteobridge data.  Data is written to .CSV files which can be read in Microsoft Excel or a text reader.

### Directory layout:
**Archives**
> **2020**
> > _[MMMyyyy].csv_   (Stores daily data in a single line for each day of the month.)

<img width="682" alt="wbda_month_csv" src="https://user-images.githubusercontent.com/1663602/93624904-11b6b100-f9af-11ea-83b6-361c91c40e42.png">

> > _[MMddyyyy].csv_  (Stores data by individual updates by day.  Update frequency is configurable by user.  A single line is written for each update event.)

<img width="634" alt="wbda_daily_csv" src="https://user-images.githubusercontent.com/1663602/93624843-f5b30f80-f9ae-11ea-824a-4c13144375c1.png">

**Images**

> **Records**

> > _records[Mdyyyy].png_  (Snapshot of Records tab is stored every night at midnight)

**Logs**

> >_ wbda_[Mdyy]-[timesrun]_.log  (A separate log file is saved for each time the program is run.)

**$tmp**

> > _amb-[Mdyy].json_   (The data file for the Ambient Weather download.)



## Main Screen:

<img width="593" alt="wbda_main_scrn" src="https://user-images.githubusercontent.com/1663602/93617438-f85c3780-f9a3-11ea-93f2-c056436f8ae9.png">

There are four (4) countdown timers located on the status bar at the bottom of the form.

> 1. Archive update

> 2. Records update

> 3. Ambient Weather update

> 4. Weatherbridge update


## Options Screen:

<img width="394" alt="wbda_options_scrn" src="https://user-images.githubusercontent.com/1663602/93617574-2477b880-f9a4-11ea-9260-92afd0bfa79e.png">

See [Setup Information](https://github.com/dmaidon/WeatherBridgeDataArchive/wiki/Setup-Information) page for instructions on options.

