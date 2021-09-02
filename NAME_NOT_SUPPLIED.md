# Description
No values were given for either scientific name or vernacular name.

# Related fields
* dwc:kingdom
* dwc:phylum
* dwc:class
* dwc:order
* dwc:family
* dwc:genus
* dwc:scientificName
* dwc:scientificNameAuthorship
* genericName
* dwc:specificEpithet
* dwc:infraspecificEpithet
* dwc:taxonRank
* dwc:vernacularName

# Implications and caveats
**Severity: Warning**

The occurrence may still be able to be processed based on other taxonomic information supplied, but a scientific name is usually required to match into the taxonomic backbone. A vernacular name may also be used where the scientific name is not known, but vernacular names are more likely to be matched to multiple taxonomic concepts.

Not having either a scientific name or a vernacular name may also indicate a field mapping error.

# Data custodian recommendations
Review name information supplied, if a scientific name is available for an occurrence, please supply it.

# Code reference
[ALAOccurrenceIssue.NAME_NOT_SUPPLIED](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+NAME_NOT_SUPPLIED&type=Code)

# Replaces
nameNotSupplied

