# Description
The Footprint Spatial Reference System given could not be interpreted. It may not have been given or the information provided cannot be understood by the ALA.

# Required fields
* dwc:footprintSRS

# Implications and caveats
**Severity: Warning**

FootprintSRS is used to supply a Well-Known Text (WKT) representation of the Spatial Reference System (SRS) for the footprintWKT of the Location. Do not use this term to describe the SRS of the decimalLatitude and decimalLongitude, even if it is the same as for the footprintWKT - use the geodeticDatum instead.

A spatial reference system (SRS) or coordinate reference system (CRS) is a coordinate-based local, regional or global system used to locate geographical entities. A SRS commonly defines a specific map projection, as well as transformations between different SRS.

Without this information the ALA is unable to confirm how the location footprint supplied should be interpreted.


# Data Custodian Recommendations
Review spatial system used to define location information supplied.

# Code reference
