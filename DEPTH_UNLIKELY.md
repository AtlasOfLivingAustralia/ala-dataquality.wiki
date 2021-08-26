# Description
The values for minimum and maximum depth are negative or higher than 11000 (Mariana Trench depth in meters). 

# Required fields
* dwc:minimumDepthInMeters
* dwc:maximumDepthInMeters

# Implications and caveats
**Severity: Warning**
* May indicate incorrect mapping when ingesting data.


# Data Custodian Recommendations
Review supplied depth information.

# Code reference
[OccurrenceIssue.DEPTH_UNLIKELY](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+DEPTH_UNLIKELY&type=Code)

# Replaces
depthOutOfRange
