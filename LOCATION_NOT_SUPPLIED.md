# Description
No coordinates for location (coordinates, verbatim coordinates) supplied, or location coordinates are invalid (non-numeric or degree/minute/second coordinates, not within valid range for coordinates or valid range for swapped coordinates).

# Related fields
* dwc:decimalLatitude
* dwc:decimalLongitude
* dwc:verbatimLatitude
* dwc:verbatimLongitude
* dwc:verbatimCoordinates

# Implications and caveats
**Severity: Warning**

The ALA is unable to map this occurrence as there is no way of knowing where the organism was observed.

May indicate a series of transposition errors as no location fields are available.


# Data custodian recommendations
Review location information supplied.

# Code reference
[ALAOccurrenceIssue.LOCATION_NOT_SUPPLIED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+LOCATION_NOT_SUPPLIED&type=Code)

# Replaces
locationNotSupplied

