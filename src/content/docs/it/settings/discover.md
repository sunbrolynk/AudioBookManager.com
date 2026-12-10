---
title: Impostazioni di Discover
description: Pianificazione degli aggiornamenti e limiti di scraping per i cataloghi di Discover.
---

**Settings > Discover** controlla come vengono riempiti i cataloghi di [Discover](/it/using/discover/).

## Aggiornamento e stato dei cataloghi

Ogni catalogo (New Releases, Coming Soon, Audible Best, Recommended) ha i suoi pulsanti **Refresh** e **Clear**, e la pagina mostra quanto è pieno ciascuno.

## Pianificazione

| Impostazione | Effetto |
|---|---|
| Auto Refresh | Aggiorna i cataloghi secondo una pianificazione |
| Frequency | Giornaliera, settimanale o mensile, con giorno e ora. Day of Month va da 1 a 28. Usata solo quando Auto Refresh è attivo e Use CRON Expression è spento |
| Refresh on Startup | Riempie i cataloghi vuoti quando ABM si avvia |
| Use CRON Expression (avanzata) | Sostituisce le opzioni semplici. Usata solo quando Auto Refresh è attivo |
| CRON Expression (avanzata) | Cinque campi: minuto, ora, giorno del mese, mese, giorno della settimana. `0 3 * * 0` parte la domenica alle 3. Compare quando **Use CRON Expression** è attivo. Un'espressione che non si riesce a leggere viene rifiutata al salvataggio |

## Scraping

| Impostazione | Intervallo | Effetto |
|---|---|---|
| Pages to Scrape | da 1 a 50 | Pagine Audible lette per catalogo |
| Max ASINs per Refresh | da 100 a 5000 | Libri presi da Libex a ogni aggiornamento |
| Batch Size | da 10 a 900 | ASIN per richiesta a Libex. Più grande è più veloce e su alcuni sistemi può fallire |

I valori predefiniti stanno nell'app e non li ripeto qui. Apri la pagina per vederli.

## Da tenere presente

Gli aggiornamenti vengono saltati quando Libex non è raggiungibile, e viene scritto nel log una sola volta.
