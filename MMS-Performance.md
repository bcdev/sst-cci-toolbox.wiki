MMS runtime is critical for SST CCI because of the large amount of data. 
The processes of MMS are:

* ingestion including registration of satellite orbit files
* matchup computation
* subscene extraction and ARC processing
* MMD extraction

Preliminary runtimes for these activities (with some reservations!) for one month of input data are:

* ingestion (excluding registration of satellite orbit files): 68 minutes
* matchup computation (including single sensor matchups): 115 minutes

Subscene extraction and ARC processing will partially be distributed to the eddie cluster. Time will depend on the number of matchups. For AVHRR it will mainly be the time for job submission and result retrieval and ingestion. In the end this may be in the same order of magnitude. For the other sensors the process currently is done on the MMS machine which may become a bottleneck. In this case, the same approach as for AVHRR can be implemented.

MMD extraction is expected to be in the same order of magnitude, again. Time will directly depend on the number of matchups.
