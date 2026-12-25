---
title: Kalender
description: Kommande släpp och ett iCal-flöde.
---

**Calendar** visar utgivningsdatum för böckerna som ABM känner till, färgade efter status. Vyerna är månad, vecka, prognos, dag och agenda. Veckostart och datumformat kommer från [UI-inställningar](/sv/settings/ui/).

## Alternativ

I månads-, vecko- och prognosvyn visas varje bok som samma händelse: titeln med statusfärgen i kanten och författare och serie under den när **Show Book Info** är på. En dag växer så att alla böcker som kommer ut den dagen får plats. Klicka på en dags datum i någon av de här vyerna för att öppna dagen i dagsvyn, hela sidan med varje boks omslag, uppläsare och speltid. Agendan visar dem också.

Knappen **Options** erbjuder:

- **Collapse Multiple Books** (av som standard): böcker ur en serie som kommer ut samma dag delar en händelse med seriens namn, deras placeringar (till exempel #1-#3) och en status. Händelsen visar **Downloaded** bara när alla böcker är nedladdade, **Downloading** när någon laddas ner och **Unmonitored** när ingen bevakas. Klicka på pilen för att se böckerna en och en. Dagsvyn och agendan visar alltid varje bok för sig.
- **Show Book Info** (på som standard): visa författare och serie under varje titel.
- **Full Color Events** (av som standard): färga hela händelsen med statusfärgen i stället för bara kanten.

## iCal-flöde

Prenumerera från en kalenderapp med flödets URL (kopiera den eller använd **Subscribe in Calendar App**). Alternativ:

- **Include Unmonitored**: ta med obevakade böcker i flödet.
- **Show as All-Day Events**: händelserna blir heldagshändelser.
- Taggar: flödet innehåller då bara böcker med minst en matchande tagg.

Flödet serveras från ABM, så en kalenderapp utanför ditt nätverk behöver ett sätt att nå det och autentisera sig. Se [Säkerhet och inloggning](/sv/settings/security/).
