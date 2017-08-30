``Example query to retrieve all dissolved oxygen and chlorophyll results for buoy BGSUSD2:

[http://tds.glos.us/thredds/dodsC/buoy_agg/bgsusd2/bgsusd2.ncml.ascii?time,YCHLOR](http://tds.glos.us/thredds/dodsC/buoy_agg/bgsusd2/bgsusd2.ncml.ascii?time,YCHLOR)

This is an [OPENDAP](https://www.opendap.org/) request that returns an ASCII result along the lines of 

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


http://tds.glos.us/thredds/catalog/buoy_agg/bgsusd2/catalog.html

- Click on bgsusd2.ncml

http://tds.glos.us/thredds/catalog/buoy_agg/bgsusd2/catalog.html?dataset=buoy_agg/bgsusd2/bgsusd2.ncml

- Click on OPENDAP 

http://tds.glos.us/thredds/dodsC/buoy_agg/bgsusd2/bgsusd2.ncml.html 

- Check "time" and "YCHLOR" checkboxes
- Click on "Get ASCII button" at top
- New page opens with query URL and query results



Click 




