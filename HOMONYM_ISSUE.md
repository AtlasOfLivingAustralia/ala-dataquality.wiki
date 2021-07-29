**Superseded June 2021 - Replaced by https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/TAXON_HOMONYM**

Name and classification supplied can't be used to choose between 2 homonyms

# Required fields

scientificName, higher taxon fields

# Implications and caveats

**Severity:** Error

Verify the the scientifc name and taxonomy provided in the context of the record event and location information, consider providing additional higher taxonomy information and/or a dataset taxonomic scope

# Data  Custodian Recommendations

Review the the scientifc name and taxonomy provided

# Code reference

https://github.com/AtlasOfLivingAustralia/biocache-store/blob/5c55b021d283026868924f4c3c88a3061ec06956/src/main/scala/au/org/ala/biocache/processor/ClassificationProcessor.scala#L266