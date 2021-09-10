# Description
Set if supplied depth is not given in the metric system, for example using feet instead of meters. 

# Related fields
* dwc:minimumDepthInMeters
* dwc:maximumDepthInMeters

# Implications and caveats
**Severity: Warning**

The Darwin Core standard specifies meters as the unit of measurement, values not using this measurement will be more difficult for data users to combine with other data.

# Data custodian recommendations
Review depth information. Convert to metres if using another unit of measurement.

# Code reference
[OccurrenceIssue.DEPTH_NOT_METRIC](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+DEPTH_NOT_METRIC&type=Code)

# Replaces
[depthInFeet](./DEPTH_IN_FEET)

