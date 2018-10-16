## What is pysiral?
pysiral is the **py**thon **s**ea **i**ce **r**adar **al**timetry processing library, a scientific computing software to estimate sea-ice freeboard and thickness from satellite radar altimeter data. The origin of pysiral lies in the [ESA Climate Change Initiave on Sea Ice](http://esa-cci.nersc.no/), when a software was needed to produce a consistent climate data record of sea ice thickness from different radar altimeter platforms (Envisat & CryoSat-2). Since then, the main development is part of the [sea ice radar altimetry (SIRAL) project at the Alfred Wegener Institute](https://spaces.awi.de/confluence/pages/viewpage.action?pageId=185827416) and pysiral is the production system for sea ice thickness data records: 

1. ESA Climate Change Initative (CCI)
2. Copernicus Climate Change Service
3. AWI CryoSat-2 sea ice product

The availability of pysiral as open source tool is meant to stimulate scientific collaboration and to improve the replicability of data records in the field of sea-ice remote sensing.

## Supported Radar Altimeter Platforms

Primary input data for pysiral is Level-1b (geolocated echo waveforms) of radar altimeter data. The following input data sets are currently supported: 

1. CryoSat-2 (baseline-C)
2. Envisat (SGDR v2.1)
3. ERS-1/2 (SGDR)
4. Sentinel-3A (L2 WAT)

## pysiral Documentation

[Software requirements & pysiral installation](https://github.com/shendric/pysiral/wiki/Software-Requirements)
[Supported Data Sources](https://github.com/shendric/pysiral/wiki/Supported-Data-Sources)