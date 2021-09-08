# Description
The value of minimumElevation is greater than that of maximumElevation.

# Related fields
* dwc:minimumElevationInMeters
* dwc:maximumElevationInMeters

# Implications and caveats
**Severity: Warning**
* May indicate incorrect mapping when data was ingested, if the problems exists across a dataset. Otherwise, it may be a simple data entry error.

# Data custodian recommendations
Review values given for elevation.

# Code reference
[OccurrenceIssue.ELEVATION_MIN_MAX_SWAPPED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+ELEVATION_MIN_MAX_SWAPPED&type=Code)

# Replaces
[minMaxAltitudeReversed](./MIN_MAX_ALTITUDE_REVERSED)

