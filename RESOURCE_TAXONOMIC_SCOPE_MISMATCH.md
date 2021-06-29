**Superseded - replaced by https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/TAXON_SCOPE_MISMATCH**

The scientific name provided in the record does not match the expected taxonomic scope of the resource e.g. Mammal records attributed to bird watch group

# Required fields

scientificName, other taxon fields, taxonomic hints from collectory record

# Implications and caveats

**Severity:** Warning

Possible error in name matching but may just be an incidental sighting outside the usual area of interest

# Data  Custodian Recommendations

review resource taxonomic scope and scientific name and taxonomy provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/5c55b021d283026868924f4c3c88a3061ec06956/src/main/scala/au/org/ala/biocache/processor/ClassificationProcessor.scala#L191