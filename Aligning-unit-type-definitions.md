# Working definitions
This page gathers the working definitions of the terms - an exersize necessary to do prior to modelling the concepts.

## SVOD careUnit
High level unit responsible for provision of care. A member of this unit has access to all health data this unit is responsible for. This unit can be on a regional basis (e.g. Region of Stockhlm) or a lower level (the one assigned closest to care).

## careProvider
Vårdgivare (https://termbank.socialstyrelsen.se/article.php?tid=629&src_lang=swe, statlig myndighet, region, kommun, annan juridisk person eller enskild näringsidkare som bedriver hälso- och sjukvårdsverksamhet)

## performingUnit
The unit where the patient received care. Could be the same as a careUnit.

# Possible hierarchies
Karolinska example (follows HSA):
careProvider -> careUnit ..-> careUnit -> performingUnit

Private provider example:
careProvider = careUnit = performingUnit

Daniel idea: map all this to relevant HSA levels.

# Karolinska understanding of the terms
careUnit: TBD

careProvider:  TBD

performingUnit: TBD

# Medrave understanding of the terms
careUnit: TBD

careProvider:  TBD

performingUnit: TBD

# Webdoc understanding of the terms
careUnit: TBD

careProvider:  TBD

performingUnit: TBD

# eHalsomyndigheten understanding of the terms
We are using the definitions in Socialstyrelsens Termbanken if they exist. We have also suggested a definition of "utförare av socialtjänst" very similar to "vårdgivare". Re. hierarchies a careUnit is not a kind of careProvider but would be different kind of FHIR Organization. Care unit is a specific level and not just any unit, whereas performing unit might be any part of an organization, likely to vary across Swedish providers.