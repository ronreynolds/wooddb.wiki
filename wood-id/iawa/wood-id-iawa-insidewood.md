[InsideWood](https://casrai.org/guides/insidewood) is the open-access database of 10k wood-ID characters identified by the IAWA's numerical feature codes.

## Query Format
InsideWood queries use standardized IAWA numerical codes combined with single-letter operational operators:

- p (Present): The anatomical feature is observed in the specimen.
- a (Absent): The anatomical feature is definitively absent from the specimen.
- r (Required): Matching records must exhibit this feature, even under relaxed mismatch tolerances.
- e (Excluded): Matching records must completely lack this feature, even under relaxed mismatch tolerances.

A typical query enters space-delimited alphanumeric codes, such as `1p 5p 13r 22p 24a 30e`. In this search, the user specifies:
- distinct growth rings SHOULD BE present (`1p`), 
- diffuse-porous vessels SHOULD BE present (`5p`), 
- simple perforation plates MUST BE present (`13r`), 
- alternate intervessel pits SHOULD BE present (`22p`), 
- minute intervessel pits CAN BE absent (`24a`), 
- bordered vessel-ray pits MUST BE absent (`30e`).

all these codes are laid out in [IAWA Hardwood Features](wood-id-iawa-hardwood-features) and [IAWA Softwood Features](wood-id-iawa-softwood-features).

## Diagnostic IAWA Microscopic Features in the InsideWood Hardwood Database
from just below [here](https://casrai.org/guides/insidewood#sources)

*Comparative occurrence frequencies, database counts, anatomical observation planes, and diagnostic identification utility of key IAWA microscopic wood features across hardwood records in InsideWood, compiled from Wheeler et al. (2020) and InsideWood database records.*

Feature Category | IAWA Feature Number | Diagnostic Feature Name | Anatomical Plane | InsideWood Frequency (%) | Database Records Present | Diagnostic Search Utility
--- | --- | --- | --- | --- | --- | ---
Growth Rings | 1 | Growth ring boundaries distinct | Transverse | 42.6 | 3140 | Moderate filtering; varies with temperate versus tropical climate
Growth Rings | 2 | Growth ring boundaries indistinct or absent | Transverse | 76.7 | 5652 | Low filtering; dominant in tropical hardwoods
Vessel Porosity | 3 | Wood ring-porous | Transverse | 4.6 | 342 | Exceptional diagnostic power; eliminates over 95% of candidates
Vessel Porosity | 4 | Wood semi-ring-porous | Transverse | 9.7 | 714 | High diagnostic power; common in temperate transition taxa
Vessel Porosity | 5 | Wood diffuse-porous | Transverse | 92.8 | 6837 | Low positive filtering; highly effective when coded as absent (5a)
Vessel Arrangement | 6 | Vessels in tangential bands | Transverse | 3.7 | 274 | Very high diagnostic filtering power
Vessel Arrangement | 9 | Vessels exclusively solitary (greater than 90%) | Transverse | 13.9 | 1024 | High diagnostic utility; strong anchor trait
Perforation Plates | 13 | Simple perforation plates | Radial and Tangential | 81.2 | 5984 | Standard trait; high filtering when coded as absent (13a)
Perforation Plates | 14 | Scalariform perforation plates | Radial and Tangential | 22.8 | 1681 | High diagnostic utility; critical primitive phylogenetic marker
Intervessel Pitting | 20 | Intervessel pits scalariform | Tangential and Radial | 9.5 | 698 | High diagnostic specificity in specialized families
Intervessel Pitting | 22 | Intervessel pits alternate | Tangential and Radial | 83.4 | 6146 | Dominant dicotyledon state; highly effective as negative filter (22a)
Intervessel Pitting | 29 | Vestured pits | Tangential and Radial | 17.5 | 1290 | Exceptional diagnostic anchor; restricted to specific families like Fabaceae and Myrtaceae
Helical Thickenings | 36 | Helical thickenings in vessel elements present | Longitudinal | 13.4 | 991 | High diagnostic utility; common in temperate taxa
Vessel Diameter | 40 | Mean tangential diameter less than 50 µm | Transverse | 18.2 | 1341 | High filtering; code as single feature or avoid opposing adjacent codes
Vessel Diameter | 43 | Mean tangential diameter greater than 200 µm | Transverse | 17.8 | 1312 | High filtering; distinctive in tropical lianas and canopy trees
Axial Parenchyma | 75 | Axial parenchyma absent or extremely rare | Transverse | 14.1 | 1039 | High diagnostic utility; common in primitive or specialized taxa
Axial Parenchyma | 85 | Axial parenchyma in bands more than three cells wide | Transverse | 11.8 | 869 | High diagnostic specificity; key marker in Moraceae and Leguminosae
Ray Width | 96 | Rays exclusively uniseriate | Tangential | 12.3 | 908 | High diagnostic power; coding 96a eliminates uniseriate taxa
Ray Width | 99 | Larger rays commonly greater than 10-seriate | Tangential | 6.8 | 501 | Very high diagnostic filtering power; distinctive in Fagaceae and Proteaceae
Storied Structure | 118 | All rays storied | Tangential | 7.1 | 523 | Exceptional diagnostic anchor; strong indicator of specialized advanced hardwoods
Secretory Structures | 127 | Axial canals in concentric lines | Transverse | 2.1 | 155 | Critical diagnostic marker for Dipterocarpaceae and related timber families

## How to get All the Things out of InsideWood DB
start [here](https://insidewood.lib.ncsu.edu/search) and, using 4 queries (all with 0 mismatches), have the system email to you 
the TSVs of all the modern wood data.
* `1p` + "Search Modern Hardwood" - you get all the hardwoods with distinct growth ring boundaries
* `1p` + "Search Modern Softwood" - you get all the softwoods with distinct growth ring boundaries
* `1a` + "Search Modern Hardwood" - you get all the hardwoods you didn't get with the first query (and possibly duplicates)
* `1a` + "Search Modern Softwood" - you get all the softwoods you didn't get with the second query (and possibly duplicates)
that's it.  working on the [model](.../tree/main/src/main/java/com/ronreynolds/wooddb/data/insidewood/), [parser/importer](../tree/main/src/main/java/com/ronreynolds/wooddb/importer/InsideWoodImporter.java) and [DB schema](../tree/main/sql/create-insidewood-import.sql) for these now.