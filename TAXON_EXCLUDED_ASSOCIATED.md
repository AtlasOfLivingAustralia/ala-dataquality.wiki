# Description

The record has been identified to a taxon that is excluded from Australia
(see [TAXON_EXCLUDED](./TAXON_EXCLUDED) assertion), but could be matched to a
taxon in ALA, because of information in the name authorities used by ALA.

Example: The [Australian Faunal Directory (AFD)](https://biodiversity.org.au/afd),
gives _Apogon notatus_ as excluded from Australia, but associates it with
[_Ostorhinchus jenkinsi_](https://biodiversity.org.au/afd/taxa/Ostorhinchus_jenkinsi),
meaning that earlier reports from Australia have been found to be _Ostorhinchus
jenkinsii_ (see [BIE entry for _Ostorhinchus jenkinsi_](https://bie.ala.org.au/species/urn:lsid:biodiversity.org.au:afd.taxon:87a4a3cd-db9c-4797-ae27-d64de90d11e3#names)).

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
identification is most likely inaccurate, but the matched name might still be
correct.

# Data custodian recommendations

Check if the coordinates of the record fall within the known distribution of the
matched taxon. If there is a voucher specimen or image associated with the
record, update the identification.

# Code reference

[ALAOccurrenceIssue.TAXON_EXCLUDED_ASSOCIATED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_EXCLUDED_ASSOCIATED&type=Code)
