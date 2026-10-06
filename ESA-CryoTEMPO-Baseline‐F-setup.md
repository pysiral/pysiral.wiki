# CryoTEMPO Winter Sea Ice - Baseline-F: Installation and Production

## Checklist

**Setup**

- [ ] [Install pysiral from branch production/cryotempo-f001](#installation)
- [ ] Download static auxiliary data files
  - [ ] CryoTEMPO surface classification masks
  - [ ] [DTU25 mean sea surface](dtu25-mean-sea-surface)
  - [ ] Arctic Snow Climatology v1.1
- [ ] Setup operational download for
  - [ ] operational OSI-SAF sea ice concentration (OSI-408g)
  - [ ] US National Ice Center Ice Charts
- [ ] Setup operational ice chart conversion tool



 

## Open Actions

This section logs open actions for the CryoTEMPO Baseline-F release of the Winter Sea Ice and Polar Ocean thematic Products

- [ ] Level-2 processor settings for Polar Ocean are not yet included. 
- [ ] The CryoSat-2 ICE L1b baseline-F includes updated tides. Does this need to be reflected in the preprocessor settings?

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

The intended install method of pysiral is `pip` directed to the production branch (`production/cryotempo-f001`)
on github:

```bash
pip install git+https://www.github.com/pysiral/pysiral.git@production/cryotempo-f001
```

> [!NOTE]
> The pysiral CryoTEMPO baseline-F branch requires a python version >= 3.10 and has been tested until python 3.14. 


## Operation



### New and Updated Auxiliary Datafiles

#### CryoTEMPO Surface Classification

The CryoTEMPO surface classification masks are new in Baseline-F. The netCDF files can be downloaded from the AWI ftp server
(Anonymous Login, Encryption Disabled)

```
ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/
```


| Hemisphere | FTP Link  |
| ---------- | --------- | 
| Arctic     | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-nh-250m-v1p0.nc) |
| Antarctic     | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-sh-250m-v1p0.nc) |


#### OSI-SAF sea ice concentration CDR/ICDR

### CryoTEMPO Northern Hemisphere Snow Climatology v1.1

An update version of the CryoTEMPO Northern Hemisphere Snow Climatology can be downloaded from 
the AWI gitlab: 

| Hemisphere | HTTPS Link  |
| ---------- | --------- | 
| Arctic | [snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc](https://gitlab.awi.de/siteo/cryotempo/cryotempo-snowclim-v2/-/blob/main/snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc?ref_type=heads) |

The file needs to be placed in the same directory as version 1.0 in CryoTEMPO WSI baseline-E.


#### DTU25 Mean Sea Surface

[DTU25MSS_WGS84.nc](https://data.dtu.dk/ndownloader/files/55747802)

[data.dtu.dk](https://data.dtu.dk/articles/dataset/DTU25MSS_Mean_Sea_Surface/29412275)


### Level-1 Pre-Processor

### Level-2 Processor

### Level-2 Pre-Processor

### Level-3 Processor


. 