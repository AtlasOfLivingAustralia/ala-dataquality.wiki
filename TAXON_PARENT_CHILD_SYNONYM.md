
# Description
The supplied name can be matched either onto the parent species or an autonymic subspecies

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

An example of an autonym is when a botanist creates a new subdivision of a genus, for example by dividing a large genus into two or more subgenera, sections, or series, then a new subdivision of the genus at each of the new ranks will share the type of the genus and have as its epithet the name of the genus. 

If the rank of the taxon is not given for the occurrence, the ALA cannot know the correct taxonomic level to give the occurrence and this issue is raised.

May indicate a field mapping issue if taxonomic level information is available but not being processed by the ALA.

# Data Custodian Recommendations

Review scientific name and taxonomic information provided.

# Code reference
[ALAOccurrenceIssue.TAXON_PARENT_CHILD_SYNONYM](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_PARENT_CHILD_SYNONYM&type=Code)
