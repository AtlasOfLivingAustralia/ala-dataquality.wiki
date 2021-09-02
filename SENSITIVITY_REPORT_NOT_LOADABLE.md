# Description
The sensitivity rules for the record taxon and location were not able to be loaded.

# Related fields
* dwc:scientificName
* dwc:taxonConceptID
* dwc:decimalLatitude
* dwc:decimalLongitude
* dwc:eventDate

# Implications and caveats
**Severity: Warning**

This could be because the sensitive data service was not available at the time the record was ingested.

Sensitivity information may not be able to be interpreted for the record. This may mean the record is not obscured correctly.


# Data custodian recommendations
Review species sensitivity to ensure the record has been correctly obscured. Please contact the ALA data team, support@ala.org.au, if any problems are found.

# Code reference
[ALAOccurrenceIssue.SENSITIVITY_REPORT_NOT_LOADABLE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+SENSITIVITY_REPORT_NOT_LOADABLE&type=Code)

