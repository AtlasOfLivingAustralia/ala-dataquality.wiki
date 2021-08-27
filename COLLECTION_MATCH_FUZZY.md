# Description
A match was found for the collection, but it was matched fuzzily, and so can't be considered a exact match. 

# Required fields
* dwc:collectionCode
* dwc:collectionID

# Implications and caveats
**Severity: Warning**

A common case for this issue is when the name is used instead of the code or the identifier. 

# Data custodian recommendations
To avoid fuzzy matches, data providers should use identifiers in addition to collection names.

# Code reference
[OccurrenceIssue.COLLECTION_MATCH_FUZZY](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COLLECTION_MATCH_FUZZY&type=Code)
