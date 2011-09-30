Status 2011-09-30T09:00:00

Processsing of 2010, 2009, 2008 and 2007 are completed, the MMD generation for 2006 is ongoing. We still observe many issues (~ 20% of the steps that are else automatically scheduled) that require manual interaction. Some of them can be solved by simply re-running (e.g. some CDO failures). Others require modification of parameters (MMD generation requires more main memory for certain months). Others again require to skip the failure after analysis (ARC2 fails in some cases, or input data is missing). The main limitation still is thetis that requires more than one hour per query instead of less than 10 seconds if overloaded.

    x=completed
    o=ongoing
    r=reprocessing
    d=automation development

                      |2|2|2|2|2|2|2|2|2|2|2|1|1|1|1|1|1|1|1|1|
                      |0|0|0|0|0|0|0|0|0|0|0|9|9|9|9|9|9|9|9|9|
                      |1|0|0|0|0|0|0|0|0|0|0|9|9|9|9|9|9|9|9|9|
                      |0|9|8|7|6|5|4|3|2|1|0|9|8|7|6|5|4|3|2|1|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MD ingestion      |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    MD duplicates     |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    matchup1 (MD)     |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    timeandlocation   |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ref.flag update   |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    data staging      |x|x|x|x|x| | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    history ingestion |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ingestion         |x|x|x|x|x| | | | | | | | | | | | | | | |
    matchup2 (sat.d.) |x|x|x|x|x| | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    arc1+2            |x|x|x|x|x| | | | | | | | | | | | | | | |
    nwp+arc3          |x|x|x|x|x| | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      |x|x|x|x|o| | | | | | | | | | | | | | | |
    RRDP training     |x|x|x|x|o| | | | | | | | | | | | | | | |
    RRDP alg.sel.     |x|x|o|x|o| | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        |x| | |x| | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~15 TB

