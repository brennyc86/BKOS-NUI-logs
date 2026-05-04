# BKOS-NUI Foutlogboek

Privé repository voor automatische foutrapporten van de BKOS-NUI boordcomputer.

## Toegang

| Rol | Schrijven | Lezen |
|-----|-----------|-------|
| BKOS-NUI firmware | ✅ via write-only PAT | ❌ |
| Eigenaar (brennyc86) | ✅ | ✅ |
| Claude (in sessie eigenaar) | - | ✅ via GitHub |

## Privacy

De boordcomputer stuurt alleen foutrapporten als **Foutrapportage** is ingeschakeld in CONFIG → Systeem. Standaard: uitgeschakeld.

Wat er wordt opgeslagen:
- Fouttype en bericht
- Firmware versie
- Uptime en vrij geheugen
- Actief scherm / app (geen persoonlijke gegevens)
- Een geanonimiseerde device ID (SHA-256 van MAC-adres, niet omkeerbaar)

Wat er **niet** wordt opgeslagen:
- GPS-positie of locatiegegevens
- Bootnaam of eigenaarsnaam
- WiFi-netwerknaam of wachtwoord
- IO-kanaalnamen of apparaatnamen

## Token beveiliging

De firmware gebruikt een **fine-grained Personal Access Token** met uitsluitend:
- `issues: write` op deze repository

Als de token wordt gecompromitteerd: de aanvaller kan alleen nieuwe issues aanmaken in deze privé repo, niet lezen.

## Logformaat versie

Huidige versie: **1**  
Velden kunnen worden uitgebreid zonder achterwaartse incompatibiliteit.

## Issues bekijken

Ga naar: `https://github.com/brennyc86/BKOS-NUI-logs/issues`  
Filter op label: `automatisch`, `onbeoordeeld`, `opgelost`
