# Description
The record was georeferenced after the date of the occurrence.

# Related fields
* dwc:eventDate
* dwc:year
* dwc:month
* dwc:day

# Implications and caveats
**Severity: Warning**

The georeference date is used as an indication of the accuracy of coordinates provided, with the earlier the date the more likely there may be some error. Earlier dates (or a georeference date that differs from the occurrence date) indicate georeferencing was more likely to be done manually based on map readings rather than using spatial positioning tools.


# Data custodian recommendations
Review any other location information supplied for the record. Ensure to include Coordinate uncertainty in metres if possible or known. 

# Code reference
[ALAOccurrenceIssue.GEOREFERENCE_POST_OCCURRENCE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+GEOREFERENCE_POST_OCCURRENCE&type=Code)

# Replaces
georefPostDate

