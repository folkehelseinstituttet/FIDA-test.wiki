NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
Statistikk fra [MSIS Labdatabasen](https://www.fhi.no/ut/msis/elektronisk-laboratoriemelding-til-msis-og-laboratoriedatabasen/) om positive og negative prøver. Regnes som 'personsensitive data'. I første runde beregne på kommuneoverleger i Norge. 
## Tilgjengelighet
Ikke tilgjengelig enda - det jobbes med en ikke sensitiv versjon i en proof of concept.

## Kontaktpersoner

# Datagrunnlag
## Variable
- Resultatet og antall laboratorietester som gjelder luftvei og gastro-sykdommer.
- Kommunenummer 

## Oppdatering
<ikke bestemt, sannsynligvis ukentlig eller daglig
## Spesielle detaljer

### Sykdommer/Agens
#### Luftvei
- Adenovirus
- Bordetella_pertussis (kikhoste)
- Chlamydia_pneumoniae
- Influensa
- Metapneumovirus
- Mycoplasma_pneumoniae
- Parainfluensa
- Rhinovirus
- RS_virus
#### Gastro
 - Ikke bestemt

# API informasjon
(Avsnittet skal bli MYE bedre - lenkene under virker ikke enda)
- Oversikt over metadata - nyttig for de som skjønner nøklene https://test-dhis2.fhi.no/api/dataSets/JEJzg6zV2kh.json
- Litt mer kompakt - kun dataelementene som finnes - her   sykdom og hvilke tall: https://test-dhis2.fhi.no/api/dataSets/JEJzg6zV2kh?fields=name,id,dataSetElements[dataElement[id,displayName]]
- Verdiene for Oslo kommune, uke 1 i 2024: https://test-dhis2.fhi.no/api/dataValueSets.json?dataSet=JEJzg6zV2kh&period=2024W1&orgUnit=s37fc6k2BzA
