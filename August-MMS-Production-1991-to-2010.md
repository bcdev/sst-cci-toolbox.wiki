Status 2011-08-25T15:00:00

Recovery for the partial production of 2009 and 2008 during the weekend continues. 2010 is completely processed but requires MMD generation (and valiadation). MMD generation for one 2010-12-02 MMD is under validation. 

Automation has progressed, too. Staging, ingestion and matchup2 processing runs in an automated chain for 2007.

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
    ref.flag update   |x| | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    data staging      |x|x|x|x| | | | | | | | | | | | | | | | | (~24h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    history ingestion |x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x|x| completed
    ingestion         |x|x|x|x| | | | | | | | | | | | | | | | |
    matchup2 (sat.d.) |x|x|x|x| | | | | | | | | | | | | | | | | (~24h/year)
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    arc1+2            |x|x|x| | | | | | | | | | | | | | | | | | (~4h/year)
    nwp+arc3          |x|x|o| | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      |d| | | | | | | | | | | | | | | | | | | |
    RRDP training     |d| | | | | | | | | | | | | | | | | | | |
    RRDP alg.sel.     |d| | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~20 TB

