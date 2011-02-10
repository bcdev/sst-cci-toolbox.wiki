The sub-scene extraction exchange format is the format of files, which contain extracted sub-scenes of AATSR, AVHRR GAC and PMW sensor data. The files shall constitute input for the modified ARC processor.

The file format will comply with netCDF 3 and CF Conventions.

# Discussion

There are at least two high-level options:
1. put each sub-scene extract into a single netCDF file  
2. put all sub-scene extracts into a single netCDF file, for each sensor  

## Pros (+) and cons (-)
### Option 1
* simple file format (+)
* can be read with BEAM (+)
* uncountably many small files (-)
### Option 2
* simple file format as long as each variable has the same dimensions for all records (+)
* cannot be read with BEAM yet (-)
* few files (+)
* file size is limited to 2 GB (-)






