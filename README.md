# RENOVA Simulator News Hub — Public Feed

Public, read-only feed consumed by **RENOVA Simulator News Hub**.

## Get the Android app | Scarica l'app Android

[![RENOVA Simulator News Hub — Sim racing news, all in one place](https://renova-homepage-anteprima.carlobruno78.chatgpt.site/assets/banner.png)](https://play.google.com/store/apps/details?id=com.renovacompetition.simnews&utm_source=github&utm_campaign=renova_growth)

**Independent sim racing news for iRacing and Le Mans Ultimate, in one place.** Read the latest standard news without signing in. Optional annual subscriptions offer ad-free reading (PRO) and access to independent technical reports (FULL).

**Notizie indipendenti di sim racing per iRacing e Le Mans Ultimate.** Consulta le ultime notizie standard senza registrazione. Gli abbonamenti annuali opzionali PRO e FULL aggiungono la lettura senza pubblicità e, con FULL, i report tecnici indipendenti.

[Download / Scarica su Google Play](https://play.google.com/store/apps/details?id=com.renovacompetition.simnews&utm_source=github&utm_campaign=renova_growth) · [RENOVA homepage](https://renova-homepage-anteprima.carlobruno78.chatgpt.site)

Our aim is to help relay documented reports and information to the official iRacing and Le Mans Ultimate support channels, facilitating investigation and resolution of reported issues. RENOVA is independent and does not replace official support.

RENOVA nasce per raccogliere e veicolare informazioni e segnalazioni documentate ai canali ufficiali di supporto di iRacing e Le Mans Ultimate, con l’obiettivo di facilitare l’analisi e la risoluzione dei problemi riscontrati dagli utenti. È un progetto indipendente, non sostituisce i supporti ufficiali.

RENOVA is an independent project and is not affiliated with either simulator's developers.

## Purpose

This repository is the public distribution layer for user-facing news that has been approved for publication.  
The private monitoring/audit repository remains separate and is **not** exposed to the Android application.

## Structure

- `feed/meta.json` — feed version and synchronization metadata
- `feed/index.json` — compact global index
- `feed/iracing.json` — iRacing news feed
- `feed/lmu.json` — Le Mans Ultimate news feed
- `schema/news-feed.schema.json` — JSON schema for published feed entries

## Security boundary

This repository must contain **no secrets**, webhook URLs, API keys, internal audit logs, private diagnostics, or protected/premium content.

The Android app reads this repository as a public source. Paid or restricted content must use a protected backend/API in a later phase.

## Publishing cadence

- Source audit: daily at 09:00 Europe/Rome
- Publication: Tuesday and Friday
- The feed is updated from the same approved publication payload used by the user-facing news pipeline.

