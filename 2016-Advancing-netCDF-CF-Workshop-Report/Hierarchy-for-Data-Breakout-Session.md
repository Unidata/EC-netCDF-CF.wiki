# Hierarchy for Data Breakout Session

## Attending

## Introduction

Charlie Zender ([Google Slides](https://docs.google.com/presentation/d/1R-veHVy-E4xKONM01UuZzRgBobtdLmzCgi4POoAxE6E/edit))

Charlie et al (NASA HDF WG recomendation, [PDF](https://drive.google.com/a/ucar.edu/file/d/0B8ToesNw4HoDbE91aUdfTExxd1E/view))

Jim Baird's [Group Graph Diagram](https://docs.google.com/drawings/d/1TU91KADVKdrYiBUWBvhOEQlZCj_98fGxeDtLHpCBhhQ/edit)

## Discussion

* Raw meeting notes: [Google Doc](https://docs.google.com/document/d/1XgExeacWsGrrJjjv_ON0JFT51vVnto4EaBggKoT4u4I/edit)

The discussion on Group Hierarchies in CF2 included the history of
viewpoints on extended CDM features in CF, necessary features of
group hierarchies, and use-cases. Participants favored keeping 
hierarchy features in CF2, at least initially, as simple as possible
so as not to be too onerous for software development. How best to
represent paths in a hierarchical datasets led to discussion of the
relative merits of full versus relative paths. Additional software
features (such as HDF5 object references) that might facilitate this
were also discussed. Both the Group Hierarchies and DSG working groups
agreed that time-height (or depth) trajectories of multiple sensors,
such as those embodied in ARGO float datasets, form an appropriate
use-case for further exploration of these concepts. These working
groups are collaborating on a series of successively more complex
ARGO-float-like datasets to show the merits and pitfalls of three
potential storage organizations: flat netCDF3 structures, netCDF4
groups, and/or new CF feature types. Their progress can be tracked
at http://github.com/diwg/cf2.

## Use Cases

## Example/Sample Datasets: CDLs

## Next Steps
