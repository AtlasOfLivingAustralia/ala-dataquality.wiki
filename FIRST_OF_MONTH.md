# Description
The date of the occurrence is given as the first of the month.

# Related fields
* dwc:eventDate
* dwc:year
* dwc:month
* dwc:day

# Implications and caveats
**Severity: Warning**

It is perfectly reasonable that the occurrence did happen on the first of the month.
The flag may indicate the date is only known or recorded to the Month.  Will be flagged if there is no precision data.



# Data custodian recommendations
Check event date. Check if other records in the dataset from the same source have other day values.

# Code reference
[ALAOccurrenceIssue.FIRST_OF_MONTH](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+FIRST_OF_MONTH&type=Code)

# Replaces
firstOfMonth

