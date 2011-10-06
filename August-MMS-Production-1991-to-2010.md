Status 2011-10-06T12:00:00

Processsing of 2010 to 2006 is completed, the MMD generation for 2003/2002, 1995, and 1992/1991 is ongoing. 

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
    data staging      |x|x|x|x|x| | |x|x| | | | | |x|x| | |x|x|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    history ingestion |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ingestion         |x|x|x|x|x| | |x|x| | | | | | |x| | |x|x|
    matchup2 (sat.d.) |x|x|x|x|x| | |x|x| | | | | | |x| | |x|x|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    arc1+2            |x|x|x|x|x| | |x|x| | | | | | |x| | |x|x|
    nwp+arc3          |x|x|x|x|x| | |x|x| | | | | | |x| | |x|x|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      |x|x|x|x|o| | |o|o| | | | | | |o| | |o|o|
    RRDP training     |x|x|x|x|o| | |x|x| | | | | | |o| | |o|o|
    RRDP alg.sel.     |x|x|o|x|o| | |x|x| | | | | | |o| | |o|o|
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        |x| |x|x|x| | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~19 TB

