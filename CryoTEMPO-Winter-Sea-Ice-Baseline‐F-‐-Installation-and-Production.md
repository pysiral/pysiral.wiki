This page described the setup of the CryoTEMPO winter sea ice (WSI)
and polar ocean (PO) production systems and the procedures for operation. 

# Open Actions

This section logs open actions for the CryoTEMPO Baseline-F release of the Winter Sea Ice and Polar Ocean thematic Products

- [ ] Level-2 processor settings for Polar Ocean are not yet included.
- [ ] The CryoSat-2 ICE L1b baseline-F includes updated tides. Does this need to be reflected in the preprocessor settings?

# Checklist

## Setup

- [ ] [Install pysiral from branch production/cryotempo-f001](#installation)
- [ ] Download static auxiliary data files
  - [ ] CryoTEMPO surface classification masks
  - [ ] [DTU25 mean sea surface](dtu25-mean-sea-surface)
  - [ ] Arctic Snow Climatology v1.1
- [ ] Setup operational download for
  - [ ] operational OSI-SAF sea ice concentration (OSI-408g)
  - [ ] US National Ice Center Ice Charts
- [ ] Setup operational ice chart conversion tool

# Changelog

Compared to the baseline-E release several aspects across all processing levels have changed in the baseline-F release.

This section provides a high level summary of changes and additions. Updates in data requirements or pysiral usage are
described further below.

## Level-1 Pre-Processor

- The pysiral Level-1 PreProcessor now stores `l1p` files in an additional sub-folder. Before only the file version was used to group
  l1p files with different pre-processor settings.
- Pre-processor settings have been added


## Level-2 Processor


## Level-3 Processor


# Installation

The intended install method of pysiral is `pip` directed to the production branch (`production/cryotempo-f001`)
on github:

```bash
pip install git+https://www.github.com/pysiral/pysiral.git@production/cryotempo-f001
```

> [!NOTE]
> The pysiral CryoTEMPO baseline-F branch requires a python version >= 3.10 and has been tested until python 3.14.

# Input Data

## New and Updated Auxiliary Datafiles

### CryoTEMPO Surface Classification

The CryoTEMPO surface classification masks are new in Baseline-F. The netCDF files can be downloaded from the AWI ftp server
(Anonymous Login, Encryption Disabled)

```text
ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/
```

| Hemisphere | FTP Link  |
| ---------- | --------- |
| Arctic     | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-nh-250m-v1p0.nc) |
| Antarctic     | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-sh-250m-v1p0.nc) |


## OSI-SAF sea ice concentration near real-time product

The [Sea-Ice Concentration (AMSR3) - OSI-408-g](https://osi-saf.eumetsat.int/products/osi-408-g) auxiliary data fiels is needed for the Cryo-TEMPO near real-time product.

The data files for both the northern and southern hemisphere are to be placed in the `{product_path}/{yyyy}/{mm}`, where

- `{product_path}`: The product path defined in `local_machine_def.yaml`  under the tag `auxdata_repository.sic.osi-408`

The expected filename is `ice_conc_{hemisphere}_polstere-100_amsr3_{yyyy}{mm}{dd}1200.nc`

> [!WARNING]
> The current implementation of the OSI-SAF near real-time products is not aware of
> the dataset version (in this case `g`). Since the filename changed the transition
> to AMSR3, the current near real-time processor settings will not work with older
> OSI-408 data.

### OSI-SAF sea ice concentration CDR/ICDR



## CryoTEMPO Northern Hemisphere Snow Climatology v1.1

An update version of the CryoTEMPO Northern Hemisphere Snow Climatology can be downloaded from the AWI gitlab:

| Hemisphere | HTTPS Link |
| ---------- | --------- |
| Arctic | [snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc](https://gitlab.awi.de/siteo/cryotempo/cryotempo-snowclim-v2/-/blob/main/snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc?ref_type=heads) |

The file needs to be placed in the same directory as version 1.0 in CryoTEMPO WSI baseline-E.

### DTU25 Mean Sea Surface

The most recent version of the DTU mean sea surface can be downloaded at [data.dtu.dk](https://data.dtu.dk/articles/dataset/DTU25MSS_Mean_Sea_Surface/29412275).

The CryoTEMPO implementation requires the version based on the WGS84 ellipsoid ([DTU25MSS_WGS84.nc](https://data.dtu.dk/ndownloader/files/55747802)).

The local directory of the netCDF file needs to be added to the tag `auxdata_repository.mss.dtu25` in `local_machine_def.yaml`.

#### Dataset Citation

> Andersen, Ole Baltazar; Nilsson, Bjarke (2025). DTU25MSS Mean Sea Surface. Technical University of Denmark. Dataset. https://doi.org/10.11583/DTU.29412275.v2


# Operation

This section describes the necessary processor calls for operational
production of the CryTEMPO baseline-F products.

## Level-1 Pre-Processor

## Level-2 Processor

## Level-2 Pre-Processor

## Level-3 Processor
