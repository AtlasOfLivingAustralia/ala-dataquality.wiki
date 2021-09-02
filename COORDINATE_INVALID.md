# Short description
The supplied coordinates cannot be interpreted.

# Description
 A coordinate value is given in some form, but we are unable to interpret it. Possible reasons include coordinates that fall out of range (larger/lower than 90/-90 or 180/-180, depending) or text values that cannot be interpreted. 

# Related fields
* dwc:verbatimCoordinates
* dwc:verbatimLatitude
* dwc:decimalLongitude
* dwc:verbatimLongitude
* dwc:decimalLatitude

# Implications and Caveats
**Severity: Warning**
This will flag the record as spatially invalid.
* May indicate a transposition error where the coordinates information has not been loaded correctly and another field has been used to populate the coordinates
* May indicate the coordinates are expressed in a format that cannot be parsed by the ingest process

# Data custodian recommendations
Review coordinates provided. Review format for coordinates.

# Code reference
[OccurrenceIssue.COORDINATE_INVALID](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COORDINATE_INVALID&type=Code)

