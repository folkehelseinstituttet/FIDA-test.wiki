NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 
[[_TOC_]]
# Beskrivelse
Statistikk fra [MSIS Labdatabasen](https://www.fhi.no/ut/msis/elektronisk-laboratoriemelding-til-msis-og-laboratoriedatabasen/) om positive og negative prøver. Regnes som 'personsensitive data'. I første runde beregne på kommuneoverleger i Norge. 
## Tilgjengelighet
Ikke tilgjengelig enda - det jobbes med en ikke sensitiv versjon i en proof of concept . Se #90799 og #91430 .

## Status utvikling
(Når sakene er ferdige vil det syns på sakene under (status 'done').
Se 
- #90799
- #91430
- #91690

## Tilgang
Kun til utvalgte pilotbrukere. 
På mellomlang sikt (sommer 2024) alle 'påmeldte' kommuneoverleger.
På lengre sikt - alle med tjenstlige behov. 

## Kontaktpersoner
@<Nina Therese Aasand> 

## API info
(Avsnittet sKal bli MYE bedre)
- Oversikt over metadata - nyttig for de som skjønner nøklene https://test-dhis2.fhi.no/api/dataSets/JEJzg6zV2kh.json
- Litt mer kompakt - kun dataelementene som finnes - her   sykdom og hvilke tall: https://test-dhis2.fhi.no/api/dataSets/JEJzg6zV2kh?fields=name,id,dataSetElements[dataElement[id,displayName]]
- Verdiene for Oslo kommune, uke 1 i 2024: https://test-dhis2.fhi.no/api/dataValueSets.json?dataSet=JEJzg6zV2kh&period=2024W1&orgUnit=s37fc6k2BzA





# Datagrunnlag
Statistikk med små tall - 
## Variable
- Luftvei og gastro tester (se [agens](#agens) under)
- Kommunenummer 
- Testresultater positive og Negative

## Oppdatering
<ikke bestemt, sannsynligvis daglig>
## Spesielle detaljer

### Agens
#### Luftvei
- Adenovirus
- Bordetella_pertussis
- Chlamydia_pneumoniae
- Influensa
- Metapneumovirus
- Mycoplasma_pneumoniae
- Parainfluensa
- Rhinovirus
- RS_virus
#### Gastro
Avventer #91430
