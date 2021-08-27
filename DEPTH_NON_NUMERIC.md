# Description
The values for minimum and maximum elevation are non-numeric values and cannot be interpreted. 
Required fields
* dwc:minimumDepthInMeters
* dwc:maximumDepthInMeters

# Implications and caveats
Severity: Warning
May indicate incorrect mapping when ingesting data.

# Data custodian recommendations
Review depth values. Values should be a numeric in metres.

# Code reference
[OccurrenceIssue.DEPTH_NON_NUMERIC](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+DEPTH_NON_NUMERIC&type=Code)

# Replaces
depthNonNumeric
