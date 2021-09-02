# Description
Where the individual count for a record is equal to or greater than 1, the occurrence status is assumed to be "Present". Where the individual count is 0, the occurrence status is assumed to be absent.

# Related fields
* dwc:occurrenceStatus

# Implications and caveats
**Severity: Warning**

May indicate field mapping error for occurrence status.

# Data custodian recommendations
Review occurrence status information, if a definitive occurrence status can be given please supply it.

# Code reference
[OccurrenceIssue.OCCURRENCE_STATUS_INFERRED_FROM_INDIVIDUAL_COUNT](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+OCCURRENCE_STATUS_INFERRED_FROM_INDIVIDUAL_COUNT&type=Code)

