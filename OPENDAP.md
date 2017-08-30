This is an example query to retrieve all dissolved oxygen and chlorophyll results for buoy BGSUSD2:

http://tds.glos.us/thredds/dodsC/buoy_agg/bgsusd2/bgsusd2.ncml.ascii?time,YCHLOR

The URL is an [OPENDAP](https://www.opendap.org/) request that returns an ASCII result along the lines of 

    Dataset {
        Float64 time[time = 5155];
        Float64 YCHLOR[time = 5155];
    } buoy_agg/bgsusd2/bgsusd2.ncml;
    ---------------------------------------------
    time[5155]
    5.196096E8, 5.196105E8, 5.196114E8, 
      .
      .
      .
    5.258079E8, 5.258088E8, 5.258097E8   
    
    YCHLOR[5155]
    1.2, 1.3, 1.2, 
      .
      .
      .
    2.0, 2.0, 2.0, 2.2

# Manual Generation of Query URL

The URL shown above was created through the following steps:

1. Go to http://tds/glos.us, then click on `GLOS_Buoys`.

2. At http://tds.glos.us/thredds/buoys/glos_buoys.html, click on `Buoy_Aggregations`. The underlying data are stored in daily chunks which are aggregated into complete periods of record.

3. At http://tds.glos.us/thredds/catalog/buoy_agg/catalog.html, find and click on `bgsusd2`.

4. At http://tds.glos.us/thredds/catalog/buoy_agg/bgsusd2/catalog.html, click on `bgsusd2.ncml`.

5. At http://tds.glos.us/thredds/catalog/buoy_agg/bgsusd2/catalog.html?dataset=buoy_agg/bgsusd2/bgsusd
2.ncml, click on the OPENDAP link.

6. At http://tds.glos.us/thredds/dodsC/buoy_agg/bgsusd2/bgsusd2.ncml.html, 

    - Check "time" and "YCHLOR" checkboxes
    - Click on "Get ASCII button" at top
    - New page opens with query URL and query results



Click 




