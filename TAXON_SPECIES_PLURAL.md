
# Description
The supplied name contains a species plural marker and cannot be accurately matched onto a single species.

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

The species plural marker spp. is commonly used to indicate that there's either more than one specimen, or more than one species, in an occurrence. 

Preferred usage would be to match the occurrence record to a higher level taxon where a direct match can be made (e.g. Genus) and give an individual count value for the number of specimens.


# Data Custodian Recommendations
Review taxonomy to see if a higher level match can be made.


# Code reference
[ALAOccurrenceIssue.TAXON_SPECIES_PLURAL](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_SPECIES_PLURAL&type=Code)
