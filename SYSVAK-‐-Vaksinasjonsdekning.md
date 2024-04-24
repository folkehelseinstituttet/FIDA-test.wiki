NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
Statistikk fra [SYSVAK](https://allvis.fhi.no/sysvak/antall-vaksinerte) om vaksinasjonsgrad for kommuner i forskjellige aldersgrupper.

## Tilgjengelighet
Per i dag er det et anonymt (prikket) datasett tilgjengelig i en "Proof of concept" til utvalgte brukere. Målet på sikt er å kunne tilby statistikk som inneholder indirekte identifiserbare data til konsumenter som har et rettslig grunnlag for å kunne konsumere slik statistikk.

## Kontaktinformasjon

Henvendelser om SYSVAK-registeret kan sendes på e-post til: sysvak@fhi.no

Henvendelser om data-produktet rettes til FIDA-teamet (ingen egen e-post adresse ennå)


# Datagrunnlag
## Variable
- Antall vaksinerte og antall ikke-vaksinerte i hver gruppe
- Kommunenummer
- Alderskategorier
- Sesong


## Oppdateringsfrekvens
Ikke bestemt.

# API informasjon
For dataproduktet er det laget et dataset (DHIS2 term) med kode `SYSVAK_Inf_S`. Se (den litt utdaterte) [DHIS2 dokumentasjonen](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/data.html#webapi_reading_data_values) for mer avanserte spørringer.

Eksempelspørring: Verdiene for Oslo kommune, sesongen 2022-2023: https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataSet=SYSVAK_Inf_S&period=2022July&orgUnit=0301&dataSetIdScheme=code&inputDataSetIdScheme=code&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&categoryOptionComboIdScheme=name&dataElementIdScheme=name (erstatt `dataValueSets.json` med `dataValueSets.csv`for å få en csv-fil)

Ting å være obs på:
- Datasettet er modellert som antall vaksinerte og antall ikke-vaksinerte i hver gruppering
- Aldersgruppene er per nå 0-7, 8-17, 18-65 og 65+
- Det er ingen innebygget funksjon for å håndtere spesialtilpassede perioder (som influensasesonger). Sesong blir derfor modellert som f.eks. juli 2021 - juni 2022. Formatet for dette i APIet er 2021July (dette er altså ikke juli 2021, men årsperioden juli 2021 - juni 2022).
- Begrensning per nå: Tall kun tilgjengelig for kommunenummer som er gyldig i 2024. Dette skal adresseres i fremtiden.
