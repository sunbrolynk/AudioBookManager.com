---
title: Knihovna
description: Knihy, autoři a série a jak ABM sleduje jejich stav.
---

Nabídka **Library** má tři seznamy: **Books**, **Series** a **Authors**. Plní je **Add New** a **Library Import**. **Audible Library** a **Conversions** mají vlastní stránky.

## Knihy

Každá kniha je řádek přehledu, plakát nebo řádek tabulky (přepínač zobrazení je na liště nástrojů). Kniha má stav:

- **Wanted**: sledovaná, zatím bez souborů. ABM ji hledá.
- **Downloaded**: soubory jsou na disku.
- **Missing Files**: kniha se stáhla, ale její soubory už nejsou tam, kde je ABM čeká.
- **Unmonitored**: ABM ji nechává být.

Filtr seznamu Books nabízí All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable a Multiple Files, na počítači i na telefonu. **Multiple Files** ukazuje knihy rozdělené do více než jednoho zvukového souboru. Pro jakýkoli jiný počet použij **Files** ve vlastním filtru.

Otevři knihu a uvidíš její detail: soubory, metadata, historii, kvalitu, kterou ABM naměřil, a akce jako Refresh & Scan a dialog úprav (viz níže). Viz [Doprovodné soubory](/cs/using/sidecars/).

Stránka s detailem umí zapsat i jeden soubor (OPF, NFO nebo metadata.json), zvukové tagy, vloženou obálku nebo **Write All**. V telefonu je najdeš v listu Actions pod **Write to folder and files**.

Pokud znáš Sonarr: kniha je epizoda, série je řada a seriál v jednom a autor je způsob, jak seskupit obojí. Rozdíl je v tom, že jedna kniha může patřit do víc sérií, a když ABM musí vybrat, použije hlavní (s nejnižším pořadím).

## Série

**Library > Series** vypíše všechny série s počty vlastněných, hledaných knih a knih s chybějícími soubory, jako Overview nebo Posters. Stránka série ukazuje celý katalog, včetně knih, které nemáš. Můžeš ho filtrovat na All, In Library nebo Not in Library. **Add Remaining** nebo **Select to Add** přidá chybějící knihy jako hledané a **Refresh Series** katalog znovu načte. **Monitor New Books** (All nebo None) určuje, jestli se knihy, které vyjdou později, přidají jako hledané. Viz [Sledování sérií](/cs/using/series-tracking/).

## Autoři

**Library > Authors** vypíše autory, jako Overview nebo Posters. Stránka autora ukazuje jeho katalog seskupený podle sérií, u každé série s počtem stažených a všech knih, a k tomu jeho profil kvality, žánry a hodnocení. **Refresh Catalog** ho znovu načte a **Search Author** vyhledá jeho hledané knihy. **Monitor New Books** funguje stejně jako u série a autor začíná na None.

Smazání série nebo autora se odmítne, dokud má v knihovně ještě knihy. Nejdřív odeber knihy.

## Návrat do seznamu

Když se vrátíš zpět ze stránky knihy, série nebo autora, **Books**, **Series**, **Authors** a **Audible Library** se vrátí tam, kde jsi skončil, a otevřená položka je na stejném místě. Funguje to v každém zobrazení i na telefonu. Seznam otevřený z nabídky nebo po obnovení stránky začíná nahoře.

Ctrl+H a Ctrl+E skočí na začátek a konec seznamu Books v každém zobrazení. Klávesou `?` zobrazíš všechny klávesové zkratky.

## Dědění profilu kvality

Profil kvality knihy se bere v tomhle pořadí: z jejího vlastního přepsání, z její hlavní série, z jejího hlavního autora a nakonec z výchozího profilu. Viz [Profily](/cs/settings/profiles/).

## Dialog úprav

Dialog úprav u knihy mění vlastní nastavení ABM pro ni, ne její metadata:

- **Monitored**
- **Quality Profile** (No Change, když upravuješ víc knih)
- **Path** pro jednu knihu (s tlačítkem, které ji znovu spočítá), nebo **Root Folder** pro výběr
- **Tags**
- **Audiobookshelf**: políčko **Write All** zaškrtne všechna políčka níže, takže jedno uložení zapíše všechny soubory, které Audiobookshelf čte
- **Write to Directories**: cover.jpg, desc.txt, reader.txt, OPF, NFO a metadata.json. OPF a NFO se jmenují podle prvního zvukového souboru knihy (například `Dune.opf`), nebo podle knihy, když zvuk chybí
- **Write to Audio Files**: **Write audio tags** a **Embed cover art**, což zapíše obálku do zvukových souborů

Stejný dialog se otevře i pro série a autory a platí pro každou jejich knihu. Volby zápisu se provedou při uložení. U každé knihy se nejdřív zapíší soubory ve složce, pak tagy, pak vložená obálka. Soubor, pro který kniha nemá nic (žádný popis, žádný vypravěč, žádná obálka), se přeskočí a nepočítá se jako chyba. U jedné knihy nebo výběru knih uvidíš při uložení varování. U série nebo autora se přeskočí potichu. U série nebo autora protokol úlohy uvádí každý přeskočený nebo neúspěšný zápis souboru.

## Štítky

Knihy, autoři i série můžou mít štítky. Štítky řídí indexery, oznámení, seznamy pro import a profily a filtrují kalendářový feed. Viz [Štítky](/cs/settings/tags/).

## Výběr

Vyber řádky a pracuj s víc najednou: sledování, hledání, štítky, přejmenování, mazání. Organize nejdřív ukáže náhled každého přesunu a přejmenování, viz [Book Naming](/cs/settings/media-management/#book-naming). Na telefonu viz [Používání na telefonu](/cs/phone/). Akce v Library ukazují výsledek jako řádek na stránce. Mazání knih běží jako úloha a její výsledek, včetně toho, kolik se skutečně smazalo, se zaznamená do [Oznámení](/cs/system/notifications/). Na relaci Library Import se u odmítnutého nebo selhaného odstranění složky ukáže důvod jako řádek na stránce a zaznamená se také do [Oznámení](/cs/system/notifications/).
