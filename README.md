# Počasí v Postmanu · OpenWeather API

Na příkladu Ostravy si vyzkoušíš, jak se ze souřadnic stane požadavek na počasí a jak v odpovědi najdeš teplotu. Hlavní kolekce obsahuje 9 požadavků GET a 11 uložených odpovědí.

## První pokus bez klíče

1. Stáhni [hlavní kolekci](collections/openweathermap-complete.postman_collection.json) přes **Download raw file** na GitHubu.
2. V Postmanu zvol **Import** a vyber stažený soubor.
3. Rozbal **01 · Aktuální počasí · Ostrava** a otevři uložený příklad odpovědi. Pro tento krok nemusíš stisknout **Send**.

V části **Body** najdeš tyto hodnoty z historického příkladu.

| Pole v JSON | Hodnota | Význam |
| --- | --- | --- |
| `name` | Ostrava | Místo, které API přiřadilo souřadnicím |
| `main.temp` | 302,11 K | Teplota v kelvinech. Po odečtení 273,15 vyjde 28,96 °C. |
| `main.humidity` | 58 | Relativní vlhkost v procentech |

## Jak získat aktuální počasí

1. V **Variables** nastav vlastní klíč do místní hodnoty `OPENWEATHER_API_KEY`. Klíč nesdílej ani neukládej do GitHubu.
2. V požadavku **01** otevři **Params**. Parametry `lat` a `lon` určují polohu. Přidej `units` s hodnotou `metric`, pokud chceš teplotu rovnou ve °C.
3. Klepni na **Send**. Při odpovědi **200 OK** zkontroluj město a jednotky. U metrické odpovědi už nic neodečítej.

## Další pokusy

| Číslo | Co ověřit |
| --- | --- |
| 02 | Zpětné geokódování převádí souřadnice na název místa. |
| 03–04 | Porovnej zápis souřadnic s tečkou a čárkou. Jde o různá místa. Pro přesný test použij stejné hodnoty a změň jen oddělovač. I při stavu 200 ověř vrácené souřadnice. |
| 05 | Český popis počasí přes `lang=cz`. Uložený příklad 401 ukazuje problém s přístupem k One Call. |
| 06–08 | Denní souhrny pro konkrétní data. |
| 09 | Historické počasí pro čas zadaný v sekundách od začátku unixové epochy. |

Při **401** ověř místní hodnotu klíče a oprávnění k dané službě. [One Call 3.0](https://openweathermap.org/api/one-call-3) může vyžadovat samostatné předplatné. Pro první pokus stačí [aktuální počasí](https://openweathermap.org/current).

Uložené příklady pocházejí z původních exportů a mohou obsahovat starší adresy nebo parametry. Pro živé volání používej očíslované požadavky v hlavní kolekci.

## Archiv

Tři [starší kolekce](collections/archive/) slouží k porovnání. Pro běžnou práci stačí importovat hlavní kolekci.

<details>
<summary>Původní názvy souborů</summary>

| Původní název | Nová cesta |
| --- | --- |
| `API weathers ZD, ZŠ.postman1613_collection.json` | `collections/openweathermap-complete.postman_collection.json` |
| `API weathers ZD, ZŠ.postman2323_collection.json` | `collections/archive/openweathermap-2323.postman_collection.json` |
| `API weathers ZD, ZŠ.postman_collection.json` | `collections/archive/openweathermap-original.postman_collection.json` |
| `API weathers ZD, ZŠ.postmani_collection.json` | `collections/archive/openweathermap-postmani.postman_collection.json` |

</details>

## Bezpečnost

API klíč byl z aktuálních exportů nahrazen proměnnou `{{OPENWEATHER_API_KEY}}`. Pokud byl dříve zveřejněn, zneplatněte jej a vygenerujte si nový. Starší commity mohou stále obsahovat původní hodnotu. Necommitujte lokální exporty s vyplněnými klíči.
