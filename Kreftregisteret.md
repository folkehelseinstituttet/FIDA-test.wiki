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

Rater og referansepersonår er vanskelig å modellere i DHIS2, så det er noen begrensninger på hvordan man kan aggregere. I praksis er det begrensning på at aldersjustert rate ikke kan aggregeres. Man må alltid se data på laveste nivå, dvs. brutt ned på fylke, tidsperiode, kjønn og kreftform. Unntakene er at man kan velge kreftformen "All kreft" for å se tall på tvers av alle kreftformer og se på data for Norge som helhet. Personår og ujustert kreftrate kan aggregeres, på tvers av geografi, tid og kjønn, men ikke kreftform.

# API informasjon
Fullt uttrekk fra analytics APIet:
https://test-dhis2-2.fhi-test.com/api/analytics.json?dimension=dx%3AHQX6M7jLIa6%3BGHaU9acVTin%3BFJzzEyacp7O%3BUxOlDVW8G3b&dimension=pe%3A2022%3B2017%3B2012%3B2007%3B1997%3B2002%3B1987%3B1992%3B1977%3B1982&dimension=ou%3AXqdqKmeGo4g%3BlOGiCrV9MEE%3BOcel5sS7SkR%3BqoyGWH08W82%3BxoLfGUeaKau%3BEFaYq8p3ag2%3BKdphYoLwmyv%3Bj5VZ47IAkAh%3BR45pWeaoN4C%3BAnSSUsT5fIv%3BV7MXqknd08G%3BD9jtnqFgwtW%3BHDKfOz7tS2z%3Bb9RjJ2SOvqQ%3BmSbHUi82u4R%3BQayjnYYO7px%3BzAzHDiS8rLP&dimension=vVakLGua8ax%3AJM6ny3wL1Hi%3BPmYIiPZHyiq&showHierarchy=false&hierarchyMeta=false&includeMetadataDetails=true&includeNumDen=true&skipRounding=false&completedOnly=false&outputIdScheme=NAME