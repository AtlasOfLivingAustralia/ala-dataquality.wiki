# Description
If the country and/or country code are not supplied or cannot be matched to known values, a data interpretation process derives their values from the decimal coordinates through a lookup service. 

The derived country and country codes will be shown as processed values.

Lookup service used can be found here: https://github.com/gbif/geocode

# Related fields
* dwc:geodeticDatum
* dwc:verbatimCoordinates
* dwc:verbatimLatitude
* dwc:decimalLongitude
* dwc:verbatimLongitude
* dwc:decimalLatitude
* dwc:countryCode
* dwc:country

# Implications and caveats
**Severity: Warning**

# Data custodian recommendations
Review country and country code supplied.

# Code reference
[OccurrenceIssue.COUNTRY_DERIVED_FROM_COORDINATES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COUNTRY_DERIVED_FROM_COORDINATES&type=Code)

# Replaces
countryInferredByCoordinates

