# Description
If the country and country code are not supplied or cannot be matched to known values, data interpretation derives their content from the decimal coordinates through a lookup service. 

Lookup service used can be found here: https://github.com/gbif/geocode

# Required fields
* dwc:countryCode
* dwc:country
* dwc:decimalLatitude
* dwc:decimalLongitude

# Implications and caveats
**Severity: Warning**

# Data Custodian Recommendations
Review country and country code supplied.

# Code reference
[OccurrenceIssue.COUNTRY_DERIVED_FROM_COORDINATES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COUNTRY_DERIVED_FROM_COORDINATES&type=Code)

# Replaces
[countryInferredByCoordinates](./COUNTRY_INFERRED_FROM_COORDINATES)
