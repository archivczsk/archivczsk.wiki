Prvotnú inštaláciu je možné vykonať buď automaticky pomocou inštalačného skriptu (odporúčané) alebo manuálne. Následné aktualizácie sa potom vykonávajú priamo po spustení pluginu v prijímači, ktorý si v pravidelných intervaloch kontroluje dostupnosť novšej verzie a v prípade potreby vyzve na jej inštaláciu.
V nasledujúcich odsekoch bude popísaná automatická inštalácia. Zjednodušený postup ako nainštalovať ArchivCZSK nájdete na stránke [[Manuálna inštalácia]]

# Inštalácia pomocou automatického inštalačného skriptu
Najjednoduchší spôsob inštalácie je pomocou univerzálneho skriptu, ktorý stiahne a nainštaluje poslednú dostupnú verziu. Inštalácia sa vykonáva v príkazovom riadku prijímača, na ktorý sa pripojíte pomocou ssh alebo telnet pripojenia. Pred spustením skriptu skontrolujte, či máte nainštalovaný program `curl`. Ak ho nemáte nainštalovaný, tak pred tým ako budete pokračovať nainštalujte `curl` podľa návodu [[Inštalácia curl]]

Pripojte sa na príkazový riadok vášho prijímača pomocou `ssh` alebo `telnet` a zadajte nasledujúci príkaz:
```
curl -s --insecure https://raw.githubusercontent.com/archivczsk/archivczsk/main/build/archivczsk_installer.sh | sh
```
Sledujte výpisy a ak sa vyskytne nejaká chyba, tak sa ju pokúste vyriešiť. Ak po inštalácii neprebehne automatický reštart grafického rozhrania, tak reštartujte prijímač manuálne.

Pre čo najlepšie využitie ArchivCZSK doporučujeme nainštalovať aj pluginy [[ServiceApp]] a [[SubsSupport]]. Tiež môžete nainštalovať aj vylepšený [exteplayer3](ServiceApp#vylepšený-exteplayer3)
