# Description
The values for minimum and maximum elevation appear to the swapped. 

Required fields
* dwc:minimumElevationInMeters
* dwc:maximumElevationInMeters

# Implications and caveats
**Severity: Warning**
* May indicate incorrect mapping when ingesting data.

# Data custodian recommendations
Review values given for elevation.

# Code reference
[OccurrenceIssue.ELEVATION_MIN_MAX_SWAPPED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+ELEVATION_MIN_MAX_SWAPPED&type=Code)

# Replaces
[minMaxAltitudeReversed](./MIN_MAX_ALTITUDE_REVERSED)
