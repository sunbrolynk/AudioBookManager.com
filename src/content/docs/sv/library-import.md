---
title: Biblioteksimport
description: Ta in en befintlig samling i ABM med Import Workbench.
---

Library Import skannar en mapp med ljudböcker, matchar varje mapp mot metadata och lägger till böckerna i ditt bibliotek. **Library > Library Import** öppnar "Import audiobooks you already have", där du väljer en mapp att skanna. När skanningen startar går ABM vidare till matchningssidan, med rubriken **Match Audiobooks**, där du kollar matchningarna och lägger till böckerna.

## Flödet

1. Skanna en mapp. Varje mapp med ljud blir en rad.
2. Kolla matchningarna. Rätta dem som behöver det.
3. Bocka för raderna du vill ha och lägg sedan till dem i biblioteket eller ta bort dem.

Varje alternativ är en valfri åsidosättning av en standard i Media Management.

## När en matchning godkänns

Skanningen godkänner en matchning bara när filerna bekräftar den:

- ASIN:en i filernas egna taggar hittar boken, eller
- bokens speltid ligger inom tre minuter från filernas, och dess plats i serien eller dess titel stämmer med dem.

En författare eller en plats i serien som motsäger filerna utesluter en bok. Passar filerna lika bra till två olika böcker eller inspelningar godkänns ingen av dem.

Filernas speltid räknas bara när varje fil i boken kunde läsas. Går en inte att mäta har raden ingen speltid: då kan bara dess ASIN bekräfta en träff, och annars väntar boken under **Needs a look**.

När en bok finns i två format är varje format en egen rad och mäts för sig. En bok som är delad i delar i olika format är en rad när den har en egen mapp, och delarna läggs ihop.

Bara en engelsk utgåva, eller en vars post inte anger språk, godtas på speltid. En utgåva på ett annat språk godtas bara när filernas egen ASIN hittar den. En bok som besvarats från [lokal lagring](/sv/settings/metadata/) i stället för en direktsökning godtas aldrig utan dig.

När en av radens sökningar misslyckas godtas bara en ASIN-träff. En bok som bara hittats genom att söka på författaren föreslås bara när dess speltid passar filernas, så en bok utan post visas som **Unmatched** i stället för att föreslå en annan av författarens böcker.

Alla andra matchningar föreslås fortfarande, men raden räknas under **Needs a look**, börjar utan bock, och **Select All** hoppar över den tills du bekräftar matchningen eller väljer en annan. En godkänd matchning mot en bok som redan finns i ditt bibliotek räknas under **In library**. En **Needs a look**-rad vars förslag är en bok i biblioteket ställer sin biblioteksfråga först när du bekräftar träffen. Tills dess blockerar den Add om du bockar i den, som en rad som fortfarande behöver ett beslut.

En bok i flera lösa filer som delar mapp med andra böcker, till exempel en författarmapp eller mappen du skannar, är en rad med alla delar. Filer som skiljer sig åt med ett bok- eller volymnummer förblir separata rader. Delar grupperas per format: en fil med hela boken bredvid är en egen rad, och en bithastighet i ett filnamn, till exempel `128kbps`, är inget delnummer.

Två format av samma bok, till exempel `Book.mp3` och `Book.m4b`, är separata rader, oavsett om filerna ligger löst i mappen du skannar eller i en egen bokmapp. Varje rad importerar, tar bort och mäter bara sin egen fil. Ett omslag, en cue eller en annan fil som inte är ljud med samma namn följer med bokens fil när boken ligger där i ett format, och ligger kvar när den ligger där i två. Det gäller även när den ena kopian flyttas in i biblioteket och den andra tas bort i samma import.

En tagg skriven som `Title: Series, Book 2` läses som titel, serie och plats i serien.

En plats i serien skriven som ett intervall, till exempel `1-3`, stämmer med varje plats inom det. Två tal skrivna på något annat sätt, till exempel `1, 3`, räknas som ingen plats.

En tagg för titel, album, serie, seriedel, artist, albumartist, kompositör eller uppläsare som är längre än 500 tecken ignoreras.

**Recent Import Sessions** på sidan Library Import visar för varje skanning hur många rader som har en matchning, inklusive böcker som redan finns i biblioteket, och hur många som väntar, inklusive rader där du fortfarande behöver välja en matchning.

En import som slutar med några böcker som misslyckats registreras i [Aviseringar](/sv/system/notifications/) som en varning, "Import finished with problems". En import där ingenting kunde importeras registreras som en misslyckad uppgift. Samma sak gäller en manuell import från Queue.

## Läsa listan

- Sammanfattningen visar hur många mappar som hittades och hur många som är klara. Fältet högst upp har **Sort** (Folder name, Status, Title, Author, Series, Files) och **Filter** (Ready, Needs a look, No audio, Unmatched, In library, Lookup failed, Needs a decision, Same match, Looking up, Deleted on add). Varje filter visar sitt antal, och antalen stämmer med sammanfattningen. En matchning som du har bekräftat kallas Ready. Den här enheten kommer ihåg sortering och filter. De sparas inte i sidans adress, så en länk med `?sort=` eller `?filter=` tar inte med dem.
- Varje rad visar omslag, titel, författare och serie, och hur säker matchningen är i procent, till exempel "95% match". Varje rad behåller alla träffar som sökningarna på titel, författare och serie hittar. Mappdetaljerna har **Find a match** eller **Change match** för att söka för hand. Sökningen visar först Libex bästa träffar för det du skrev och sedan böckerna som sökningarna på titel, författare och serie hittar, varje bok en gång, 50 åt gången. Fler laddas när du scrollar, eller med **Load more**, tills det inte finns fler.
- När filerna saknar ASIN eller speltid som kan bekräfta utgåvan står det i mappdetaljerna.
- **Rescan** plockar upp mappar som har lagts till sedan skanningen och behåller dina val.

