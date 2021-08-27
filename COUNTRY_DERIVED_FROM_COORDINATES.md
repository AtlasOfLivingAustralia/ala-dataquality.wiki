# Description
If the country and/or country code are not supplied or cannot be matched to known values, a data interpretation process derives their values from the decimal coordinates through a lookup service. 

The derived country and country codes will be shown as processed values.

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

# Replaces
https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/COUNTRY_INFERRED_FROM_COORDINATES
