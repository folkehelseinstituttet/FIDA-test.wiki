## Kort beskrivelse 
Dataprodukter er typisk et eller flere datasett som kan nås gjennom et API og senere visualiseres i form av f.eks grafer.
De er beskrevet på egne sider - tidlige eksempler (blir endret/spisset senere)

- [Data fra MSIS](MSIS-data)
- [Resultater av tester fra MSIS labdatabasen](Testresultater-fra-MSIS-Labdatabasen)
- [Data fra vaksinasjonsregisteret SYSVAK](SYSVAK-‐-Vaksinasjonsdekning)
- [Data fra Dødsårsaksregister DÅR](https://github.com/folkehelseinstituttet/FIDA/wiki/D%C3%B8ds%C3%A5rsak)

Dataproduktene vil ofte være tilgangstyrt og tilpasset bruken. Eksempler:  
- En kommuneoverlege vil kunne se, på permanent basis' sensitive data fra MSIS for sin kommune. Geografiske forhold (pendling/institusjoner) kan og føre til 'need-to-know' for andre kommuner.
- En utbruddsituasjon vil midlertidig kunne endre behovet for innsyn i både sykdommer, vaksinasjon og relevante kommuner 


Du finner alle dataproduktene som egne sider - se valg til høyre ...

## Diskusjon
Termen 'dataprodukt' kan tolkes på mange måter. Ser man på flyten av data fra et register (kilde) kan den arte seg som tegnet under (se mer beskrivelse under tegningen). 
Vi skiller mellom termene
- Kildedata (rådata)
- Analyse
- **Dataprodukt** (selve tallene som er resultatet av analysen)
- Visualisering (presentasjon av dataprodukt, eventuelt tilpasset rettigheter)
- Tolkning (en tjeneste på toppen av visualisering/dataprodukt).

```mermaid
flowchart TB;

subgraph Kilder
  direction LR
  Sysvak --- MSIS --- Andre
end

subgraph Dataprodukt [Dataprodukt, rene tall, ingen visuelle aspekter]
  Vax([Vaksinerte pr sykdom]) --- Syk([Antall syke]) --- Div([Mange andre dataprodukter])
end

subgraph Rettigheter
  KOL1([Need-to-know for Bergen]) --- KOL2([Need-to-know for Arendal])  --- KOLx([andre grupper rettighter])
end

subgraph Tolkning [Tolkning. Verdiøkende tjeneste]
  DP1([Manuelle kommentar til visualisering av dataprodukter]) --- DP2([Automatisk kommentar/varsler på visualiseringer])
end


subgraph Visualisering
  Dash1([Dashboard 1 tilpasset rettigheter]) 
  Dash2([Dashboard 2 tilpasset rettigheter]) 
end


Kilder -->|Produksjon og Automatisk overført til/fra analysemiljø| Dataprodukt
Dataprodukt -->|API| Visualisering
Rettigheter --> |Hvem er du, hva kan du gjøre/se. Via API?| Visualisering
Visualisering --> Tolkning
   
```
### Kilder
Kildene ligger helt utenfor det FIDA leverer, det er personsensitive helsedata som tidligere er samlet inn til f.eks. dødsårsaksregisteret (DÅR), vaksinasjonsregisteret (SYSVAK) etc. Det er allikevel viktig å være klar over at disse er samlet inn for bestemte formål og kildene er pålagt strenge regler for når de kan deles og med hvem. 
FIDA produserer statistikker som kan inneholde personsensitive data i form av tall som kan brukes til en re-identifisering av individer (indirekte identifiserbare personopplysninger).

Eksempel på ikke-sensitive kildedata er - temperatur, vind, trykk. Disse kan alle hente fra f.eks yr.no. 

### Analyse
En eller flere kilder må analyseres som forberedelse til at dataene kan bli til et dataprodukt: I sin enkleste form kan det være å plukke ut en bestemt sykdom, men det kan og være tunge matematiske analyser som å kombinere mange kilder og lage kompliserte prognoser. 

I væreksempelet over vil det bety å lage en værmelding av typen *96% sannsynlighet for 10-20mm regn (ikke snø...) på Galdhøpiggen*.

### Dataprodukt
Det vi på disse sidene beskriver som **dataprodukter** er resultatet av analysen. Analysen kan i teorien inneholde en automatisk tolkning av dataene, men til å begynne med vil dataprodukter være tall (f.eks. antall, andeler).
Eieren av dataproduktet vil i mange tilfeller være den dataansvarlige, i vårt tilfellet ansvarlig person for helse- eller smittevernregisteret. Eieren skal ha ansvaret for innholdet i dataproduktet som skal være tilpasset brukerbehovet og hensynta lovhjemler tilknyttet datakilden (f.eks. hva som kan utleveres og hvem som kan være rettmessig mottaker av dataproduktet).

Et eksempel på dataprodukt er [utvalgte laboratorietest resultater fra MISIS Labdatabasen](Testresultater-fra-MSIS-Labdatabasen).

### Rettigheter
Fordi våre data er personsensitive, skal de bare vises til godkjente (dvs. autentiserte og autoriserte) brukere. Dataproduktet (se over) vil kunne være tilpasset/maskert ved at man f.eks bare får se data fra en bestemt kommune. Et mer komplisert eksempel vil være innsyns i egen kommune for alle sykdommer og i tillegg (kanskje midlertidig ...) for spesielt alvorlige sykdommer i nabokommunene.

Dataproduktet 'antall tilfeller av covid' brukes altså både av Bergen og Stavanger, men en kommuneoverlege i Bergen vil som regel ikke se tall fra Stavanger. 

### Visualisering
Dataproduktet, kombinert med dataminimering basert på rettigheter, kan vises fram på mange måter - vi kaller det visualisering. 
Mange sluttbrukere vil oppfatte presentasjonen som det egentlige dataproduktet. Rettighetene er knyttet til selve dataene og ikke måten de er presentert på.

### Tolkning
Ofte inneholder verken tall eller visualisering all informasjon nødvendig for å ta de riktige beslutningene. I vær-eksemplet over forteller ikke vanlig værmeldingen nok til å vurdere skredfare. Da trengs tilleggsinformasjon og kunnskap om skred.
Under korona-pandemien var dette veldig tydelig da antall smittetilfeller i befolkningen var sterkt avhengig av hvor mange som testet seg: Det var da lett å tro at smitten økte. Eksperter vet dette og kan hjelpe andre å ta hensyn til det.

Tilbake til hva som oppfattes som et dataprodukt: For mange er det faktisk tolkningen som oppfattes som sluttproduktet. 
