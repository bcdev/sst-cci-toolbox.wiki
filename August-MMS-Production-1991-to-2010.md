Status 2011-09-16T09:00:00

Re-processsing had to be restarted for the steps starting from arc3 after detecting the bug in NWP interpolation. Corrections had to be applied to the results after detecting the mixup of channels in ARC3 outputs. The RRDP test dataset fpr 2010 has been completed, but the generation of the full MMD for 2010 failed several times because of overload of the database server and is ongoing. Further optimisation may help but is time-consuming.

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
    arc1+2            |x|x|.|.| | | | | | | | | | | | | | | | |
    nwp+arc3          |x|.|.|.| | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    MMD complete      |r|.|.| | | | | | | | | | | | | | | | | |
    RRDP training     |x|.|.| | | | | | | | | | | | | | | | | |
    RRDP alg.sel.     |r|.| | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    de-staging        | | | | | | | | | | | | | | | | | | | | |
    ------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    
    staging area usage: ~20 TB

