
# Description
The supplied latitude value places the coordinates outside of the indicated country. Negating the latitude value would result in a country match.

# Required fields
dwc:decimalLatitude
dwc:country
dwc:countryCode

# Implications and caveats
**Severity: Warning**

May indicate a transcription or typographic error when entering coordinates.


# Data Custodian Recommendations
Review latitude coordinate supplied.

# Code reference
[OccurrenceIssue.PRESUMED_NEGATED_LATITUDE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+PRESUMED_NEGATED_LATITUDE&type=Code)

# Replaces
[negatedLatitude](./NEGATED_LATITUDE)
