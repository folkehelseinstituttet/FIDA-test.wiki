NB! Dette er bare en demo på 'data-ark' om produkter. Alle avsnitt må oppdateres etter hvert som det blir endringer. 

# Beskrivelse
Kreftregisteret inneholder data om krefttilfeller og kreftrater.

## Tilgjengelighet
Statistikk som inneholder indirekte identifiserbare data er ikke tilgjengelig enda. Et anonymt datasett er tilgjengeliggjort til utvalgte brukere i en proof of concept (PoC).

## Kontaktinformasjon
Ikke avgjort.

Henvendelser om data-produktet rettes til FIDA-teamet (ingen egen e-post adresse ennå)

# Datagrunnlag
## Variable
- Fylke
- Kreftform
- Kjønn
- Femårsperiode

## Oppdatering
Ikke bestemt, sannsynligvis hver gang ny statistikk er tilgjengelig

## Spesielle detaljer
Tilgjengeliggjorte verdier er:
* Antall tilfeller
* Antall personår i referansebefolkningen
* Kreftrate
* Aldersjustert kreftrate (ASR)
Rater og referansepersonår er vanskelig å modellere i DHIS2, så det er noen begrensninger på hvordan man kan aggregere. I praksis er det begrensning på at aldersjustert rate ikke kan aggregeres. Man må alltid se data på laveste nivå, dvs. brutt ned på fylke, tidsperiode, kjønn og kreftform. Unntakene er at man kan velge kreftformen "All kreft" for å se tall på tvers av alle kreftformer og se på data for Norge som helhet.

# API informasjon
Kommer senere