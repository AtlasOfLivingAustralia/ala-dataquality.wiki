# Description
Coordinates seem to be swapped when testing against the interpreted country. 
# Related fields
* dwc:decimalLatitude
* dwc:verbatimLatitude
* dwc:verbatimCoordinates
* dwc:decimalLongitude
* dwc:verbatimLongitude

# Implications and caveats
**Severity: Warning**

* May indicate incorrect coordinates
* Typically occurs with bad data mapping or source data error

# Data custodian recommendations
Review coordinates provided.

# Code reference
[OccurrenceIssue.PRESUMED_SWAPPED_COORDINATE](https://github.com/search?q=repo%3Agbif%2Fpipelines%20PRESUMED_SWAPPED_COORDINATE&type=code)

# Replaces
[invertedCoordinates](./INVERTED_COORDINATES)

