Coordinates are the exact centre of the country

# Required fields

country, coordinatePrecision, CoordinateUncertaintyInMeters, decimalLatitude, decimalLongitude

# Implications and caveats

**Severity:** Error

* May indicate the use of a default value, data  generalisation or coordinates generated from a location description of the country
* The values used for centre of country are quite precise and the test will not detect coordinates that are not an exact match

# Data  Custodian Recommendations

Review coordinates provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala#L185