NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etterhvert som det blir endringer. 

# Beskrivelse
Statistikk fra SSB (lenke kommer!) som viser befolkning pr kommuner brutt opp på alder og kjønn. Disse trengs for å få relative tall for kommuner slik at de enkelt kan sammenlignes med hverandre. På sikt kan det hende disse ikke presenteres i selve FIDA men at de må hentes eksternt (f.eks SSB). Husk at vi er på tidlig proof of concept stadie!
## Tilgjengelighet

## Kontaktpersoner

# Datagrunnlag

## Oppdatering
Årlig
## Spesielle detaljer


# API informasjon
Dataproduktet Det er laget et dataset som heter `SSB_Befolkning`. Se (den litt utdaterte) [DHIS2 dokumentasjonen](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/data.html#webapi_reading_data_values) for mer avanserte spørringer. 
 
Her er et eksempel som viser befolkningen i Oslo for alle alderskategorier i 2024 (egentlig 1.1.24 men alle dager har samme tall):

https://test-dhis2-2.fhi-test.com/api/dataValueSets.json?dataElement=SSB_Befolkning&period=2024W01&orgUnit=0301&inputDataElementIdScheme=code&inputOrgUnitIdScheme=code&orgUnitIdScheme=name&&categoryOptionComboIdScheme=name&dataElementIdScheme=name&attributeOptionComboIdScheme=name