En ASIN som hittas i en kommentar eller beskrivning är bara en ledtråd. Den räknas som en matchning bara när titeln också stämmer med mappnamnet. Bara den dedikerade ASIN-taggen räknas på egen hand.

## Slå ihop, dela upp och lägga till

- Slå ihop rader som är en och samma bok uppdelad på flera mappar. Dela upp dem igen från mappdetaljerna. Den ihopslagna radens träff är bara ett förslag: den räknas under **Needs a look** och är inte ibockad förrän du bekräftar den eller väljer en annan. Dess speltid är delarnas summa bara när varje del har en, och den behåller en ASIN bara när alla delar anger samma. Att slå ihop är bara till för delarna av en bok: låt två format av en bok vara separata rader, eftersom en ihopslagning lägger ihop båda speltiderna. En sökning som blir klar efter att du slagit ihop eller delat upp dess rad är också bara ett förslag.
- **Confirm match** i en rads detaljer bockar i en **Needs a look**-rad, och **Undo confirmation** tar bort bocken igen.
- Lägg till blockeras med en orsak som visas ovanför knappen, till exempel "Select at least one folder" eller "2 selected rows still need a decision". Lägg till vägras också, utan att något rörs, när två rader gör anspråk på samma mapp eller fil. Varje rad kontrolleras igen när den importeras: en rad vars mapp eller fil, eller någon fil som slagits ihop med den, ligger utanför mappen som sessionen skannade eller leder ut ur den via en länk misslyckas med "Outside the folder this session scanned", och ingenting läses, flyttas, kopieras, länkas eller tas bort. Varje rad misslyckas på samma sätt om dess importsession inte finns längre.
- Allt som skulle ta bort eller ersätta filer frågar först.
- Lämnar du sidan sparas dina ändringar som inte är klara.

## Kopiera, flytta eller hårdlänka

**Settings > Media Management > Importing** ställer in standarden för Library Import: kopiera (standard), flytta eller hårdlänka. Du kan välja något annat för varje import.

En hårdlänkad bok tar inget extra diskutrymme och originalet ligger kvar där det är. Hårdlänkning kräver att standardrotmappen har stöd för det och att det har kontrollerats först. Annars är alternativet utgråat med orsaken. En fil som inte går att länka, till exempel en på en annan disk, kopieras och flyttas aldrig. Den färdiga importen säger hur många som kopierades.

## Extrafiler

**Import Extra Files** (på som standard) tar med bokens omslag, anteckningar och andra filer som inte är ljud. Det gäller Library Import, Manual Import och färdiga nedladdningar likadant. Med **Show Advanced** väljer **Preferred Cover** det matchade Audible-omslaget (standard) eller mappens eget.

## Långa värden

En uppläsare, titel eller sökväg som har kapats med en ellips visas i sin helhet när du trycker eller klickar på den. Tryck eller klicka igen för att stänga. Med mus visas hela värdet också när du hovrar över det. Från tangentbordet sätter du fokus på det och trycker Enter eller Mellanslag.

## Andra svar än import

En rad kan också få svaret **keep library** (tacka nej till en kopia av en bok som redan finns i biblioteket) eller **remove empty** (tacka nej till en mapp utan ljud som ändå innehåller bilder och sidecars). De rensar bara det raden äger. **remove empty** vägrar allt som innehåller ljud. Filer hamnar i papperskorgen om en är inställd, och uppgiftsloggen listar varje sökväg som togs bort. Ett **keep library**-beslut gäller bara boken i biblioteket som det handlade om: väljer du en träff som frågar om något annat eller om en annan bok i biblioteket frågar raden igen. Importen kontrollerar igen när den körs, och inget tas bort om bibliotekets kopia inte har några filer då ("Your library has no copy of this book to keep") eller om mappen innehåller filer från en bok i ditt bibliotek ("This folder holds files of a book in your library"). Rader som tar bort filer i stället för att importera dem körs först när varje import i samma Lägg till är klar, och var och en vägras om någon av dess filer då hör till en bok i ditt bibliotek. Så tar de aldrig bort filer som en bok i samma omgång just lades till från.

## Omslag och extrafiler per mapp

Inspektören visar mappens eget omslag bredvid den matchade utgåvans, båda med sin storlek i pixlar. Ett klick väljer det andra. Under det listar **Extra files** varje annan fil under namnet på den Media Management-brytare den följer. En prick markerar ett val som skiljer sig från inställningarna, och **Apply this cover and these file choices to the N other selected** kopierar en mapps val till resten. En rad som lägger till filer till en bok som redan finns i biblioteket har ingen väljare.

Se även [Flytta in ett bibliotek](/sv/guides/moving-a-library-in/) och [Mediehantering](/sv/settings/media-management/).
