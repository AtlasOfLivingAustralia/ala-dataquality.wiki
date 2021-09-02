Name and classification supplied can't be used to choose between 2 homonyms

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

**Severity:** Warning
* Records flagged with this issue will still be viewable in the ALA but may be incorrectly assigned in the taxonomic hierarchy.
* When matching names, we first look at the scientific name supplied to see if we can find a match. Occasionally, the genus and species combination has been used in more than one kingdom, when this happens we review the higher taxonomic information to see if we can determine the kingdom for the record. 
* If no higher taxonomic information is available on the record, we look to see if any taxonomic hints have been given for the data resource. 
* Where we are still unable to determine the correct taxon, this assertion is raised.


# Data  Custodian Recommendations
Verify the the scientific name and taxonomy provided in the context of the record event and location information, consider providing additional higher taxonomy information and/or a dataset taxonomic scope.

# Code reference
[ALAOccurrenceIssue.TAXON_HOMONYM](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_HOMONYM&type=Code)

# Replaces
[homonymIssue](./HOMONYM_ISSUE)

