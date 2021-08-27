# Description
If no value is supplied for the continent or if the values cannot be matched against a known vocabulary, data interpretation derives the continent from the decimal coordinates. 

# Required fields
* dwc:continent
* dwc:decimalLatitude
* dwc:decimal Longitude

# Implications and caveats
**Severity: Warning**
* May indicate there is no continent information supplied, or it is incorrectly formatted.

# Data custodian recommendations
Review continent information.

# Code reference
[OccurrenceIssue.CONTINENT_DERIVED_FROM_COORDINATES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+CONTINENT_DERIVED_FROM_COORDINATES&type=Code)
