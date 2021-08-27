# Description
When the values for individual count and occurrence status are compared, there is a conflict.

# Required fields
* individualCount
* occurrenceStatus

These fields are not in the Darwin Core standard.

# Implications and caveats
**Severity: Warning**

Where the occurrence status is "Present", the individual count must be greater than 0.
Where the occurrence status is "Absent", the individual count must equal 0.

May indicate a field mapping error.

# Data custodian recommendations
Review information supplied for individual count and occurrence status.

# Code reference
[OccurrenceIssue.INDIVIDUAL_COUNT_CONFLICTS_WITH_OCCURRENCE_STATUS](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+INDIVIDUAL_COUNT_CONFLICTS_WITH_OCCURRENCE_STATUS&type=Code)
