# Description
The supplied coordinates lie outside of the range for decimal latitude and longitude values (-90⁄90, -180⁄180). 

# Related fields
* dwc:verbatimCoordinates
* dwc:verbatimLatitude
* dwc:decimalLongitude
* dwc:verbatimLongitude
* dwc:decimalLatitude

# Implications and caveats
**Severity: Warning**
* This will flag the record as spatially invalid.
* May indicate an interpretation error or an error in formatting

# Data custodian recommendations
Review coordinates provided.

# Code reference
[OccurrenceIssue.COORDINATE_OUT_OF_RANGE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COORDINATE_OUT_OF_RANGE&type=Code)

# Replaces
[coordinatesOutOfRange](./COORDINATES_OUT_OF_RANGE)

