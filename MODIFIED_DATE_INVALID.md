# Description
A date has been given for dc:modified, but it is only a partial date or otherwise invalid. 

# Related fields
* dcterms:modified

# Implications and caveats
**Severity: Warning**

Examples of invalid dates are:
* day values higher than the number of days in the month
* zero month
* unexpected characters in the date

May indicate a date formatting or transposition error.

# Data custodian recommendations
Review date modified format and values.

# Code reference
[OccurrenceIssue.MODIFIED_DATE_INVALID](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+MODIFIED_DATE_INVALID&type=Code)

