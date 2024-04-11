NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
Statistikk fra [NOIS - PIAH](https://www.fhi.no/sm/overvaking/nois/) om helsetjenesterelaterte infeksjoner og antibiotikabruk på sykehjem. Regnes som 'personsensitive data'. I første runde beregne på kommuneoverleger i Norge. 
## Tilgjengelighet
Ikke tilgjengelig enda - det jobbes med en ikke sensitiv versjon i en proof of concept.

## Kontaktpersoner

# Datagrunnlag
## Variable
- Antall helsetjenesterelaterte infeksjoner (HAI) og antall beboere med HAI i hver kommune på undersøkelsestidspunktet
- Antall forskrivninger av antibiotika og antall beboere med forskrivning i hver kommune på undersøkelsestidspunktet
- Kommunenummer
- Referansepopulasjon for HAI og antibiotikabruk (ikke alle sykehjem deltok i begge undersøkelser)


## Oppdatering
<ikke bestemt, sannsynligvis i samme takt som undersøkelsene gjennomføres>

# API informasjon
Det fulle datasettet for de siste 52 ukene er tilgjengelig [her](https://test-dhis2-2.fhi-test.com/api/analytics.json?dimension=dx%3AVu7Fit1TbeM%3Bfi5Fpvj46VZ%3BVFHMBGUyGEZ%3BvxQHet2DdIR%3BFN2a3N6wJLo%3BpCQNPcY8Mq9%3BX6isVySKKgN%3BZjq93doigf6%3BK0QTarrVWqs%3Ba61xfWlpASn&dimension=pe%3ALAST_52_WEEKS&dimension=ou%3AXqdqKmeGo4g%3BLEVEL-MV1r2BXE5dQ&showHierarchy=false&hierarchyMeta=false&includeMetadataDetails=true&includeNumDen=true&skipRounding=false&completedOnly=false&outputIdScheme=NAME). Dette inkluderer også prosentandel av referansepopulasjon med HAI og antibiotikautskrivning.