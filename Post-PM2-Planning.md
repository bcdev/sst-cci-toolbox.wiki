Implement MMD extraction
* Define mandatory metadata in MMD allowing for tracing back algorithm outputs to input records
* NetCDF formatting according to Gary's spec.

Database model refinement with respect to
* algorithm outputs (algo name, version, source, author, ...)
* queryable fields that are not konwn yet, e.g. come from field generating plug-ins

Verify matching is correct with respect to Gary's number of hits

Complete data inputs
* Extract subscenes of satellite data (BEAM tools)
      * ATSR - done, use BEAM reader
      * NOAA AVHRR GAC - to be completed (2-3d)
      * PMW - test BEAN NetCDF reader
* Ingest and extract additional satellite and auxiliary data
    * In-situ history
    * TOMS Aerosol  
    * Sea-ice
    * ECMWF NWP 
* Integrate invocation of ARC incl. RT-TOV
    * Await inputs from Owen (CLI spec, IODD) 

Develop flexible CLI (e.g. Apache command-line parser)

Deploy to UoE VM and check access to Eddie FS
