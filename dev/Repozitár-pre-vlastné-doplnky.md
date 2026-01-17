## Ako vytvoriť repozitár pre vlastné doplnky

Ak máte vlastný doplnok/doplnky, ktoré chcete používať v ArchivCZSK, tak je pre nich potrebné vytvoriť vlastný repozitár. Vlastný doplnok nedávajte do repozitára k ostatným "oficiálnym" doplnkom aby nedochádzalo k problémom s aktualizáciou a aby vaše doplnky neboli označené ako "nepodporované". Rovnako to zabezpečí aj to, aby sa v prípade chýb a pádov z týchto doplnkov neposielali chybové hlásenia do oficiálneho bugs reporting systému.

***Upozornenie: id vašich doplnkov musí byť unikátne naprieč všetkými repozitármi***. Ak budú existovať dva doplnky s rovnakým id, tak nie je definované, ktorý z nich sa reálne načíta.

Repozitár pre ArchivCZSK vytvoríte vytvorením adresára `<repo_name>` v adresári ***<archivczsk_root_dir>/resources/repositories/*** do ktorého umiestnite súbor `addon.xml`
 - `<archivczsk_root_dir>` - adresár, kde je nainštalovaný archivczsk - ***/usr/lib/enigma2/python/Plugins/Extensions/archivCZSK/***
 - `<repo_name>` - ľubovoľný názov - napr. my_xxx_addons

### Formát súboru addon.xml
Podľa postupu vyššie bude súbor umiestnený v `/usr/lib/enigma2/python/Plugins/Extensions/archivCZSK/resources/repositories/my_xxx_addons/addon.xml`
 ```xml
<?xml version="1.0" encoding="UTF-8"?>
<addon id="my_xxx_addons" name="My best repository" version="1.0">
    <extension point="archivczsk.addon.repository">
        <info>https://raw.githubusercontent.com/xxx/archivczsk-doplnky/main/addons.xml</info>
        <datadir>https://raw.githubusercontent.com/xxx/archivczsk-doplnky/main/repo</datadir>
        <authorization>Bearer xxxxxxx</authorization>
    </extension>
</addon>
 ```

Popis jednotlivých sekcií:
- `<addon id="my_unque_id" name="My repo name" version="1.0">`
- - `id` - ID repozitára - musí byť unikátne a zvyčajne je rovnaké ako meno s adresárom repozitára, tzn. rovnaký názov ako <repo_name>
- - `name` - meno repozitára - bude sa zobrazovať v logu
- - `version` - verzia repozitára vo formáte a.b.c alebo a.b
- - `<extension point="archivczsk.addon.repository">` - obsahuje informáciu, že sa jedná o repozitár:
- - - `info` - URL adresa so súborom addons.xml, v ktorom sa nachádza zoznam doplnkov pre tento repozitár + ich aktuálne verzie. Slúži pre aktualizácie doplnkov-
- - - `datadir` - URL adresa, resp. prefix v ktorom sa budú hľadať zip súbory s doplnkami pri ich aktualizácii
- - - `authorization` - hodnota HTTP hlavičky `Authorization`, ktorá sa použije pri aktualizácii (nepovinné)

V prípade, že neuvediete `<info>` kľúč v ***addon.xml***, tak sa repozitár nebude podporovať online aktualizáciu doplnkov. V príklade na tejto stránke je uvedené hostovanie repozitára na github-e, no je možné použiť akékoľvek iné umiestnenie.

**V prípade, že vytvoríte vlastný doplnok prospešný aj pre ostatných, tak zvážte jeho zaradenie do oficiálnych doplnkov. Kontaktujte autorov ArchivCZSK alebo vytvorte pull request v repozitári s [oficiálnymi doplnkami](https://github.com/archivczsk/archivczsk-doplnky).**