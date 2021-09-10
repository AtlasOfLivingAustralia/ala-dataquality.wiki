The scientific name was not provided, or does not match any of the names lists used by the ALA. 

For a full explanation of the ALA name matching process see https://github.com/AtlasOfLivingAustralia/ala-name-matching

# Related fields
* dwc:family
* dwc:specificEpithet
* dwc:phylum
* dwc:order
* dwc:scientificNameAuthorship
* genericName
* dwc:kingdom
* dwc:genus
* dwc:class
* dwc:infraspecificEpithet
* dwc:scientificName

# Implications and caveats
**Severity:** Warning

* Matching to the taxonomic backbone cannot be done because there was no information provided, no match to the information provided, or several matches with too little information to keep them apart (potentially homonyms).
* Records without a taxonomic match are unable to be placed in the ALA taxonomic hierarchy. They will only appear in searches that cover the entire database, or searches looking for records with this issue.
* May indicate an incorrect scientific name or a scientific name not used in Australia.
* The names lists used by the ALA are targeted to the Australian jurisdiction and may not be completely up to date with current taxonomic research and publication

# Data custodian recommendations
Review scientific name provided and source names lists for currency. If the record can't be matched at a species level, consider matching to a higher taxon.

# Code reference
[OccurrenceIssue.TAXON_MATCH_NONE](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_MATCH_NONE&type=Code)

# Replaces
[nameNotRecognised](./NAME_NOT_RECOGNISED)

