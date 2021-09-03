# Description

An occurrence status value has been supplied, but it was not a recognised value.

# Related fields

- dwc:occurrenceStatus

# Implications and caveats

**Severity: Warning**

The [preferred vocabulary](https://dwc.tdwg.org/terms/#dwc:occurrenceStatus) for
occurrence status is:

- present
- absent

Different values may indicate that `occurrenceStatus` is erroneously used to
express abundance, for which other Darwin Core terms, e.g. `organismQuantity` in
combination with `organismQuantityType` or `occurrenceRemarks`, should be used.

# Data custodian recommendations

Review `occurrenceStatus` values in your data set. If the values express
abundance, rather than occurrence status, transfer them to `occurrenceRemarks`
(if they are free text) and try to match them to a relevant vocabulary, so that
they can be delivered as `organismQuantity`. Contact the
[ALA Data Team](mailto:data_management@ala.org.au) for advice, if necessary. Set
`occurrenceStatus` to 'present'.

# Code reference

[OccurrenceIssue.OCCURRENCE_STATUS_UNPARSABLE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+OCCURRENCE_STATUS_UNPARSABLE&type=Code)
