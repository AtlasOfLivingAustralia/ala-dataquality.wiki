**Superseded - replaced by https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/PRESUMED_SWAPPED_COORDINATES**

Latitude and longitude have been transposed

# Required fields

decimalLatitude, decimalLongitude

# Implications and caveats

**Severity:** Warning

* May indicate incorrect coordinates
* Typically occurs with bad data mapping or source data error

# Data  Custodian Recommendations

review coordinates provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala#L782