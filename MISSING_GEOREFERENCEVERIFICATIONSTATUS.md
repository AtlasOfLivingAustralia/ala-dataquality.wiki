

# Description
The georeference verification status was not supplied with the record.

# Related fields
* dwc:georeferencedBy
* dwc:georeferencedDate
* dwc:georeferenceRemarks
* dwc:georeferenceProtocol
* dwc:georeferenceSources
* dwc:georeferenceVerificationStatus
* dwc:geodeticDatum

# Implications and caveats
**Severity: Warning**

The georeference verification status is a categorical description of the extent to which the georeference has been verified to represent the best possible spatial description for the Location of the Occurrence. Values in the controlled vocabulary include "unable to georeference", "requires verification" and "verified by contributor".

Darwin core suggests using a controlled vocabulary, see https://dwc.tdwg.org/terms/#dwc:georeferenceVerificationStatus

# Data custodian recommendations
If a georeference verification status is known or a statement can be made about it, please supply a value.

# Code reference
[ALAOccurrenceIssue.MISSING_GEOREFERENCEVERIFICATIONSTATUS](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+MISSING_GEOREFERENCEVERIFICATIONSTATUS&type=Code)

# Replaces
missingGeoreferenceVerificationStatus

