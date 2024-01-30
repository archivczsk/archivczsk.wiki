## Ako napísať nový doplnok
**Tieto informácie sú veľmi stručné a nekompletné**

 Doplnok pre ArchivCZSK je python modul doplnený o niekoľko súborov. Doplnok sa nachádza v adresári <archivczsk_root_dir>/resources/repositories/<repo_name>/<addon_name> kde:
 - `<archivczsk_root_dir>` - adresár, kde je nainštalovaný archivczsk - ***/usr/lib/enigma2/python/Plugins/Extensions/archivCZSK/***
 - `<repo_name>` - názov repozitára - oficiálne doplnky sú v adresári addons
 - `<addon_dir>` - meno adresára doplnku ktorý ideme vytvárať - nesmie v názve obsahovať bodku (.)

 Teoreticky sa doplnok môže volať akokoľvek, no niektoré skripty stále rátajú s istým formátom. Preto je potrebné doplnok uložiť do adresára **plugin_video_xyz**, kde *xyz* je nejaké zmysluplné meno vyjadrujúce o aký doplnok sa jedná. V adresári s doplnkom musia byť nasledujúce súbory:
 - `addon.xml` - popisuje doplnok. Obsahuje informácie pre archivczsk ako meno, id, popis, verziu doplnku, závislosti a informácie ako nájsť rozhranie pre komunikáciu s doplnkom
 - `changelog.txt` - obsahuje zoznam zmien medzi jednotlivými verziami
 - `icon.png` - PNG súbor s logom doplnku o rozmeroch 256x256px
 - `__init__.py` - štandardný inicializačný skript python modulov

 ### Formát súboru addon.xml
 ```xml
 <?xml version='1.0' encoding='utf-8'?>
<addon id="plugin.video.xyz" name="XYZ" version="1.0">
	<requires>
		<import addon="enigma2.archivczsk" version="2.5.0"/>
		<import addon="tools.archivczsk" version="1.17" />
	</requires>
	<extension point="archivczsk.addon.video" import-name="addon" entry-point="main" preload="no"/>
	<extension point="archivczsk.addon.metadata">
		<description lang="en">Addon to access XYZ service</description>
		<description lang="cs">Doplněk pro přístup ke službě XYZ</description>
		<description lang="sk">Doplnok pre prístup k službe XYZ</description>
	</extension>
</addon>
 ```

 Popis jednotlivých sekcií:
- `<addon id="plugin.video.xyz" name="XYZ" version="1.0">`
- - `id` - ID doplnku - musí byť unikátne a zvyčajne je rovnaké ako meno s adresárom, kde sa doplnok nachádza s tým, že znaky **_** sa nahradia znakom **.**
- - `name` - meno doplnku - bude sa zobrazovať v zozname doplnkov
- - `version` - verzia doplnku vo formáte a.b.c alebo a.b
- - `requires` - táto sekcia obsahuje doplnky a ich verzie ktoré sú nutné. Ak nie sú závislosti splnené, tak sa doplnok nespustí/nezinicializuje.
- - `<extension point="archivczsk.addon.video" import-name="addon" entry-point="main" preload="no"/>` - obsahuje popis rozhrania video doplnku (štandardný doplnok):
- - - `import-name` - meno súboru v ktorom sa má hľadať `entry-point` (predvolene: addon)
- - - `entry-point` - meno funkcie, ktorá vráti komunikačné rozhranie doplnku - túto funkciu zavolá archivczsk po inicializácii doplnku (predvolene: main)
- - - `preload` - určuje, či sa má doplnok automaticky zinicializovať pri štarte archivczsk. Predvolene je `no`, čo znamená, že doplnok sa zinicializuje až pri prvom spustení používateľom. Hodnotu `yes` potrebujú doplnky ktoré bežia na pozadí
- - - `<extension point="archivczsk.addon.metadata">` - obsahuje popis doplnku, ktorý sa zobrazí v UI v zozname doplnkov

Nasledujúci odsek ráta s tým, že hodnoty volieb `import-name` a `entry-point` sú predvolené (tzn. `addon` a `main`). Potom v adresári s doplnkom musí byť ešte súbor `addon.py`. V tomto súbore musí byť funkcia `main`, ktorú po inicializácii automaticky zavolá ArchivCZSK. Úlohou tejto funkcie je vrátiť komunikačné rozhranie pomocou ktorého bude ArchivCZSK zadávať príkazy doplnku a ten bude následne vracať obsah, ktorý má ArchivCZSK zobraziť.
Pre zjednodušenie celého rozhrania medzi ArchivCZSK a doplnkami vznikol pomocný doplnok `tools_archivczsk`. Tento doplnok implementuje rozhranie na komunikáciu + rôzne pomocné funkcie aby bolo písanie doplnkov čo najjednoduchšie. Ďalší text predpokladá, že sa `tools_archivczsk` použije ako základ pre nový doplnok.
V tom prípade bude základná kostra v súbore `addon.py` vyzerať nasledovne:
```python
# -*- coding: utf-8 -*-
from tools_archivczsk.contentprovider.archivczsk_provider import ArchivCZSKContentProvider
from .provider import XYZContentProvider

def main(addon):
	cp = XZYContentProvider(addon.settings, data_dir=addon.get_info('data_path'))
	return ArchivCZSKContentProvider(cp, addon)
```
a súbor `provider.py` pre našu imaginárnu službu napr. takto:
```python
# -*- coding: utf-8 -*-
from tools_archivczsk.contentprovider.provider import CommonContentProvider

class XYZContentProvider(CommonContentProvider):
	def __init__(self, settings=None, data_dir=None):
		CommonContentProvider.__init__(self, 'XYZ', settings=settings, data_dir=data_dir)
		# vytvorenie predkonfigurovanej session z requests knižnice podľa nastavení v konfigurácii doplnku
		self.req_session = self.get_requests_session()

	def login(self, silent):
		'''
		Ak je potrebné prihlásenie k nejakej službe, tak je to potrebné spraviť v tejto metóde.
		'''
		return True

	def root(self):
		'''
		Úlohou tejto metódy je vrátiť obsah koreňového adresára doplnku.
		Potom čo užívateľ vyberie ľubovoľnú položku, tak sa zavolá callback zadaný v parametri cmd=
		a predajú sa mu nasledujúce argumenty zadaná ako kľúč=hodnota
		'''
		self.add_dir(self._("Section 1"), cmd=self.list_section, num=1)
		self.add_dir(self._("Section 2"), cmd=self.list_section, num=2)

	def list_section(self, num):
		response = self.req_session.get("https://my_xyz_service/list-section", params={'num': num})
		response_data = response.json()
		self.add_video(response_data['name'], response_data['video_url'])
```
Trieda `CommonContentProvider` je zjednodušene zdokumentovaná priamo v kóde. Taktiež je dobré sa inšpirovať v už existujúcich doplnkoch.
