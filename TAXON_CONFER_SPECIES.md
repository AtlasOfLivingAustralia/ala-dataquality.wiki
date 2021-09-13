# Description

The provided scientific name contains words like _cf._, _cfr._, or _conf._

# Related fields

- dwc:kingdom
- dwc:phylum
- dwc:class
- dwc:order
- dwc:family
- dwc:genus
- dwc:scientificName
- dwc:scientificNameAuthorship
- genericName
- dwc:specificEpithet
- dwc:infraspecificEpithet
- dwc:taxonRank
- dwc:vernacularName

# Implications and caveats

**Severity: Warning**

To the end user this means that the identification is uncertain. 

To a data custodian this indicates that an identification qualifier has been inserted into
the scientific name, which is not allowed in Darwin Core, and, if the
identification qualifier has not also been provided in the appropriate term,
`identificationQualifier`, uncertain identifications will not be picked up when
querying on this term.

# Data custodian recommendations

Remove the identification qualifier from the `scientificNAme` field and supply
it, together with the part of the name that follows it, as
`identificationQualifier`.

# Code reference

[ALAOccurrenceIssue.TAXON_CONFER_SPECIES](https://github.com/search?q=repo%3Agbif%2Fpipelines+in%3Afile+language%3Ajava+TAXON_CONFER_SPECIES&type=Code)
