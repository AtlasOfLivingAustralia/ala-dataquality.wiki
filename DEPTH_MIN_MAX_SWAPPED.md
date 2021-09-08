# Description
The value for minimumDepthInMeters is greater than maximumDepthInMeters. 

Related fields
* dwc:minimumDepthInMeters
* dwc:maximumDepthInMeters

# Implications and caveats
**Severity: Warning**
* May indicate incorrect mapping when ingesting data, if this issue is present for the full dataset. For individual records it may be a simple data entry error.

# Data custodian recommendations
Review values given for depth.

# Code reference
[OccurrenceIssue.DEPTH_MIN_MAX_SWAPPED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+DEPTH_MIN_MAX_SWAPPED&type=Code)

# Replaces
[minMaxDepthReversed](./MIN_MAX_DEPTH_REVERSED)

