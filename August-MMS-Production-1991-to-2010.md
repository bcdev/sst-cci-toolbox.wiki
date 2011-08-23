Status 2011-08-23T09:00:00

we did not fully recover from the partial production of 2009 and 2008 during the weekend yet. The requests are prepared to do this and it is progressing but may require until tomorrow. 

Furthermore, we have an approach to group the tasks in a better way to optimise the use of the database and to avoid overload. This approach has to be implemented together with the overall automation of the production. (We still submit monthly jobs manually)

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
    nwp+arc3          |o|o|o| | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      | | | | | | | | | | | | | | | | | | | | |
    RRDP training     | | | | | | | | | | | | | | | | | | | | |
    RRDP alg.sel.     | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~18 TB

