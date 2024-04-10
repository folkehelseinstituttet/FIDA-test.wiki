NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
Anonym, ikke personidentifiserende statistikk fra [Dødsårsaksregisteret - DÅR](https://www.fhi.no/op/dodsarsaksregisteret/) om antall dødsfall med årsak hjerte- og karsykdommer fordelt over år per kommune. Regnes som 'ikke personsensitive data'. I første runde beregnet på kommuneoverleger i Norge. 
## Tilgjengelighet
Statistikk med indirekte identifiserende data er ikke tilgjengelig enda - det jobbes med en ikke sensitiv versjon i en proof of concept.

## Kontaktpersoner
TBA

# Datagrunnlag
## Variabler
- Antall dødsfall
- Dødsårsak (basert på grupper av ICD-koder)
- Kommunenummer
- Alderskategorier
- (Uavklarte er ikke med)


## Oppdatering
<ikke bestemt, sannsynligvis, månedlig, ukentlig eller daglig
## Spesielle detaljer

### Dødsårsaker
Her må vi legge inn en liste over dødsårsakene som er med i statistikken

# API informasjon
For dataproduktet er det laget et dataset (DHIS2 term) som heter `LabDBResp` for luftveistester og `Tst-Gastro` for gastrotester. Se (den litt utdaterte) [DHIS2 dokumentasjonen](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/data.html#webapi_reading_data_values) for mer avanserte spørringer. Her er to eksempler på spørringer over https (som krever at du er logget inn i DHIS2 applikasjonen på forhånd fordi brukernavn/passord ikke er en del av kallet). 

- En liste over relevante metadata (egentlig navnet på sykdommen og hva slags intern ID den har) - her   sykdom og hvilke tall: https://test-dhis2-2.fhi-test.com/api/dataSets/JEJzg6zV2kh?fields=name,id,dataSetElements[dataElement[id,displayName]]
- Verdiene for luftveistester i Oslo kommune, uke 1 i 2024: https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataSet=LabDBResp&period=2024W1&orgUnit=0301&dataSetIdScheme=code&inputDataSetIdScheme=code&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&categoryOptionComboIdScheme=name&dataElementIdScheme=name (erstatt `dataValueSets.json` med `dataValueSets.csv`for å få en csv-fil
- Verdiene for gastrotester i Oslo kommune i uke 1 2024: https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataSet=Tst-Gastro&period=2024W1&orgUnit=0301&dataSetIdScheme=name&inputDataSetIdScheme=name&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&categoryOptionComboIdScheme=name&dataElementIdScheme=name


***
