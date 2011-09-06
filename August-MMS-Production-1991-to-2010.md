Status 2011-09-06T10:00:00

Validation has revealed that the time of AVHRR observations had been converted in a wrong way. This influences ARC3 processing and the MMDs generated so far. MMD generation for one month of 2008 is still ongoing. We still face the problem that increased concurrency leads to extended runtimes of the single job.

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
    timeandlocation   |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ref.flag update   |x|x|x|x|x|o|o|o|o|o|o|o|o|o|o|o|o|o|o|o|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    data staging      |x|x|x|x|x| | | | | | | | | | | | | | | | (~24h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    history ingestion |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ingestion         |x|x|x|x|x| | | | | | | | | | | | | | | |
    matchup2 (sat.d.) |x|x|x|x|o| | | | | | | | | | | | | | | | (~24h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    arc1+2            |x|x|x|o| | | | | | | | | | | | | | | | | (~4h/year)
    nwp+arc3          |x|x|x|o| | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      |x|x|o| | | | | | | | | | | | | | | | | |
    RRDP training     |x|o|o| | | | | | | | | | | | | | | | | |
    RRDP alg.sel.     |x|o| | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~19 TB

