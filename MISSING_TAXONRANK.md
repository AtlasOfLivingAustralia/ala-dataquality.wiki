

# Description
A taxonomic rank was not supplied with the record.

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

The taxonomic rank of the most specific name in the scientific name.

Examples of taxonRank include species, genus, varietas, family. 

The ALA uses taxonRank to inform where in the taxonomic hierarchy to attempt to match the name supplied to a name in the taxonomic backbone. If the taxon rank is not present, it can sometimes be deduced from the form of the supplied scientific name. Supplying a taxon rank makes name matching more reliable.

# Data custodian recommendations
If the taxonomic rank is known, please supply it.

# Code reference
[ALAOccurrenceIssue.MISSING_TAXONRANK](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+MISSING_TAXONRANK&type=Code)

# Replaces
missingTaxonRank

