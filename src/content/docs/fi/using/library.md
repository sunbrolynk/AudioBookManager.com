---
title: Kirjasto
description: Kirjat, tekijät ja sarjat sekä se, miten ABM seuraa niiden tilaa.
---

**Library**-valikossa on kolme listaa: **Books**, **Series** ja **Authors**. **Add New** ja **Library Import** tuovat niihin sisältöä. **Audible Library** ja **Conversions** käsitellään omilla sivuillaan.

## Kirjat

Jokainen kirja on yleiskatsausrivi, juliste tai taulukon rivi (näkymän vaihto on työkalupalkissa). Kirjalla on tila:

- **Wanted**: seurattu, ei vielä tiedostoja. ABM hakee sitä.
- **Downloaded**: tiedostot ovat levyllä.
- **Missing Files**: kirja on ladattu, mutta sen tiedostot eivät enää ole siellä, missä ABM odottaa niiden olevan.
- **Unmonitored**: ABM jättää sen rauhaan.

Books-listan suodatin tarjoaa vaihtoehdot All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable ja Multiple Files, sekä tietokoneella että puhelimella. **Multiple Files** näyttää kirjat, jotka on jaettu useampaan kuin yhteen äänitiedostoon. Muuta määrää varten käytä **Files**-kenttää omassa suodattimessa.

Avaa kirja nähdäksesi sen tietosivun: tiedostot, metatiedot, historia, ABM:n mittaama laatu sekä toiminnot, kuten Refresh & Scan ja muokkausikkuna (katso alta). Katso [Sivutiedostot](/fi/using/sidecars/).

Tietosivulta voi kirjoittaa myös yksittäisen tiedoston (OPF, NFO tai metadata.json), äänitagit, upotetun kansikuvan tai **Write All**. Puhelimessa ne ovat Actions-arkissa kohdassa **Write to folder and files**.

Jos tunnet Sonarrin: kirja on jakso, sarja on kausi ja ohjelma yhdessä, ja tekijä on tapa ryhmitellä molempia. Erona on se, että yksi kirja voi kuulua useaan sarjaan, ja ABM käyttää ensisijaista (pienin sijainti), kun sen täytyy valita.

## Sarjat

**Library > Series** listaa jokaisen sarjan omistettujen, haluttujen ja puuttuvien tiedostojen määrineen, näkymänä Overview tai Posters. Sarjan sivu näyttää koko katalogin, myös kirjat, joita et omista. Suodata se valinnalla All, In Library tai Not in Library. **Add Remaining** tai **Select to Add** tuo puuttuvat kirjat haluttuina, ja **Refresh Series** hakee katalogin uudelleen. **Monitor New Books** (All tai None) päättää, lisätäänkö myöhemmin ilmestyvät kirjat haluttuina. Katso [Sarjojen seuranta](/fi/using/series-tracking/).

## Tekijät

**Library > Authors** listaa tekijät, näkymänä Overview tai Posters. Tekijän sivu näyttää hänen kataloginsa sarjoittain ryhmiteltynä, jokaiselle sarjalle ladattujen ja kaikkien kirjojen määrän, sekä hänen laatuprofiilinsa, lajityyppinsä ja arvosanansa. **Refresh Catalog** hakee sen uudelleen ja **Search Author** hakee hänen haluttuja kirjojaan. **Monitor New Books** toimii samoin kuin sarjalla, ja tekijällä se on aluksi None.

Sarjan tai tekijän poistaminen hylätään niin kauan kuin sillä on kirjoja kirjastossa. Poista kirjat ensin.

## Paluu listaan

Kun palaat kirjan, sarjan tai tekijän sivulta, **Books**, **Series**, **Authors** ja **Audible Library** ovat siinä kohdassa, johon jäit, ja avaamasi kohde on samassa paikassa. Tämä toimii kaikissa näkymissä ja puhelimessa. Valikosta avattu tai uudelleen ladattu lista alkaa ylhäältä.

Ctrl+H ja Ctrl+E hyppäävät Books-listan alkuun ja loppuun missä tahansa näkymässä. Paina `?` nähdäksesi kaikki pikanäppäimet.

## Laatuprofiilin periytyminen

Kirjan laatuprofiili tulee järjestyksessä seuraavista: sen oma ohitus, sen ensisijainen sarja, sen ensisijainen tekijä ja lopulta oletusprofiili. Katso [Profiilit](/fi/settings/profiles/).

## Muokkausikkuna

Kirjan muokkausikkuna muuttaa ABM:n omia asetuksia kirjalle, ei sen metatietoja:

- **Monitored**
- **Quality Profile** (No Change, kun muokkaat useita)
- **Path** yhdelle kirjalle (painikkeella, joka laskee sen uudelleen), tai **Root Folder** valinnalle
- **Tags**
- **Audiobookshelf**: **Write All** -ruutu valitsee kaikki alla olevat ruudut, joten yksi tallennus kirjoittaa kaikki tiedostot, joita Audiobookshelf lukee
- **Write to Directories**: cover.jpg, desc.txt, reader.txt, OPF, NFO ja metadata.json. OPF ja NFO nimetään kirjan ensimmäisen äänitiedoston mukaan (esimerkiksi `Dune.opf`) tai kirjan mukaan, jos ääntä ei ole
- **Write to Audio Files**: **Write audio tags** ja **Embed cover art**, joka kirjoittaa kansikuvan äänitiedostoihin

Sama ikkuna avautuu sarjoille ja tekijöille, ja se koskee niiden jokaista kirjaa. Kirjoitusvalinnat ajetaan, kun tallennat. Jokaiselle kirjalle kirjoitetaan ensin kansiotiedostot, sitten tagit, sitten upotettu kansikuva. Tiedosto, johon kirjalla ei ole mitään kirjoitettavaa (ei kuvausta, ei lukijaa, ei kansikuvaa), ohitetaan eikä sitä pidetä virheenä. Yhdellä kirjalla tai kirjavalinnalla näet tallennettaessa varoituksen. Sarjalla tai kirjailijalla se ohitetaan hiljaa. Sarjalla tai kirjailijalla tehtävän loki listaa jokaisen ohitetun tai epäonnistuneen tiedostokirjoituksen.

## Tagit

Kirjoilla, tekijöillä ja sarjoilla voi olla tageja. Tagit ohjaavat indeksoijia, ilmoituksia, tuontilistoja ja profiileja ja suodattavat kalenterisyötettä. Katso [Tagit](/fi/settings/tags/).

## Valinta

Valitse rivejä, niin voit toimia monella kerralla: seuraa, hae, tagita, nimeä uudelleen, poista. Organize näyttää ensin esikatselun jokaisesta siirrosta ja uudelleennimeämisestä, katso [Book Naming](/fi/settings/media-management/#book-naming). Puhelimella katso [Puhelimella käyttö](/fi/phone/). Library-toiminnot näyttävät tuloksen rivinä sivulla. Kirjojen poisto ajetaan tehtävänä, ja sen tulos, mukaan lukien kuinka monta todella poistettiin, tallennetaan [Ilmoituksiin](/fi/system/notifications/). Library Import -istunnossa hylätty tai epäonnistunut kansion poisto näyttää syyn rivinä sivulla ja tallennetaan myös [Ilmoituksiin](/fi/system/notifications/).
