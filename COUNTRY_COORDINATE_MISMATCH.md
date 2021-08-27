# Description
The interpreted occurrence coordinates fall outside of the indicated country. 

# Required fields
* dwc:countryCode
* dwc:country
* dwc:decimalLatitude
* dwc:decimalLongitude

# Implications and caveats
**Severity: Warning**
•	May indicate country information given is an unrecognised name or abbreviation, or country code is incorrect
•	Some occurrences in coastal habitats may incorrectly be flagged due to the imprecision of the spatial layer used to determine area of country

# Data custodian recommendations
Check country name, country code and coordinates supplied.

# Code reference
[OccurrenceIssue.COUNTRY_COORDINATE_MISMATCH](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COUNTRY_COORDINATE_MISMATCH&type=Code)

# Replaces
countryCoordinateMismatch
