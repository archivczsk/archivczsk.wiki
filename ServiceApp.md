Mnohé doplnky vyžadujú pre korektné fungovanie nainštalovaný systémový plugin ServiceApp a prehrávač exteplayer3. ServiceApp je systémový plugin, ktorý dokáže nahradiť interný prehrávač zabudovaný do enigma2 iným - konkrétne prehrávačmi gstplayer alebo exteplayer3. Toto využívajú mnohé doplnky, ktoré umožňujú zvoliť, ktorý prehrávač sa má použiť pre samotné prehrávanie obsahu. Dôvod je ten, že s niektorými typmi streamov integrovaný prehrávač nefunguje dobre alebo nefunguje vôbec. Exteplayer3 je priamo súčasťou doplnkov pre ArchivCZSK, no bez nainštalovaného `ServiceApp` ho nie je možné použiť.

### Inštalácia
Inštaláciu pluginou `ServiceApp` je možné spraviť pomocou príkazového riadku zadaním nasledujúceho príkazu:
```
opkg install enigma2-plugin-systemplugins-serviceapp
```
Pokiaľ máť Dreambox s originál DreamOS, tak ServiceApp pre tieto prijímače je k dispozícii tu: https://github.com/Blacker91/exteplayer3-dreamos/

