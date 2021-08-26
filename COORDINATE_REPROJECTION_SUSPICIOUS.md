# Description
The reprojected coordinates result in a shift of greater than 0.1 decimal degrees.

# Required fields
dwc:geodeticDatum
dwc:decimalLatitude
dwc:decimalLongitude

# Implications and caveats
**Severity: Warning**

Indicates successful coordinate reprojection according to provided datum, but which results in a datum shift larger than 0.1 decimal degrees.

# Data Custodian Recommendations
Review supplied coordinates and interpreted coordinates.

# Code reference
[OccurrenceIssue.COORDINATE_REPROJECTION_SUSPICIOUS](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COORDINATE_REPROJECTION_SUSPICIOUS&type=Code)
