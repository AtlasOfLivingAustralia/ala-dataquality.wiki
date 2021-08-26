# Description
The given decimal latitude and longitude could not be reprojected to WGS84 based on the provided datum. 

# Required fields
* dwc:geodeticDatum
* dwc:decimalLatitude
* dwc:decimalLongitude

# Implications and caveats
**Severity: Warning**
May indicate the geodetic datum information supplied is incorrect.

# Data Custodian Recommendations
Review geodetic datum information provided.

# Code reference
[OccurrenceIssue.COORDINATE_REPROJECTION_FAILED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COORDINATE_REPROJECTION_FAILED&type=Code)

# Replaces
[decimalLatLongConversionFailed](./DECIMAL_LAT_LONG_CONVERSION_FAILED)
