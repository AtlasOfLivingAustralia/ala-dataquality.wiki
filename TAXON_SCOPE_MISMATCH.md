
# Description
The taxonomic hints supplied with the dataset don't match the scientific name match.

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

When a dataset is supplied to the ALA there is the option to supply taxonomic hints or cues for the dataset. For example, the dataset from Bird Life Australia might be expected to only contain occurrences from Kingdom Animalia and possibly only the Class Aves.

This issue is raised if taxonomic hints have been supplied for the datset and the matched name doesn't fall within the specified taxa.

Possible error in name matching but may just be an incidental sighting outside the usual area of interest

# Data  Custodian Recommendations

Review resource taxonomic scope and scientific name and taxonomy provided

# Code reference
[ALAOccurrenceIssue.TAXON_SCOPE_MISMATCH](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_SCOPE_MISMATCH&type=Code)

# Replaces
[resourceTaxonomicScopeMismatch](./RESOURCE_TAXONOMIC_SCOPE_MISMATCH)
