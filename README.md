# OpenWeather API – Postman

Výukový projekt API testování meteorologických dat pomocí Postmanu a OpenWeather API. Obsahuje původní kolekce požadavků GET a uložené příklady odpovědí.

## Kolekce

| Soubor | Obsah |
| --- | --- |
| [openweathermap-complete.postman_collection.json](collections/openweathermap-complete.postman_collection.json) | Nejúplnější zachovaný export: 9 požadavků a 11 uložených odpovědí. Doporučený výchozí bod. |
| [openweathermap-2323.postman_collection.json](collections/archive/openweathermap-2323.postman_collection.json) | Alternativní export: 9 požadavků, 2 odpovědi. |
| [openweathermap-original.postman_collection.json](collections/archive/openweathermap-original.postman_collection.json) | Původní export: 7 požadavků bez uložených odpovědí. |
| [openweathermap-postmani.postman_collection.json](collections/archive/openweathermap-postmani.postman_collection.json) | Alternativní export: 7 požadavků, 2 odpovědi. |

Zachovány jsou všechny čtyři exporty. Archiv představuje alternativní verze kolekcí, nikoli odlišné produkční systémy.

## Co požadavky pokrývají

- Aktuální počasí a One Call.
- Denní agregace a historická data podle časového razítka.
- Zpětné geokódování a jazykové varianty.
- Varianty souřadnic včetně neobvyklých vstupů vhodných k ověření validace.

## Použití

1. Naimportujte vybraný soubor `.postman_collection.json` do Postmanu.
2. V proměnných kolekce nastavte vlastní hodnotu `OPENWEATHER_API_KEY` pouze lokálně; nesdílejte ji ani ji neexportujte do Gitu.
3. Vyberte požadavek a spusťte jej v rámci svého oprávnění a limitů API.
4. Porovnejte stavový kód, strukturu a hodnoty odpovědi s příslušným uloženým příkladem, pokud existuje.

Dostupnost jednotlivých endpointů závisí na aktuálním API přístupu. Uložené odpovědi jsou historické příklady, nikoli aktuální meteorologická data. Kolekce nebyly při reorganizaci živě spuštěny.

## Mapa původních souborů

| Původní název | Nová cesta |
| --- | --- |
| `API weathers ZD, ZŠ.postman1613_collection.json` | `collections/openweathermap-complete.postman_collection.json` |
| `API weathers ZD, ZŠ.postman2323_collection.json` | `collections/archive/openweathermap-2323.postman_collection.json` |
| `API weathers ZD, ZŠ.postman_collection.json` | `collections/archive/openweathermap-original.postman_collection.json` |
| `API weathers ZD, ZŠ.postmani_collection.json` | `collections/archive/openweathermap-postmani.postman_collection.json` |

## Bezpečnost

API klíč byl z aktuálních exportů nahrazen proměnnou `{{OPENWEATHER_API_KEY}}`. Pokud byl dříve zveřejněn, zneplatněte jej a vygenerujte si nový. Starší commity mohou stále obsahovat původní hodnotu. Necommitujte lokální exporty s vyplněnými klíči.
