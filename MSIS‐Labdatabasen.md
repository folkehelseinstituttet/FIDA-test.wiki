NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
[MSIS-Labdatabase](https://www.fhi.no/ut/msis/elektronisk-laboratoriemelding-til-msis-og-laboratoriedatabasen/) inneholder prøvesvar fra landets mikrobiologiske laboratorier.
Statistikk fra databasen viser testaktivitet i form av antall positive og negative prøvesvar, samt positivitetsrate som en trend, fordelt på geografi og prøveuke og -år. Statistikk fra MSIS-Labdatabasen i denne løsningen er indirekte identifiserbar, og er beregnet for tilgjengeliggjøring til kommuneleger etter autentisering og autorisering.

## Tilgjengelighet
Ikke tilgjengelig enda - det jobbes med en ikke sensitiv versjon i en proof of concept.

## Kontaktinformasjon
Henvendelser om MSIS-labdatabase sendes til [labdatabasen@fhi.no](mailto:labdatabasen@fhi.no)

Henvendelser om data-produktet rettes til FIDA-teamet (ingen egen e-post adresse ennå)

# Datagrunnlag
## Variabler
Testaktivitet for luftveisagens og gastroenterittvirus
- Geografi: Kommunenummer
- Alderskategorier
- Antall negative tester
- Antall positive tester 
- Prøveår og uke


## Oppdatering
<ikke bestemt, sannsynligvis ukentlig eller daglig
## Spesielle detaljer

### Sykdommer/Agens
#### Luftvei
Resultatene stammer fra prøver tatt i luftveiene
- Adenovirus
- _Bordetella pertussis_ (kikhoste)
- _Chlamydia pneumoniae_
- Influensavirus
- Metapneumovirus
- _Mycoplasma pneumoniae_
- Parainfluensavirus
- Rhinovirus
- RS-virus
- SARS-CoV-2

#### Gastroenterittvirus
Resultatene stammer fra prøver tatt i avføring
- Adenovirus 
- Astrovirus
- Norovirus
- Rotavirus
- Sapovirus

# API informasjon
For dataproduktet er det laget et dataset (DHIS2 term) som heter `LabDBResp` for luftveisagens og `Tst-Gastro` for gastroenterittvirus. Se (den litt utdaterte) [DHIS2 dokumentasjonen](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/data.html#webapi_reading_data_values) for mer avanserte spørringer. Her er to eksempler på spørringer over https (som krever at du er logget inn i DHIS2 applikasjonen på forhånd fordi brukernavn/passord ikke er en del av kallet). 

- En liste over relevante metadata (egentlig navnet på sykdommen og hva slags intern ID den har) - her   sykdom og hvilke tall: https://test-dhis2-2.fhi-test.com/api/dataSets/JEJzg6zV2kh?fields=name,id,dataSetElements[dataElement[id,displayName]]
- Verdiene for luftveistester i Oslo kommune, uke 1 i 2024: https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataSet=LabDBResp&period=2024W1&orgUnit=0301&dataSetIdScheme=code&inputDataSetIdScheme=code&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&categoryOptionComboIdScheme=name&dataElementIdScheme=name (erstatt `dataValueSets.json` med `dataValueSets.csv`for å få en csv-fil
- Verdiene for gastroenterittvirus i Oslo kommune i uke 1 2024: https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataSet=Tst-Gastro&period=2024W1&orgUnit=0301&dataSetIdScheme=name&inputDataSetIdScheme=name&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&categoryOptionComboIdScheme=name&dataElementIdScheme=name

