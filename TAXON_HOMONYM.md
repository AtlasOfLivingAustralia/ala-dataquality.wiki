# Description

The provided name matches more than one name in the ALA taxonomy and
insufficient additional taxonomic data was supplied to make an unambiguous
match.

# Related fields

- dwc:kingdom
- dwc:phylum
- dwc:class
- dwc:order
- dwc:family
- dwc:genus
- dwc:scientificName
- dwc:scientificNameAuthorship
- genericName
- dwc:specificEpithet
- dwc:infraspecificEpithet
- dwc:taxonRank
- dwc:vernacularName

# Implications and caveats

**Severity: Warning**

The taxonomic name might be matched incorrectly.

# Data Custodian Recommendations

Provide more higher classification terms, especially kingdom. If the homonyms
are in the same kingdom, make sure you are not delivering a later homonym.

# Code reference

[ALAOccurrenceIssue.TAXON_HOMONYM](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_HOMONYM&type=Code)

# Replaces

[homonymIssue](./HOMONYM_ISSUE)
