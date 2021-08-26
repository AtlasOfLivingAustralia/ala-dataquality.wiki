# Description
The collection matched to this record, doesn't belong to the institution matched to this record.

# Required fields
* dwc:collectionCode
* dwc:collectionId
* dwc:institutionCode
* dwc:institutionId

# Implications and caveats
**Severity: Warning**

May indicate a field mapping error.

Where a collection cannot be matched to the institution owning the collection, usage of the records will not be attributed to the institution.


# Data Custodian Recommendations
Review collection and institution information supplied.

# Code reference
[OccurrenceIssue.INSTITUTION_COLLECTION_MISMATCH](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+INSTITUTION_COLLECTION_MISMATCH&type=Code)
