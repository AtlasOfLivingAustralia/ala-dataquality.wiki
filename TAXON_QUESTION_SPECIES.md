# Description

The supplied scientific name has a question mark.

# Related fields

- dwc:kingdom
- dwc:phylum
- dwc:class
- dwc:order
- dwc:family
- dwc:genus
- dwc:scientificName
- dwc:scientificNameAuthorship
- dwc:genericName
- dwc:specificEpithet
- dwc:infraspecificEpithet
- dwc:taxonRank
- dwc:vernacularName

# Implications and caveats

**Severity: Error**

To the end user this indicates an uncertain identification. To a data custodian,
this should indicate that an identification qualifier has been inserted in
`scientificName`, which is not allowed in Darwin Core. Also, if the qualifier
has not also been supplied separately in the `identificationQualifier` term, it
means that queries on `identificationQualifier` will not turn up all uncertain
identifications.

# Data custodian recommendations

Remove the question mark from the `scientificName` field and supply it, together
with the part of the scientific name that comes after it, in the
`identificationQualifier` field.

# Code reference

[ALAOccurrenceIssue.TAXON_QUESTION_SPECIES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_QUESTION_SPECIES&type=Code)
