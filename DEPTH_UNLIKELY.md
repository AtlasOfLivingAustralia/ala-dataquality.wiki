# Description
The values for minimum and maximum depth are negative or greater than 11000 m (which is the depth of the Mariana Trench in meters). 

# Related fields
* dwc:minimumDepthInMeters
* dwc:maximumDepthInMeters

# Implications and caveats
**Severity: Warning**
* May indicate incorrect mapping when ingesting data (eg: the original data used a negative elevation value to indicate depth).


# Data custodian recommendations
Review supplied depth information.

# Code reference
[OccurrenceIssue.DEPTH_UNLIKELY](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+DEPTH_UNLIKELY&type=Code)

# Replaces
depthOutOfRange

