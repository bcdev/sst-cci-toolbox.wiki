Status 2011-08-22T09:00:00

We have tried to process arc12 and nwparc3 for 2009 and 2008 over the weekend. We run into two difficulties:

 ** too many concurrent database connections
 ** disk quota exceeded for the log files (which we store in our account on the frontend)

The first issue caused that about half of the data has not been processed. The second issue causes that we do not know exactly what is processed and what failed. We now need additional time to manually recover.

    x=completed
    o=ongoing
    d=automation development

                      |2|2|2|2|2|2|2|2|2|2|2|1|1|1|1|1|1|1|1|1|
                      |0|0|0|0|0|0|0|0|0|0|0|9|9|9|9|9|9|9|9|9|
                      |1|0|0|0|0|0|0|0|0|0|0|9|9|9|9|9|9|9|9|9|
                      |0|9|8|7|6|5|4|3|2|1|0|9|8|7|6|5|4|3|2|1|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MD ingestion      |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    MD duplicates     |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    matchup1 (MD)     |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed (~6h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    timeandlocation   |x| | | | | | | | | | | | | | | | | | | |
    ref.flag update   |x| | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    sat.data staging  |x|x|x|x| | | | | | | | | | | | | | | | | (~24h/year)
    clavrx staging    |x|x|x|x|x| | | | | | | | | | | | | | | |
    nwp staging       |x|x|x|x| | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    history ingestion |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ingestion         |x|x|x| | | | | | | | | | | | | | | | | |
    matchup2 (sat.d.) |x|x|x| | | | | | | | | | | | | | | | | | (~24h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    arc1+2            |x|o|o| | | | | | | | | | | | | | | | | | (~4h/year)
    nwp+arc3          |d|o|o| | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      | | | | | | | | | | | | | | | | | | | | |
    RRDP training     | | | | | | | | | | | | | | | | | | | | |
    RRDP alg.sel.     | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~18 TB

