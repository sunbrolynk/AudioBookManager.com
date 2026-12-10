---
title: Discover-indstillinger
description: Tidsplan for opdatering og grænser for scraping af Discover-katalogerne.
---

**Settings > Discover** styrer, hvordan [Discover](/da/using/discover/)-katalogerne bliver fyldt.

## Opdatering og katalogstatus

Hvert katalog (New Releases, Coming Soon, Audible Best, Recommended) har sin egen knap til **Refresh** og **Clear**, og siden viser, hvor fyldt hvert er.

## Tidsplan

| Indstilling | Virkning |
|---|---|
| Auto Refresh | Opdatér kataloger efter en tidsplan |
| Frequency | Dagligt, ugentligt eller månedligt, med dag og klokkeslæt. Day of Month er 1 til 28. Bruges kun, mens Auto Refresh er slået til og Use CRON Expression er slået fra |
| Refresh on Startup | Fyld tomme kataloger, når ABM starter |
| Use CRON Expression (advanced) | Erstatter de simple muligheder. Bruges kun, mens Auto Refresh er slået til |
| CRON Expression (advanced) | Fem felter: minut, time, dag i måneden, måned, ugedag. `0 3 * * 0` kører om søndagen kl. 3. Vises, mens **Use CRON Expression** er slået til. Et udtryk, der ikke kan læses, afvises, når du gemmer |

## Scraping

| Indstilling | Interval | Virkning |
|---|---|---|
| Pages to Scrape | 1 til 50 | Audible-sider, der bliver læst pr. katalog |
| Max ASINs per Refresh | 100 til 5000 | Bøger, der bliver hentet fra Libex pr. opdatering |
| Batch Size | 10 til 900 | ASIN'er pr. Libex-request. Større er hurtigere og kan fejle på nogle systemer |

Standarderne bor i appen og bliver ikke gentaget her. Åbn siden for at se dem.

## Faldgruber

Opdateringer springes over, når Libex ikke kan nås, og det logges én gang.
