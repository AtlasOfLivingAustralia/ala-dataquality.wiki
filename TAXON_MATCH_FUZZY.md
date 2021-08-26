

# Description
 Matching to the taxonomic backbone can only be done using a fuzzy, non-exact match.  

# Required fields
* dwc:kingdom
* dwc:phylum
* dwc:class
* dwc:order
* dwc:family
* dwc:subfamily
* dwc:genus
* dwc:subgenus
* dwc:specificEpithet
* dwc:scientificNameAuthorship
* dwc:scientificName
* dwc:infraspecificEpithet
* dwc:infragenericEpithet
* dwc:genericName


# Implications and caveats
**Severity: Warning**

The taxon match is based on similarity to words in the scientific name, but is not a direct match.

May indicate the record is not correctly matched.

# Data Custodian Recommendations
Review match to see if correct.


# Code reference
[OccurrenceIssue.TAXON_MATCH_FUZZY](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_MATCH_FUZZY&type=Code)
