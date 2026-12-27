---
title: Kalendář
description: Nadcházející vydání a kanál iCal.
---

**Calendar** ukazuje data vydání knih, o kterých ABM ví, obarvená podle stavu. Zobrazení jsou měsíc, týden, výhled, den a agenda. Začátek týdne a formáty data se berou z [nastavení rozhraní](/cs/settings/ui/).

## Volby

V měsíčním, týdenním a výhledovém zobrazení se každá kniha ukazuje jako stejná událost: její název s barvou stavu na okraji a pod ním autor a série, když je zapnuté **Show Book Info**. Den se zvětší, aby se do něj vešly všechny knihy, které ten den vycházejí. Klikni v kterémkoli z těchto zobrazení na datum dne a otevře se ten den v denním zobrazení, celá stránka s obálkou, vypravěčem a délkou každé knihy. Ukazuje je i agenda.

Tlačítko **Options** nabízí:

- **Collapse Multiple Books** (ve výchozím stavu vypnuto): knihy z jedné série, které vycházejí ve stejný den, sdílejí jednu událost s názvem série, jejich pozicemi (třeba #1-#3) a jedním stavem. Událost ukazuje **Downloaded**, jen když jsou staženy všechny knihy, **Downloading**, když se kterákoli stahuje, a **Unmonitored**, když se žádná nesleduje. Klikni na její šipku a uvidíš knihy jednotlivě. Denní zobrazení a agenda vždy ukazují každou knihu zvlášť.
- **Show Book Info** (ve výchozím stavu zapnuto): pod každým názvem ukáže autora a sérii.
- **Full Color Events** (ve výchozím stavu vypnuto): obarví celou událost barvou stavu, ne jen její okraj.

## Kanál iCal (iCal feed)

Přihlas se k odběru v kalendářové aplikaci přes URL feedu (zkopíruj ji, nebo použij **Subscribe in Calendar App**). Volby:

- **Include Unmonitored**: zahrne do feedu i nesledované knihy.
- **Show as All-Day Events**: události jsou celodenní.
- Štítky: feed pak obsahuje jen knihy s aspoň jedním odpovídajícím štítkem.

Feed se servíruje z ABM, takže kalendářová aplikace mimo tvou síť potřebuje cestu, jak se k němu dostat a jak se ověřit. Viz [Zabezpečení a přihlášení](/cs/settings/security/).
