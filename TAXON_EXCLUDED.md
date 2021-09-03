# Description

The supplied taxonomic name on the record has been matched to the name of a
taxon that is not known to occur in Australia and of which all earlier reports
from Australia have been found to be mistaken, according to the name authorities
used by ALA.

# Related fields

- dwc:kingdom
- dwc:phylum
- dwc:class
- dwc:order
- dwc:family
- dwc:genus
- dwc:scientificName
- dwc:scientificNameAuthorship
- dwc:genericName
- dwc:specificEpithet
- dwc:infraspecificEpithet
- dwc:taxonRank
- dwc:vernacularName

# Implications and caveats

**Severity: Warning**

This assertion is only relevant for records of observations that have been made,
or specimens that have been collected, in Australia. It indicates that the
taxonomic identification behind the record is most likely incorrect. Often this
is due to a lack of currency of the identification, rather than
misidentification.

# Data custodian recommendations

Check location and taxonomic data for transcription errors. If there is a any
form of evidence for the observation, such as a voucher specimen or an image,
verify the identification.

# Code reference

[ALAOccurrenceIssue.TAXON_EXCLUDED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_EXCLUDED&type=Code)
