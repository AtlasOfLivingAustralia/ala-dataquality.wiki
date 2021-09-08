# Description
If the country and/or country code are not supplied or cannot be matched to known values, a data interpretation process derives their values from the decimal coordinates through a lookup service. 

The derived country will be shown as processed values.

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

Some marine records may need to be supplied without a country or country code supplied. This assertion may then get raised in error.

# Data custodian recommendations
Review country and country code supplied.


# Code reference
[OccurrenceIssue.COUNTRY_DERIVED_FROM_COORDINATES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COUNTRY_DERIVED_FROM_COORDINATES&type=Code)

The country is changed to the alternative country name matched as listed in https://github.com/gbif/pipelines/blob/dev/sdks/core/src/main/resources/confused-country-pairs.txt where "add_issue=true".

# Replaces
countryInferredByCoordinates

