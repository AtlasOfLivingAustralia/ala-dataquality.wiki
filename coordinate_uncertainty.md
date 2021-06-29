**Superseded - replaced by https://github.com/AtlasOfLivingAustralia/ala-dataquality/wiki/coordinate_uncertainty_in_metres**

# Short description
A radius in metres defining the smallest circle the location could occur within

# Description
The horizontal distance (in meters) from the given decimalLatitude and decimalLongitude describing the smallest circle containing the whole of the Location. Leave the value empty if the uncertainty is unknown, cannot be estimated, or is not applicable (because there are no coordinates). Zero is not a valid value for this term.

# Relevant Standards
http://rs.tdwg.org/dwc/terms/coordinateUncertaintyInMeters

# Expert vocabulary


# ALA usage

# Technical description, provenance, code
https://github.com/AtlasOfLivingAustralia/biocache-store/blob/dda875fa44eebadeaf5c9c380778cf3ac8ca2ae3/src/main/scala/au/org/ala/biocache/processor/LocationProcessor.scala
