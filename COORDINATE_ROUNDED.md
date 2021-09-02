# Description
In the data interpretation the original coordinates are rounded to 6 decimals (~1m precision). 

# Related fields
* dwc:verbatimCoordinates
* dwc:verbatimLatitude
* dwc:decimalLongitude
* dwc:verbatimLongitude
* dwc:decimalLatitude

# Implications and caveats
**Severity: Comment**
* Higher levels of coordinate precision are generally not valuable for biodiversity occurrence records. Rounding to 6 decimal places simplifies some processing.
* This article helps to explain the areas given for different levels of coordinate precision: https://www.explainxkcd.com/wiki/index.php/2170:_Coordinate_Precision

# Data custodian recommendations

# Code reference
[OccurrenceIssue.COORDINATE_ROUNDED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+COORDINATE_ROUNDED&type=Code)

