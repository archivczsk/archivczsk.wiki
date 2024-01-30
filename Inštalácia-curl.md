## Inštalácia programu **curl**
Program `curl` je univerzálny klient služi na stiahnutie súborov z internetu cez rôzne protokoly. Inštalačný skript ho potrebuje, aby vedel zistiť informácie o poslednej dostupnej verzii ArchivCZSK a následne ju stiahol. Inštaláciu `curl` je potrebné spraviť iba raz pri prvotnej inštalácii ArchivCZSK.
Postup inštalácie závisí na tom, či máte v prijímači systém založený na IPK balíkoch (väčšina bežných distribúcii) alebo na DEB balíkoch (DreamOS na prijímačoch Dreambox). Pripojte sa na príkazový riadok vášho prijímača pomocou `ssh` alebo `telnet` a zadajte nasledujúci príkaz:

### Systém založený na IPK balíkoch
```
opkg update && opkg install curl
```

### Systém založený na DEB balíkoch (DreamOS)
```
apt-get update && apt-get install curl
```
Sledujte výpisy či nedošlo k nejakej chybe a ak áno, tak sa ju pokúste vyriešiť.
