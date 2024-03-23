Pokiaľ nepoužívate DreamOS, tak niektoré doplnky vyžadujú pre korektné fungovanie nainštalovaný systémový plugin ServiceApp a prehrávač exteplayer3. ServiceApp je systémový plugin, ktorý dokáže nahradiť interný prehrávač zabudovaný do enigma2 iným - konkrétne prehrávačmi gstplayer alebo exteplayer3. Toto využívajú mnohé doplnky, ktoré umožňujú zvoliť, ktorý prehrávač sa má použiť pre samotné prehrávanie obsahu. Dôvod je ten, že s niektorými typmi streamov integrovaný prehrávač nefunguje dobre alebo nefunguje vôbec. Pre iné typy streamov zase nefunguje správne exteplayer3, takže výber správneho prehrávača je vecou pokus-omyl. Je potrebné skúsiť jeden a ak nefunguje, tak druhý. Väčšinou stačí jedno nastavenie pre celý doplnok.

### Inštalácia
Inštaláciu pluginou `ServiceApp` a prehrávača `exteplayer3` je možné spraviť pomocou príkazového riadku zadaním nasledujúceho príkazu:
```
opkg install enigma2-plugin-systemplugins-serviceapp exteplayer3
```

### Vylepšený exteplayer3
**Pre pokročilých používateľov:** Pre prehrávanie obsahu vo formáte MPEG-DASH a obsahu chráneného DRM ochranou je potrebný upravený prehrávač exteplayer3. Rovnako pre sťahovanie obsahu v týchto formátoch je potrebný upravený program ffmpeg. Balíky pre exteplayer3 a ffmpeg sú robené tak, aby fungovali na väčšine distribúcii vrátane veľmi starých ako napr. VTi alebo OpenPLi 6.0.
Balíky si stiahnite a nainštalujte do svojho prijímača. Nahradia vám pôvodné verzie nainštalované z feedu vašej distribúcie.

Odkazy na IPK balíky pre prijímače založené na ARM procesore (všetky s podporou 4k): [exteplayer3](https://github.com/archivczsk/archivczsk/raw/main/build/ipk/exteplayer3_168_armv7ahf.ipk) a [ffmpeg](https://github.com/archivczsk/archivczsk/raw/main/build/ipk/ffmpeg_168_armv7ahf.ipk)

Odkazy na IPK balíky pre prijímače založené na MIPS procesore: [exteplayer3](https://github.com/archivczsk/archivczsk/raw/main/build/ipk/exteplayer3_168_mips32el.ipk) a [ffmpeg](https://github.com/archivczsk/archivczsk/raw/main/build/ipk/ffmpeg_168_mips32el.ipk)
