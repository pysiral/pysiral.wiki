This page described the setup of the CryoTEMPO winter sea ice (WSI)
and polar ocean (PO) production systems and the procedures for operation.

# Open Actions

This section logs open actions for the CryoTEMPO Baseline-F release of the Winter Sea Ice and Polar Ocean thematic Products

- [ ] Level-2 processor settings for Polar Ocean are not yet included.
- [ ] Include updated version of the Mean Dynamic Topography ?
- [ ] Add update SLA uncertainty for Polar Ocean.
- [ ] The CryoSat-2 ICE L1b baseline-F includes updated tides. Does this need to be reflected in the preprocessor settings?

# Checklist

## Setup

- [ ] [Install pysiral from branch production/cryotempo-f001](#installation)
- [ ] Download static auxiliary data files
  - [ ] [CryoTEMPO surface classification masks](#cryotempo-surface-classification)
  - [ ] [DTU25 mean sea surface](#dtu25-mean-sea-surface)
  - [ ] [DTU26 mean dynamic topography](#dtu26-mean-dynamic-topography)
  - [ ] [Arctic Snow Climatology v1.1](#arctic-snow-climatology)
  - [ ] [Antarctic Snow Climatology](#antarctic-snow-climatology)
  - [ ] [Sea ice concentration CDR](#sea-ice-concentration-rep)
- [ ] Setup operational download for
  - [ ] [operational sea ice concentration (OSI-408g)](#sea-ice-concentration-nrt)
  - [ ] [sea ice concentration ICDR](#sea-ice-concentration-rep)
  - [ ] US National Ice Center Ice Charts
- [ ] Setup operational ice chart conversion tool

# Changelog

Compared to the baseline-E release several aspects across all processing levels have changed in the baseline-F release.

This section provides a high level summary of changes and additions. Updates in data requirements or pysiral usage are
described further below.

## Level-1

- The pysiral Level-1 PreProcessor now stores `l1p` files in an additional sub-folder. Before only the file version was used to group
  l1p files with different pre-processor settings.
- Pre-processor settings have been added

## Level-2

## Level-3

# Installation

The intended install method of pysiral is `pip` directed to the production branch (`production/cryotempo-f001`)
on github:

```bash
pip install git+https://www.github.com/pysiral/pysiral.git@production/cryotempo-f001
```

> [!NOTE]
> The pysiral CryoTEMPO baseline-F branch requires a python version >= 3.10 and has been tested until python 3.14.

# Input Data

## CryoSat-2 Primary Data

The CryoTEMPO baseline-F production branch is configured to use both baseline-E & F of the CryoSat-2 ICE L1b products for near real-time and reprocessed latencies. The required radar modes are `sar` and `sin`.

## Auxiliary Datasets

This section describes the requires auxiliary datasets, both static and dynamic (need to be updated during operations).

### CryoTEMPO Surface Classification

The CryoTEMPO surface classification masks are new in Baseline-F. The netCDF files can be downloaded from the AWI ftp server
(Anonymous Login, Encryption Disabled)

```text
ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/
```

| Hemisphere | FTP Link                                                                                                                                                                |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Arctic     | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-nh-250m-v1p0.nc) |
| Antarctic  | [cryotempo-surface_classification-nh-250m-v1p0.nc](ftp://ftp.awi.de/sea_ice/projects/cryotempo/surface-classification/cryotempo-surface_classification-sh-250m-v1p0.nc) |

### Sea ice concentration (NRT)

The [Sea-Ice Concentration (AMSR3) - OSI-408-g](https://osi-saf.eumetsat.int/products/osi-408-g) auxiliary data fiels is needed for the Cryo-TEMPO near real-time product.

The data files for both the northern and southern hemisphere are to be placed in the `{product_path}/{yyyy}/{mm}`, where

- `{product_path}`: The product path defined in `local_machine_def.yaml`  under the tag `auxdata_repository.sic.osi-408`

The expected filename is `ice_conc_{hemisphere}_polstere-100_amsr3_{yyyy}{mm}{dd}1200.nc`

> [!WARNING]
> The current implementation of the OSI-SAF near real-time products is not aware of
> the dataset version (in this case `g`). Since the filename changed the transition
> to AMSR3, the current near real-time processor settings will not work with older
> OSI-408 data.

Citation:

> EUMETSAT OSI SAF, Global Sea Ice Concentration (AMSR3) (2026), OSI-408-g, doi: 10.15770/EUM_SAF_OSI_NRT_2023

### Sea Ice Concentration (REP)

The sea ice concentration dataset for the regular operational processing and the full mission reprocessing includes source data from SSMIS, AMSR2 and AMSR3.
This is implemented by using the corresponding OSI-SAF climate data record and interim climate data records:

- CDR: [Reprocessed (CDR) Sea Ice Concentration v3.1 (OSI-450-a1) Files](https://thredds.met.no/thredds/catalog/osisaf/met.no/reprocessed/ice/conc_450a1_files/catalog.html) ([ftp](ftp://osisaf.met.no/reprocessed/ice/conc/v3p1))
- ICDR: [Continuously Reprocessed (ICDR) Sea Ice Concentration v3.0 from AMSR2 (OSI-438) and AMSR3 (OSI-438-a) Files](https://thredds.met.no/thredds/catalog/osisaf/met.no/reprocessed/ice/conc_450a1_files/catalog.html) ([ftp](ftp://osisaf.met.no/reprocessed/ice/conc-cont-reproc-amsr/v3p0))

The input data needs to be organized as follows:

- directory: `{product_dir}/{record_type}/{record_type_version}/{yyyy}/{mm}`
- filename `ice_conc_{hemisphere_code}_ease2-250_{record_type}-{record_type_version}_{year}{month}{day}1200.nc`

where

- `product_dir`: The directory defined in `local_machine_def.yaml` for the tag `auxdata_repository.sic.osi-cdr-icdr`
- `data_record_type`: Either `cdr` or `icdr`
- `record_type_version`: `v3p1` for data_record_type=`cdr` and `v3p0_amsr` for data_record_type=`icdr`
- `hemisphere`: Either `nh` or `sh`  (Both are stored in the same directory for any given month)

### Arctic Snow Climatology

An update version of the CryoTEMPO Northern Hemisphere Snow Climatology can be downloaded from the AWI gitlab:

Arctic: [snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc](https://gitlab.awi.de/siteo/cryotempo/cryotempo-snowclim-v2/-/blob/main/snow-climatology-w99_smlg-ease2_nh_12p5km-p1m-v1p1.nc?ref_type=heads)

The file needs to be placed in the same directory as version 1.0 in CryoTEMPO WSI baseline-E.

### Antarctic Snow Climatology

### DTU25 Mean Sea Surface

The most recent version of the DTU mean sea surface can be downloaded at [data.dtu.dk](https://data.dtu.dk/articles/dataset/DTU25MSS_Mean_Sea_Surface/29412275).

The CryoTEMPO implementation requires the version based on the WGS84 ellipsoid ([DTU25MSS_WGS84.nc](https://data.dtu.dk/ndownloader/files/55747802)).

The local directory of the netCDF file needs to be added to the tag `auxdata_repository.mss.dtu25` in `local_machine_def.yaml`.

Dataset Citation:

> Andersen, Ole Baltazar; Nilsson, Bjarke (2025). DTU25MSS Mean Sea Surface. Technical University of Denmark. Dataset. <https://doi.org/10.11583/DTU.29412275.v2>

### DTU26 Mean Dynamic Topography

The DTU26 mean dynamic topography file (`dtu26mdt_err_lon180.nc`) is supplied directly by the DTU team and must be placed in the directory
defined in `local_machine_def.yaml` entry `auxdata_repository.mdt.dtu26`.

# Operation

This section describes the necessary processor calls for operational
production of the CryTEMPO baseline-F products.

## Level-1 Pre-Processor

The call for the Level-1 PreProcessor in the case of CryoTEMPO data is:

```bash
pysiral l1preproc {l1p_settings} {processing_period} [--hemisphere {hemisphere}]
```

where

| Tag | Options |
| --- | ------------------ |
| `l1p_settings` | baseline-E NRT:`cryosat2_esa_ipf1e_cryotempo_baseline_f001_nrt_v1p0`<br>baseline-E REP : `cryosat2_esa_ipf1e_cryotempo_baseline_f001_rep_v1p0`<br>baseline-F NRT : `cryosat2_esa_ipf1f_cryotempo_baseline_f001_nrt_v1p0`<br>baseline-F REP : `cryosat2_esa_ipf1f_cryotempo_baseline_f001_rep_v1p0` |
| `processing_period` | `{yyyy}{mm}[{dd}][:{yyyy}{mm}[{dd}]`<br>Processing period that can either be a single day (`2019-04-03`), a single month (`2019-04`) or a range of days or months (two  `:`-separated definitions) |
| `{hemisphere}` | Either `nh` or `sh` (Optional: If omitted output will be generated for both hemisphere. |

> [!NOTE]
>
> - Type `pysiral l1prepoc --help` to get full documentation of the Level-1 pre-processor arguments.
> - L1P output files are described by the L1P id and a version since this release. The L1P id for pre-processed CryoSat-2 data with the CryoTEMPO settings is `esa_pds_ipf1e_ct` for ICE baseline-E and `esa_pds_ipf1f_ct` for ICE baseline-F

## Level-2 Processor - Time Periods

This version of the Level-2 processor is to be used for processing full days or months of pre-processed L1 data.

The call for the Level-1 PreProcessor in the case of CryoTEMPO data is:

```bash
pysiral l2proc esa_cryosat2_cryotempo_{theme}_{hemisphere}_{timeliness}_f001 {processing_period} --input-version {l1p_id}:{l1p_version} --source-dataset-id {source_dataset_id} -l2-output {l2_outputs}
```

where

| Tag | Options |
| --- | ------------------ |
| `theme` | Either `si` (Winter Sea Ice) or `po` (Polar Ocean) |
| `hemisphere` | Either `nh` or `sh` |
| `timeliness` | Either `nrt` or `rep` |
| `processing_period` | `{yyyy}{mm}[{dd}][:{yyyy}{mm}[{dd}]`<br>Processing period that can either be a single day (`2019-04-03`), a single month (`2019-04`) or a range of days or months (two ':'-separated definitions) |
| `l1p_id`:`l1p_version` | `esa_pds_ipf1e_ct:v1p5` for CryoSat-2 ICE L1b baseline-E<br>`esa_pds_ipf1f_ct:v1p0` for CryoSat-2 ICE L1b baseline-F |
| `source-dataset-id` | `baseline_e` for CryoSat-2 ICE L1b baseline-E reprocessed<br>`baseline_e_nrt` for CryoSat-2 ICE L1b baseline-E near real-time<br>`baseline_f` for CryoSat-2 ICE L1b baseline-F reprocessed<br>`baseline_f_nrt` for CryoSat-2 ICE L1b baseline-F near real-time<br>(Must match the tags used in `local_machine_def.yaml`) |
| `l2_outputs` | List of output files (:Warning: WSI needs both production and internal output for gridding)<br>theme=`si`: `l2i_esa_cryotempo_si_f001-internal` `l2i_esa_cryotempo_si_f001-production`<br>theme=`pi`: `l2i_esa_cryotempo_po_f001-production` (?)

> [!NOTE]
>
> - Type `pysiral l2proc --help` to get full documentation of the Level-2 processor arguments.
> - The arguments `--input-version` and `--source-dataset-id` have redundant, but the source dataset ID is used to identify the location of the l1p files, while the input version determines the sub-folders for the specific l1p version. This will be simplified in future versions of pysiral.

## Level-2 Processor - Specific Files

This version of the Level-2 processor works with a list of pre-defined files rather
than a time period with daily granularity. It will be used for processing near real-time
data with optimized latency.

> [!NOTE]
> To be completed

## Level-2 Pre-Processor

> [!NOTE]
> To be completed

## Level-3 Processor

> [!NOTE]
> To be completed
