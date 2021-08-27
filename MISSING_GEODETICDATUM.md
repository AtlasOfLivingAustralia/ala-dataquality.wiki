# Description
GeodeticDatum is not supplied for the coordinates. 

Recognised values include:
* WGS84
* AGD66
* GDA94

# Required fields
dwc: geodeticDatum

# Implications and caveats
**Severity: Warning**

If the geodetic datum is missing or unreadable, but coordinates are supplied, the ALA will assume the geodetic datum is WGS84.

This may mean occurrence records are not plotted accurately on the map.


# Data Custodian Recommendations
Review geodetic information and supply if possible. Review location of occurrence and where coordinates would position the occurrence using different geodetic datum information.

# Code reference