
# Description
The supplied latitude value places the coordinates outside of the indicated country. Either adding the negative to the latitude value, or removing it,  would result in a country match.

# Related fields
* dwc:decimalLatitude
* dwc:verbatimLatitude
* dwc:verbatimCoordinates
* dwc:decimalLongitude
* dwc:verbatimLongitude

# Implications and caveats
**Severity: Warning**

May indicate a transcription or typographic error when entering coordinates.


# Data custodian recommendations
Review latitude coordinate supplied.

# Code reference
[OccurrenceIssue.PRESUMED_NEGATED_LATITUDE](https://github.com/search?q=repo%3Agbif%2Fpipelines%20PRESUMED_NEGATED_LATITUDE&type=code)

# Replaces
[negatedLatitude](./NEGATED_LATITUDE)

