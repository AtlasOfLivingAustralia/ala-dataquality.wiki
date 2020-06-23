Latitude and longitude have been transposed accidentally (typically bad database mapping)

**Required fields**

decimalLatitude, decimalLongitude

**Implications and caveats**

May indicate incorrect coordinates, typically bad data mapping or source data error

**Data  Custodian Recommendations**

review coordinates provided

**Code reference**

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala#L782