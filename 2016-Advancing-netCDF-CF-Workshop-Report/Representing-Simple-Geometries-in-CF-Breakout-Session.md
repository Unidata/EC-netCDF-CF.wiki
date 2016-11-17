# Representing Simple Geometries in CF Breakout Session

## Attending

Tim Whiteaker, Bert Jagers, Dave Blodgett, Ben Koziol, Bob Simons, Ethan Davis, Mark Hedley

## Introduction

CF attempts to make netCDF files complete and self-describing datasets. However, conventions do not exist for storing the line geometry representing rivers associated with streamflow data, or polygon geometry representing watersheds associated with evapotranspiration data, for example. The goal of this effort is to foster development of CF conventions for representing simple geometries within netCDF. CF can already handle some geometry types such as points via Discrete Sampling Geometries. This work would allow sampled or modeled data to be associated with other geometry types such as lines and polygons.

## Discussion

* Raw meeting notes: [Google Doc](https://docs.google.com/document/d/1rkQY6Rk8cP3wVQm88Dw3DiG3W512RgrVFwrOLvKEZ4I/edit)

We define "simple geometries" as point, line, polygon (including holes), multipoint, multiline, or multipolygon geometries.  The basic use case is a netCDF variable that is a time series indexed by features represented as a simple geometry type. The variable's dimensions would be like: (time, polygon). 

A long discussion ensued about the polygon/polyline coordinate variable. Key points include:
* String or opaque data type (e.g., WKT, WKB) would be convenient, but is not CF-like and not friendly to Fortran.
* We could use a "trajectory"-type structure with a node dimension rather than time.
* Could experiment with cell_bounds to represent the polygon boundary as if the polygon was a cell. This works better with ragged arrays.
* In CF-1 we can create cell bounds around an existing timeseries station location. In CF-2 we should not require the lat/lon of a polygon or polyline.
* Must declare CRS of coordinate variables no matter what.

In discussing scope, we decided to start with the simple geometries listed above. As time and interest permitted, we could also consider including curves and parametric shapes such as ellipses.

## Use Cases

* Encode watershed model time series and polygons in single file. Archiving the model output and geometry is the purpose.
* Encode modeled streamflow time series for all rivers in a watershed.

## Example/Sample Datasets: CDLs

Raw data can be found on the Simple Geometries GitHub project at https://github.com/bekozi/netCDF-CF-simple-geometry/tree/master/data/use_cases. Raw data include CDL of the temporal data and GeoJSON of the spatial data.

## Next Steps

A GitHub project called netCDF-CF-simple-geometry was started at https://github.com/bekozi/netCDF-CF-simple-geometry. The project includes an initial proposal for representing simple geometry in netCDF, a Python reference implementation, and sample data via a couple of use cases. Work has continued steadily since the May workshop, and a poster about this work will be presented at the AGU 2017 Fall Meeting. Next steps include preparing the poster and the associated lightning talk, and synthesizing feedback from the CF community that was generated when the simple geometry proposal was circulated to the CF metadata mailing list.