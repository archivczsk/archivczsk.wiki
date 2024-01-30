Pokiaľ nepoužívate DreamOS, tak niektoré doplnky vyžadujú pre korektné fungovanie nainštalovaný systémový plugin ServiceApp a prehrávač exteplayer3. ServiceApp je systémový plugin, ktorý dokáže nahradiť interný prehrávač zabudovaný do enigma2 iným - konkrétne prehrávačmi gstplayer alebo exteplayer3. Toto využívajú mnohé doplnky, ktoré umožňujú zvoliť, ktorý prehrávač sa má použiť pre samotné prehrávanie obsahu. Dôvod je ten, že s niektorými typmi streamov integrovaný prehrávač nefunguje dobre alebo nefunguje vôbec. Pre iné typy streamov zase nefunguje správne exteplayer3, takže výber správneho prehrávača je vecou pokus-omyl. Je potrebné skúsiť jeden a ak nefunguje, tak druhý. Väčšinou stačí jedno nastavenie pre celý doplnok.

### Inštalácia
Inštaláciu pluginou `ServiceApp` a prehrávača `exteplayer3` je možné spraviť pomocou príkazového riadku zadaním nasledujúceho príkazu:
```
opkg install enigma2-plugin-systemplugins-serviceapp exteplayer3
```

### Vylepšený exteplayer3
**Pre pokročilých používateľov:** Prehrávač exteplayer3 dostupný v čase vydania tejto verzie vo feedoch distribúcii má problém s ukončovaním čo spomaľuje prepínanie a taktiež nie vo všetkých distribúciách podporuje formát MPEG-DASH. Kto má tieto problémy, tak môže vyskúšať upravenú verziu ktorá tieto problémy rieši. Je dostupná len pre prijímače s podporou 4k založené na ARM procesoroch.
Samotný IPK balík nájdete [na tomto odkaze](https://github.com/archivczsk/archivczsk/raw/main/build/ipk/exteplayer3_68+gitr131+57de2a4-r0_armv7ahf-neon.ipk). Stiahnite ho a nainštalujte do svojho prijímača.
