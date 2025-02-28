# Working definitions
This page gathers the working definitions of the terms - an exersize necessary to do prior to modelling the concepts.

## SVOD careUnit
High level unit responsible for provision of care. A member of this unit has access to all health data this unit is responsible for. This unit can be on a regional basis (e.g. Region of Stockhlm) or a lower level (the one assigned closest to care).

Vårdenhet (https://termbank.socialstyrelsen.se/article.php?tid=538&src_lang=swe, organisatorisk enhet som tillhandahåller hälso- och sjukvård. Anmärkning: Bedömningen av vad som anses vara en vårdenhet sker idag inte med enhetliga nationella principer utan varje huvudman avgör avgränsningen i det enskilda fallet. Vårdenhet kan vara t.ex. vårdcentral, sjukhus, klinik, basenhet, mottagning, vårdavdelning eller motsvarande.)

SVOD does not mention care unit but refers to sharing of data between "vårdgivare" and "omsorgsgivare".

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

# Combined understanding
## careUnit
careUnit Medrave: HSA level 4 - Generally refers to the "performing care unit," which points to the lowest hierarchical level in HSA that is not a user.

careUnit Webdoc: HSA level 4 - the unit/department of a care provider actually performing and being responsible for the care, always the performing care unit as well.

careUnit Cambio: Organisational unit that provides healthcare within a healthcare organisation. Headed by a manager with medical responsibility.

careUnit Karolinska: Organizational unit which in the Swedish Patient Data Act is the unit which rules and laws are related to, and which provides healthcare - 

careUnit eHalsomyndigheten:

## careProvider
careProvider Medrave: The practitioner responsible for this encounter, identified by HSA (at the individual level).

careProvider Webdoc: HSA level 3 - the legal entity - juridisk person. 

careProvider Cambio:  Juridical organisation as a county council, a private hospital or a private primary care centre. It can also be e.g. a private doctor or private physiotherapist. 

careProvider Karolinska: Organizational unit which in the Swedish Patient Data Act is the legal person which rules and laws are related to

careProvider eHalsomyndigheten: government agency, region, municipality, other legal entity or sole proprietorship that conducts health and medical care activities (sv. statlig myndighet, region, kommun, annan juridisk person eller enskild näringsidkare som bedriver hälso- och sjukvårdsverksamhet) (2 kap. 3 § hälso- och sjukvårdslagen (2017:30)) [Termbanken](https://termbank.socialstyrelsen.se/article.php?tid=629&src_lang=swe)

## performingUnit
performingUnit Medrave: Same type as the care unit. 

performingUnit Webdoc: Always the same as the careUnit.

performingUnit Cambio: The organisational unit where the patient’s care takes place

performingUnit Karolinska: The lowest level of organizational unit where healthcare is performed

performingUnit eHalsomyndigheten:

# Karolinska understanding of the terms
careUnit: Organizational unit which in the Swedish Patient Data Act is the unit which rules and laws are related to

careProvider: Organizational unit which in the Swedish Patient Data Act is the legal person which rules and laws are related to

performingUnit: The lowest level of organizational unit where healthcare is performed

# Medrave understanding of the terms
careUnit: Generally refers to the "performing care unit," which points to the lowest hierarchical level in HSA that is not a user.

careProvider: The practitioner responsible for this encounter, identified by HSA (at the individual level).

performingUnit: Same type as the care unit. 


Separate fields for "Performing" and "Responsible" Care Units are generally not available. I believe the idea is to enable departments within a care unit to achieve more structure. However, this feature has led some regions to get "creative" with their organizational structures. 😄 Normally, you only document the lowest level of the HSA Care Unit and then refer to the HSA hierarchy.
In one example, the region has all of their occupational therapists document their encounters under a separate common unit in the region (performing unit), rather than the actual unit they are physically working in. They then document the "real" care unit they are part of in the "responsible care unit" field.

# Webdoc understanding of the terms

In Webdoc we only have two levels in the hierarchy careProvider and careUnit. Careprovider follows the definition from socialstyrelsen for Vårdgivare and corresponds to HSA level 3. Small careproviders might only have one careUnit (HSA level 4), but the most common scenario is that there are multiple careUnits for every careProvider. In Webdoc, even when there is only one careUnit for a careProvider, there is a careUnit, so the careProvider can never be the same as the unit. I believe that is the case in the HSA catalogue to, but that has to be confirmed. The performingUnit is always the same as the "SVOD careUnit", we don't have separate concepts for that, and I've never heard of the need for it from our customers. 

careUnit: HSA level 4 - the unit/department of a care provider actually performing and being responsible for the care.

careProvider: HSA level 3 - the legal entity - juridisk person. 

performingUnit: Always the same as the careUnit.

# eHalsomyndigheten understanding of the terms
We are using the definitions in Socialstyrelsens Termbanken if they exist. We have also suggested a definition of "utförare av socialtjänst" very similar to "vårdgivare". Re. hierarchies a careUnit is not a kind of careProvider but would be different kind of FHIR Organization. Care unit is a specific level and not just any unit, whereas performing unit might be any part of an organization, likely to vary across Swedish providers.

careUnit: TBD

careProvider:  TBD

performingUnit: TBD

# Cambio understanding of the terms
careUnit: Organisational unit that provides healthcare within a healthcare organisation. Headed by a manager with medical responsibility.

careProvider:  Juridical organisation as a county council, a private hospital or a private primary care centre. It can also be e.g. a private doctor or private physiotherapist. 

performingUnit: The organisational unit where the patient’s care takes place