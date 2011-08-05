This page describes the initial process of ingestion, matchup computation and complete MMD generation. The process shall follow "option 2c" with parallelisation of all three parts on the Eddie cluster, but with a final centralised database.

    hosts: thetis, Eddie frontend, Eddie nodes
    database: mmdb1 on thetis located in /home/v1mbottc/mms/db
    backups: /exports/nas/exports/cse/geos/scratch/gc/sst-cci/db-backups
    archive: /exports/nas/exports/cse/geos/scratch/gc/sst-cci/archive

The process is split into several phases:

1. MD ingestion + removal of duplicates
2. matchup computation
3. timeandlocation file extraction + referenceflag updates
4. small datasets ingestion and coincidences
5. staging (per year or month)
6. satellite data ingestion and coincidences (per month)
7. ARC1+2 (+ NWP?) + reingestion (per month)
8. NWP + ARC3 + regingestion (per month)
9. MMD generation (per month)
10. de-staging of satellite data

## MD ingestion + removal of duplicates

This step ingests MD files of ATSR, METOP, SEVIRI and AVHRR for 1991 to 2010.

    host: thetis
    configuration: /home/v1mbottc/mms/requests/md/mms-config-ingest-md.properties
    tool: mmsingest.sh
    trace: /home/v1mbottc/mms/log/ingestion-md.out

Execution:

    ssh v1mbottc@thetis
    cd mms/requests/md
    ./ingest-md.sh

performed 2011-08-04 and 2011-08-05, runtime 7.5 h

Number of observations per sensor and year before removal of duplicates:

    mmdb1=# select sensor, extract(year from time), count(*) from mm_observation group by sensor, extract(year from time);
      sensor  | date_part |  count  
    ----------+-----------+---------
     atsr_md  |      1991 |   62914
     atsr_md  |      1992 |  163707
     atsr_md  |      1993 |  180238
     atsr_md  |      1994 |  165508
     atsr_md  |      1995 |  311393
     atsr_md  |      1996 |  185769
     atsr_md  |      1997 |  209854
     atsr_md  |      1998 |  165407
     atsr_md  |      1999 |  184064
     atsr_md  |      2000 |  187846
     atsr_md  |      2001 |  186961
     atsr_md  |      2002 |  303944
     atsr_md  |      2003 |  349071
     atsr_md  |      2004 |  274494
     atsr_md  |      2005 |  345834
     atsr_md  |      2006 |  397214
     atsr_md  |      2007 |  387729
     atsr_md  |      2008 |  455368
     atsr_md  |      2009 |  475167
     atsr_md  |      2010 |  495443
     atsr_md  |      2011 |      71
     avhrr_md |      1991 |   90507
     avhrr_md |      1992 |  156354
     avhrr_md |      1993 |  171920
     avhrr_md |      1994 |  172637
     avhrr_md |      1995 |  223063
     avhrr_md |      1996 |  260955
     avhrr_md |      1997 |  212109
     avhrr_md |      1998 |  243354
     avhrr_md |      1999 |  310978
     avhrr_md |      2000 |  148986
     avhrr_md |      2001 |  456065
     avhrr_md |      2002 |  573236
     avhrr_md |      2003 |  768107
     avhrr_md |      2004 |  431492
     avhrr_md |      2005 | 1006129
     avhrr_md |      2006 | 1064924
     avhrr_md |      2007 |  580919
     metop    |      2007 | 1302899
     metop    |      2008 | 2794348
     metop    |      2009 | 3012068
     metop    |      2010 | 2892698
     metop    |      2011 |       7
     seviri   |      2009 |     273
     seviri   |      2010 | 1889573
    (45 rows)



