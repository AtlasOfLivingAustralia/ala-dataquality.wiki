

# Description
The supplied longitude value places the coordinates outside of the indicated country. Either adding the negative to the longitude value, or removing it, would result in a country match.

# Related fields
* dwc:verbatimCoordinates
* dwc:verbatimLatitude
* dwc:decimalLongitude
* dwc:verbatimLongitude
* dwc:decimalLatitude

# Implications and caveats
**Severity: Warning**

May indicate a transcription or typographic error when entering coordinates.


# Data custodian recommendations
Review longitude coordinate supplied.

# Code reference
[OccurrenceIssue.PRESUMED_NEGATED_LONGITUDE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+PRESUMED_NEGATED_LONGITUDE&type=Code)

# Replaces
[negatedLongitude](./NEGATED_LONGITUDE)

