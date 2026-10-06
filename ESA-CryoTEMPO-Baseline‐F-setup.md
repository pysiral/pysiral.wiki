# CryoTEMPO Winter Sea Ice - Baseline-F: Installation and Production

## Open Actions

This section logs open actions for the CryoTEMPO Baseline-F release of the Winter Sea Ice and Polar Ocean thematic Products

## Changelog

Compared to the baseline-E release several aspects across all processing levels have changed in the baseline-F release. 

This section provides a high level summary of changes and additions. Updates in data requirements or pysiral usage are 
described further below. 

### Level-1 Pre-Processor

- The pysiral Level-1 PreProcessor now stores `l1p` files in an additional sub-folder. Before only the file version was used to group 
  l1p files with different pre-processor settings. 
- Pre-processor settings have been added 


### Level-2 Processor

### Level-3 Processor


## Installation

The intended install method of pysiral is `pip`  the github repository. 

```bash
pip install git+https://www.github.com/pysiral/pysiral.git@production/cryotempo-f001
```

**Note**: pysiral requires a python version >= 3.10 and has been tested until python 3.14. 


## Operation



### New and Updated Auxiliary Datafiles

#### CryoTEMPO Surface Classification



#### OSI-SAF sea ice concentration CDR/ICDR

### CryoTEMPO Northern Hemisphere Snow Climatology v1.1

An update version of the CryoTEMPO Northern Hemisphere Snow Climatology can be downloaded from 
the AWI gitlab: [snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc](https://gitlab.awi.de/siteo/cryotempo/cryotempo-snowclim-v2/-/blob/main/snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc?ref_type=heads)

The file needs to be placed in the same directory as version 1.0 in CryoTEMPO WSI baseline-E:


#### DTU25 Mean Sea Surface

[DTU25MSS_WGS84.nc](https://data.dtu.dk/ndownloader/files/55747802)

[data.dtu.dk](https://data.dtu.dk/articles/dataset/DTU25MSS_Mean_Sea_Surface/29412275)


### Level-1 Pre-Processor

### Level-2 Processor

### Level-2 Pre-Processor

### Level-3 Processor


. 