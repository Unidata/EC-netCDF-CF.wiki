# Plenary Sessions

Raw notes from Workshop
([Google Doc](https://docs.google.com/document/d/1e5pfVInYoaF5PGQrAqPuIoj8yzyeWXNVDOkKWPbN6t8/edit))

## Background, Overview, and Expectations

The overview presentation ([Google Slide](https://docs.google.com/presentation/d/12XPp25j3OEx4bz1I6YgTMSxfN8JWo57Zwni-w8jolEM/edit))
covered some history and the current status of netCDF and CF, the goals
and planned outcomes of the EarthCube funded "Advancing netCDF-CF" project,
and the process that governs the CF convention. The structure, expectations,
and goals of the workshop itself were also described.

As further input for discussion, the set of CF General Principles as laid
out in the CF Governance Whitepaper [CF Gov Doc](Plenary-sessions.md#CF-Gov-Doc)
were also presented:
                                                                  
1. Data should be self-describing.
   * No external tables are needed to interpret
     the file. For instance, CF encodings do not depend upon numeric codes
     (by contrast with GRIB).
2. Conventions are developed only for known issues.
   * Features are added as required. Do not try to foresee the future.
3. CF should be easy to use.
   * Both for data-writers and users of data.
4. CF should be human readable as well as easily utilized by programs.
   * Both the metadata itself and the semantic meaning encoded through the
     metadata 
5. Redundancy should be minimised as much as possible
   * To reduce the chance of errors of inconsistency when writing data. 

## Discussion of Planned and Possible Draft CF Extensions

To ensure that everyone understood the planned and possible CF extensions
enough to decide on which breakout sessions to attend, a more detailed
introduction to each of the CF extensions planned by the EC netCDF-CF
project and several that have long been a topic of discussion within the
CF community.
 
Discussion started with how features of the netCDF enhanced
data model might be used to simplify representations of existing data/feature
types and add support for more complex data structures. It was agreed that
any use of enhanced data model features should be guided by concrete use
cases.

Further discussion covered a number of the planned and possible CF extensions
As well as a number of topics of broad interest.

### Satellite Data

Various aspects of representing satellite data were discussed. Including
satellite specific projections, swath data structures, and vector rather
than scalar scale/offset attributes.

### Radar (CF-Radial) Data

The current status of CF-Radial and some planned changes were mentioned.
Also mentioned were a number of other radar groups already using netCDF
and opportunities to standardize and harmonize the related conventions.

### Recommendation for limits on variable, attribute, and group names

NetCDF allows almost any Unicode character in variable, attribute, and group
names. The only explicit netCDF restrictions for these names are spaces
at the end of names and the slash ("/") is not allowed in a name. CF 1.6
limits names to the regular expression ‘[a-zA-Z][a-zA-Z0-9_]*’ (system/library
attributes can start with an underscore ("_"), e.g. "_FillValue").

Maarten Sneep proposed CF 2.0 limit names of groups, variables, and attributes
to the same regular expression used in CF 1.6, i.e., ‘[a-zA-Z][a-zA-Z0-9_]*’. 

Note: This does not limit the use of Unicode for the contents of String
variables and attributes in any way.

### Possible Differences between netCDF-4 VLEN and HDF5 VLEN

### Represent Hierarchical Metadata in netCDF, e.g. ISO 19115

### Other CF Extension Discussion Topics

* Representing the Uncertainty of Data
* Retrieval and fit quality parameters (chi^2, covariance matrices, …)
* CF Data Model
* CF Process Needs to be Use Case Driven
  * Steve Hankin: The role of technology is to allow for complexity, the
    role of standards is to  limit complexity and constrain what can be
    done.

## Discussion of CF Governance, Process, and Collaborations

CF process has traditionally been slow and considered. While a well considered
convention is a plus, the slow pace can be disheartening. Part of the reason
for the slow speed is that CF is developed almost exclusively by community
volunteer efforts. Another reason is that the process for change and evolution
is not streamlined. 

CF's requirement that no development start for a particular capability until
a strong community need presents itself means that time is not wasted on
unneeded capabilities. On the other hand, it can lead to a less consistent
result.
                                           
Funding and the sustaining of CF
                                           
Reference implementations:

* C, Python, Java
* Both for writing and for reading/using CF compliant data        
                                    
Can CF Process take advantage of GitHub community development infrastructure?
 
Compliance testing
                                    
How differentiate CF 1.x and CF 2.x                                    

A number of questions came up during this discussion:

* What is the scope of CF?
  * How does CF allow for non-CF conventions?
  * When, if ever, should it incorporate non-CF conventions?
  * Should CF be modular and allow for profiles (like OGC) outside of a
    core convention? (Optional means not as interoperable.)
* How should CF collaborate with OGC and other standards and community
  groups (RDA, ESIP, etc.)?
  * OGC netCDF SWG, OGC Coverages DWG, OGC CRS DWG, OGC Temporal DWG, and
    OGC MetOcean DWG
  * OGC Standards Incubator, OGC Interoperability Experiments, and OGC Testbeds

## Reports from Breakout Sessions

## Next Steps

