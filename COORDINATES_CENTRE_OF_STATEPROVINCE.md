Coordinates are the exact centre of the state or territory

# Required fields

stateProvince, coordinatePrecision, coordinateUncertaintyInMeters,decimalLatitude, decimalLongitude

# Implications and caveats

**Severity:** Error

* May indicate the use of a default value, data generalisation or coordinates generated from a location description of just the state or territory
* The values used for centre of state are quite precise and the test will not detect coordinates that are not an exact match

# Data Custodian Recommendations

Review coordinates provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala#L178