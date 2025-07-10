Pokiaľ nepoužívate DreamOS, tak niektoré doplnky vyžadujú pre korektné fungovanie nainštalovaný systémový plugin ServiceApp a prehrávač exteplayer3. ServiceApp je systémový plugin, ktorý dokáže nahradiť interný prehrávač zabudovaný do enigma2 iným - konkrétne prehrávačmi gstplayer alebo exteplayer3. Toto využívajú mnohé doplnky, ktoré umožňujú zvoliť, ktorý prehrávač sa má použiť pre samotné prehrávanie obsahu. Dôvod je ten, že s niektorými typmi streamov integrovaný prehrávač nefunguje dobre alebo nefunguje vôbec. Pre iné typy streamov zase nefunguje správne exteplayer3, takže výber správneho prehrávača je vecou pokus-omyl. Je potrebné skúsiť jeden a ak nefunguje, tak druhý. Väčšinou stačí jedno nastavenie pre celý doplnok.

### Inštalácia
Inštaláciu pluginou `ServiceApp` a prehrávača `exteplayer3` je možné spraviť pomocou príkazového riadku zadaním nasledujúceho príkazu:
```
opkg install enigma2-plugin-systemplugins-serviceapp exteplayer3
```

### Vylepšený exteplayer3
Pre prehrávanie obsahu vo formáte MPEG-DASH a obsahu chráneného DRM ochranou je potrebný upravený prehrávač exteplayer3. Rovnako pre sťahovanie obsahu v týchto formátoch je potrebný upravený program ffmpeg.
ArchivCZSK automaticky kontroluje, či je vo vašom prijímači nainštalovaná najnovšia dostupná verzia prehrávača exteplayer3 a ak nie, tak vám vám automaticky ponúkne jej inštaláciu. Balíky pre exteplayer3 a ffmpeg sú robené tak, aby fungovali na väčšine distribúcii vrátane veľmi starých ako napr. VTi alebo OpenPLi 6.0.

**Pre pokročilých používateľov:**
Ak chcete previesť inštaláciu manuálne, tak najnovšie inštalačné balíky nájdete na po kliknutí na [TENTO ODKAZ](https://github.com/skyjet18/exteplayer3/tree/master/ipk)
