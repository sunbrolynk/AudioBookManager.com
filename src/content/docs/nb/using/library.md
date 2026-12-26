---
title: Bibliotek
description: Bøker, forfattere og serier, og hvordan ABM holder styr på statusen deres.
---

**Library**-menyen har tre lister: **Books**, **Series** og **Authors**. **Add New** og **Library Import** legger ting inn i dem. **Audible Library** og **Conversions** har egne sider.

## Bøker

Hver bok er en oversiktsrad, en plakat eller en tabellinje (visningsbryteren ligger i verktøylinja). En bok har en status:

- **Wanted**: overvåket, ingen filer ennå. ABM søker etter den.
- **Downloaded**: filene ligger på disken.
- **Missing Files**: boka er lastet ned, men filene ligger ikke lenger der ABM forventer.
- **Unmonitored**: ABM lar den være i fred.

Filteret på Books tilbyr All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable og Multiple Files, på datamaskin og telefon. **Multiple Files** viser bøkene som er delt over mer enn én lydfil. For et hvilket som helst annet antall bruker du **Files** i et egendefinert filter.

Åpne en bok for å se detaljsiden: filer, metadata, historikk, kvaliteten ABM målte, og handlinger som Refresh & Scan og redigeringsdialogen (se under). Se [Sidefiler](/nb/using/sidecars/).

Detaljsiden kan også skrive én enkelt fil (OPF, NFO eller metadata.json), lydtaggene, det innebygde omslaget eller **Write All**. På mobil ligger de i Actions-arket under **Write to folder and files**.

Kan du Sonarr: en bok er en episode, en serie er sesong og serie i ett, og en forfatter er en måte å gruppere begge på. Forskjellen er at én bok kan høre til flere serier, og ABM bruker hovedserien (den laveste plasseringen) når den må velge.

## Serier

**Library > Series** viser alle serier med antall eide, ønskede og bøker med manglende filer, som Overview eller Posters. En serieside viser hele katalogen, også bøker du ikke eier. Filtrer den på All, In Library eller Not in Library. **Add Remaining** eller **Select to Add** legger til bøkene som mangler som ønsket, og **Refresh Series** henter katalogen på nytt. **Monitor New Books** (All eller None) bestemmer om bøker som kommer ut senere, legges til som ønsket. Se [Seriesporing](/nb/using/series-tracking/).

## Forfattere

**Library > Authors** viser forfattere, som Overview eller Posters. En forfatterside viser katalogen deres gruppert etter serie, med antall nedlastede og totalt for hver serie, pluss kvalitetsprofil, sjangre og vurdering. **Refresh Catalog** henter den på nytt, og **Search Author** søker etter de ønskede bøkene deres. **Monitor New Books** virker på samme måte som for en serie, og en forfatter starter på None.

Å slette en serie eller forfatter blir avvist så lenge den fortsatt har bøker i biblioteket. Fjern bøkene først.

## Tilbake til en liste

Når du går tilbake fra en bok-, serie- eller forfatterside, står **Books**, **Series**, **Authors** og **Audible Library** der du forlot dem, med det du åpnet på samme sted. Det virker i alle visninger og på telefon. En liste du åpner fra menyen eller laster inn på nytt, starter øverst.

Ctrl+H og Ctrl+E hopper til toppen og bunnen av Books-listen i alle visninger. Trykk `?` for å se alle hurtigtaster.

## Arv av kvalitetsprofil

Kvalitetsprofilen til en bok kommer fra, i denne rekkefølgen: dens egen overstyring, hovedserien, hovedforfatteren, og så standardprofilen. Se [Profiler](/nb/settings/profiles/).

## Redigeringsdialogen

Redigeringsdialogen på en bok endrer ABMs egne innstillinger for den, ikke metadataene:

- **Monitored**
- **Quality Profile** (No Change når du redigerer flere)
- **Path**, for én bok (med en knapp som regner den ut på nytt), eller **Root Folder** for et utvalg
- **Tags**
- **Audiobookshelf**: boksen **Write All** huker av alle boksene under, så én lagring skriver alle filene Audiobookshelf leser
- **Write to Directories**: cover.jpg, desc.txt, reader.txt, en OPF, en NFO og metadata.json. OPF og NFO er oppkalt etter bokens første lydfil (for eksempel `Dune.opf`), eller etter boken hvis det ikke er lyd
- **Write to Audio Files**: **Write audio tags** og **Embed cover art**, som skriver omslaget inn i lydfilene

Den samme dialogen åpnes for serier og forfattere og gjelder hver av bøkene deres. Skrivevalgene kjører når du lagrer. For hver bok skrives først mappefilene, så taggene, så det innebygde omslaget. En fil boken ikke har noe til (ingen beskrivelse, ingen forteller, inget omslag) hoppes over og regnes ikke som en feil. For én bok eller et utvalg av bøker ser du en advarsel når du lagrer. For en serie eller en forfatter hoppes den stille over. For en serie eller en forfatter viser oppgavens logg hver overhoppede eller mislykkede filskriving.

## Tagger

Bøker, forfattere og serier kan ha tagger. Tagger styrer indekserere, varsler, importlister og profiler, og filtrerer kalenderfeeden. Se [Tagger](/nb/settings/tags/).

## Utvalg

Velg rader for å gjøre noe med flere samtidig: overvåke, søke, tagge, gi nytt navn, slette. Organize viser først en forhåndsvisning av hver flytting og omdøping, se [Book Naming](/nb/settings/media-management/#book-naming). På telefon, se [Bruk på telefon](/nb/phone/). Handlinger i Library viser et resultat som en linje på siden. Sletting av bøker kjører som en oppgave, og resultatet, med hvor mange som faktisk ble slettet, registreres i [Varsler](/nb/system/notifications/). I en Library Import-økt viser en avvist eller mislykket fjerning av en mappe årsaken som en linje på siden og registreres også i [Varsler](/nb/system/notifications/).
