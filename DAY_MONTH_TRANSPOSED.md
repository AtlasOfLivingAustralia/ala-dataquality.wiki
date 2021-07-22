**Deprecated - Removed June 2021.**


Supplied day and month fields appear to be transposed.

# Required fields

eventDate, day, month

# Implications and caveats

**Severity:** Error

Date may have been provided in MM/DD/YYYY format or other date fields may be swapped

# Data  Custodian Recommendations

review date information provided and field mapping

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/9160e497d1f16018f36f6e25d45efea17e88f8dc/src/main/scala/au/org/ala/biocache/processor/EventProcessor.scala#L77