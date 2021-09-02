

# Description
May indicate the date is only known or recorded to the Century.  Flag if there is no date precision data. 

# Related fields
* dwc:eventDate
* dwc:year
* dwc:month
* dwc:day

# Implications and caveats
**Severity: Warning**

In some datasets the closest estimated date for an occurrence may be the century. Where a date has been entered as the first of January and the year ends with 00 (e.g. 1800 or 1900), we check whether a date precision value (e.g. day, month, year etc.) has been given. If no date precision is supplied, the record will be flagged.


# Data custodian recommendations
Check dates and if possible supply a date precision.

# Code reference
[ALAOccurrenceIssue.FIRST_OF_CENTURY](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+FIRST_OF_CENTURY&type=Code)

# Replaces
firstOfCentury

