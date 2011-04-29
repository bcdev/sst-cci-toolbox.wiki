MMS runtime is critical for SST CCI because of the large amount of data. 
The processes of MMS are:

* ingestion including registration of satellite orbit files
* matchup computation
* subscene extraction and ARC processing
* MMD extraction

Preliminary runtimes for these activities (with some reservations!) for ONE MONTH of input data are:

* ingestion (excluding registration of satellite orbit files): 68 minutes
* matchup computation (including single sensor matchups): 115 minutes

Subscene extraction and ARC processing will partially be distributed to the eddie cluster. Time will depend on the number of matchups. For AVHRR it will mainly be the time for job submission and result retrieval and ingestion. In the end this may be in the same order of magnitude. For the other sensors the process currently is done on the MMS machine which may become a bottleneck. In this case, the same approach as for AVHRR can be implemented.

MMD extraction is expected to be in the same order of magnitude, again. Time will directly depend on the number of matchups.

The number of observations ingested for one month (06/2010) are:

`mmdb=# select sensor, count(*) from mm_observation group by sensor order by sensor;`

    `sensor     | count  `

`---------------+--------`

 `atsr_md       |  55188`

 `metop         | 244835`

 `seviri        | 167746`

 `aatsr         |     14`

 `avhrr_n18     |    424`

 `avhrr_n19     |    424`

 `tmi           |     16`

 `amsre         |     14`

 `seaice        |     60`

 `aai           |     30`

` history       |   1410`

Note that aatsr, tmi and amsre are included only for a single day in this measurement. Two avhrr sensors have been ingested offline not counted in the 68 minutes. history files usually cover a much larger period such that there will be not this number times the number of months.

The number of matchups computed are:

`mmdb=# select pattern&7, count(*) from mm_matchup group by pattern&7 order by pattern&7 desc;
 ?column? | count  
----------+--------`
        `7 |   6642  (atsr, metop and seviri)`
        `6 |  69207  (metop and seviri)`
        `5 |   4067  (atsr and seviri)`
        `4 | 143597  (seviri only)`
        `3 |  14408  (atsr and metop)`
        `2 | 161836  (metop only)`
        `1 |  30071  (atsr only)`

