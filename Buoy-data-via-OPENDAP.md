This is an example query to retrieve all chlorophyll results for buoy BGSUSD2:

http://tds.glos.us/thredds/dodsC/buoy_agg_standard/bgsusd2/bgsusd2.ncml.ascii?time,YCHLOR

The URL is an [OPENDAP](https://www.opendap.org/) request that returns an ASCII result along the lines of 

    Dataset {
        Float64 time[time = 5155];
        Float64 YCHLOR[time = 5155];
    } buoy_agg_standard/bgsusd2/bgsusd2.ncml;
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

## Manual Generation of Query URL

The URL shown above was created through the following steps:

1. Go to http://tds/glos.us, then click on `GLOS_Buoys`.

2. At http://tds.glos.us/thredds/buoys/glos_buoys.html, click on `Buoy_Aggregations`. The underlying data are stored in daily chunks which are aggregated into complete periods of record.

3. At http://tds.glos.us/thredds/catalog/buoy_agg_standard/catalog.html, find and click on `bgsusd2`.

4. At http://tds.glos.us/thredds/catalog/buoy_agg_standard/bgsusd2/catalog.html, click on `bgsusd2.ncml`.

5. At http://tds.glos.us/thredds/catalog/buoy_agg_standard/bgsusd2/catalog.html?dataset=buoy_agg_standard_names/bgsusd2/bgsusd2.ncml, click on the OPENDAP link.

6. At http://tds.glos.us/thredds/dodsC/buoy_agg_standard/bgsusd2/bgsusd2.ncml.html (the OPENDAP Data Access Form), 

    - Check "time" and "YCHLOR" checkboxes
    - Click on "Get ASCII button" at top
    - New page opens with query URL and query results

## Notes
- The URL produced manually is actually http://tds.glos.us/thredds/dodsC/buoy_agg_standard/bgsusd2/bgsusd2.ncml.ascii?time[0:1:5154],YCHLOR[0:1:5154]. The subscript[0:1:5154] loops the retrieval index from 0 to 5154 with an increment of 1. Removing the subscript retrieves all values.

- Retrieving the most recent time and observation may require two steps (manual or programmatic):

  - Inspection of the data description section (DDS) section at the bottom of the OPENDAP Data Access Form to determine the number of times and observations:

        DDS: 
        
        Dataset {
            String station_name;
            Float64 lat;
            Float64 lon;
            Float64 depth;
            Float64 time[time = 5155];
            Float64 DISOXY[time = 5155];
            Float64 YCHLOR[time = 5155];
            Float64 WDIR[time = 5155];
            Float64 ATMP[time = 5155];
            Float64 WTMP[time = 5155];
            Float64 SPCOND[time = 5155];
            Float64 WSPD[time = 5155];
            Float64 YBGALG[time = 5155];
            Float64 PH[time = 5155];
            Float64 YTURBI[time = 5155];
            Float64 DIOSAT[time = 5155];
            Float64 PRES[time = 5155];
          } buoy_agg/bgsusd2/bgsusd2.ncml;

  - Updating/adding the subscript [5154:1:5154] to retrieve the last value (5154 = 5155 - 1 because indexing is zero-based) to provide the URL http://tds.glos.us/thredds/dodsC/buoy_agg_standard/bgsusd2/bgsusd2.ncml.ascii?time[5154:1:5154],YCHLOR[5154:1:5154].

- Parameter attributes, including units and standard names, are available on the OPENDAP Data Access Form:

---

![OPENDAP Data Access Form](https://github.com/glos/IoH2O/blob/master/OPENDAP_daf.png)





