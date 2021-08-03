
# Description
No eventDate has been given for the occurrence.

# Required fields
* dwc:eventDate

# Implications and caveats
**Severity: Warning**

This means there is no event information for the record (year, month, day or time) and the ALA can't place the occurrence in time. 

Where an incomplete or ambiguous date has been given RECORDED_DATE_INVALID is used instead.


# Data Custodian Recommendations
Review date information and supply if known.

# Code reference
* https://github.com/gbif/pipelines/blob/2f7ea85299fe04dcbbae53cdf845f84daeb61f78/li[…]a/au/org/ala/pipelines/interpreters/ALATemporalInterpreter.java
* https://github.com/gbif/pipelines/blob/3a727f38776d49156dcdbb35ee680c51cc151908/sd[…]va/org/gbif/pipelines/core/parsers/temporal/TemporalParser.java
