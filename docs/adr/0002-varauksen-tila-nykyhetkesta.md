# ADR 0002 — Varauksen tila lasketaan nykyhetkestä

**Tila:** hyväksytty · **Päivä:** 2026-11-05

## Tilanne

Varauksella on alkamis- ja päättymisaika. Varauksen tila muuttuu ajan kuluessa: tuleva varaus on aktiivinen ennen alkua ja päättynyt varauksen päättymisajan jälkeen.

Päättynyttä tilaa ei tarvitse tallentaa erikseen tietokantaan. Jos tila tallennetaan, tietokannan arvo voi vanhentua, jos taustaprosessi ei ole vielä päivittänyt sitä. Lisäksi erillinen ajastin tekisi järjestelmästä vaikeammin testattavan ja ylläpidettävän.

## Vaihtoehdot

1. **Tallennetaan kaikki tilat tietokantaan.** Taustaprosessi päivittää varauksen tilan, kun varaus päättyy.
2. **Tallennetaan vain varattu (`Booked`) ja peruttu (`Cancelled`) tila.** Päättynyt tila (`Ended`) päätellään varauksen aikaikkunasta ja nykyhetkestä.
3. **Tallennetaan vain varauksen aikaikkuna.** Kaikki varauksen tilat päätellään aina aikaikkunan, perumisen ja nykyhetken perusteella.

## Päätös

Valitaan vaihtoehto 2.

Tietokantaan tallennetaan vain varattu (`Booked`) ja peruttu (`Cancelled`) tila. Varauksen päättyminen (`Ended`) on laskettu tila, jota ei tallenneta. Nykyhetki annetaan tilan laskemiseen parametrina: esimerkiksi `reservation.StatusAt(now)` palauttaa varauksen tilan ilman järjestelmän kellon suoraa kutsua.

Taustaprosessia, ajastinta tai `BackgroundService`-palvelua ei käytetä varausten päättämiseen. Tallennettu varaus ei muutu vain siksi, että aika kuluu.

## Seuraukset

- Varauksen tila on aina ajantasainen, kun se lasketaan annetun nykyhetken perusteella.
- Domain ei tarvitse tietokantaa tai järjestelmän kelloa tilan laskemiseen.
- Testit voivat käyttää kiinteää kelloa ja siirtää aikaa ilman odottamista.
- Tietokantaan ei tallenneta erillistä päättynyttä tilaa.
- Varausten kyselyissä pitää antaa nykyhetki mukaan, jotta vanhentuneet varaukset voidaan erottaa aktiivisista.
- Aikaikkunaa ei saa muuttaa sen jälkeen, kun varaus on luotu.