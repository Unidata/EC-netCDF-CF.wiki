# Satellite Swath Data Breakout Session

## Attending

* Jim Biard (NCEI)
* Jessica Hausman (JPL/PO.DAAC)
* Charlie Zender (UC Irvine)
* Shannon Leslie (NSIDC)
* Dave Santek (UWisc)
* Aleksandar Jelenak (The HDF Group)
* Steve Hankin
* Dave Hassel (UK)
* Kent Yang (The HDF Group)
* Maarten Sneep (KNMI)
* Kelsey Druken (ANU/NCI)

## Introduction

Aleksandar Jelenak opened the session with an overview of the current situation ([Google Slides](https://docs.google.com/presentation/d/1wTRyJ7tj1konwy-bVev79bOA-UTkjCWsTp2GGIbvGmQ/edit)). Although satellite swath data had been available in netCDF files for years, claiming various levels of CF convention compliance, there is no standard CF encoding for such data. Even the CF satellite mailing list took up discussing this issue several times in the past but with no definitive conclusion.

## Discussion

Key issues raised during the session:
* Consider swath-like data collected by instruments aboard airplanes and unmanned aerial systems (UAS) as well.
* Swath data collected by all types of instruments should be considered: optical, microwave, multiband, hyperspectral, imager, sounder, conical scanner, etc.
* Method of swath data collection can but not necessarily must influence how that data is stored and organized in files.
* There are two major categories of swath data: radiometric (a.k.a. Level 1) and geophysical (Level 2).
* Extend the CF's global attribute `featureType` with new values for swath data. It would also be better if this attribute can be assigned to variables.
* Should swath data coordinates require proper coordinate reference system (CRS) specification? This may make them as useful for GIS software as GeoTIFF.
* Support reduced (sampled) coordinates? This will require interpolation to full resolution for each field-of-view (FOV).
* Support non-linear scaling? Polynomial formulas for computing wavelengths?
* Enforce using a single variable in the file for radiance data, or allow splitting by channels, or group of channels? Perhaps the decision to split should be dependent on other constraints, i.e. file size.
t))

## Use Cases

Use cases will be collected as examples in the netCDF's CDL syntax.

## Example/Sample Datasets: CDLs

Submitted example swath data files can be found at https://github.com/diwg/diwg.

## Next Steps

The draft proposal will be finished by the end of 2016 and offered for community review afterwards. The final version should be ready in the third quarter of the 2017.