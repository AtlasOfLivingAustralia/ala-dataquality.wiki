**Superseded - replaced by https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/COORDINATE_OUT_OF_RANGE**

Latitude >90 or <-90 and Longitude >180 or <-180

# Required fields

decimalLatitude, decimalLongitude

# Implications and caveats

**Severity:** Error

Coordinate values are incorrect, may be data entry error, incorrect data mapping or data transposition error

# Data Custodian Recommendations

review coordinates provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala#L782