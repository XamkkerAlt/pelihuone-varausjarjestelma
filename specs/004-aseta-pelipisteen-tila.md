# Spec 004 — Aseta pelipisteen tila

## Tarina

Admin haluaa merkitä pelipisteen rikkinäiseksi tai toimivaksi. Rikkinäinen pelipiste näkyy käyttäjälle saatavuudessa, eikä sitä voi varata.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Aseta pelipiste rikkinäiseksi | Käyttäjä on kirjautunut sisään, on admin ja pelipiste on olemassa | Käyttäjä ei ole kirjautunut sisään, ei ole admin tai pelipistettä ei ole olemassa |
| Aseta pelipiste toimivaksi | Käyttäjä on kirjautunut sisään, on admin ja pelipiste on olemassa | Käyttäjä ei ole kirjautunut sisään, ei ole admin tai pelipistettä ei ole olemassa |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 11: Admin voi asettaa pelipisteen tilaksi "rikki" tai "toimiva" — Pelipiste
- 15: Jos pelipisteellä on tila "rikki", tila palautetaan pelipiste- ja saatavuusvastauksissa — Application/API

## Hyväksymiskriteerit

Käyttäjä 1 on admin ja käyttäjä 2 on tavallinen käyttäjä. Pelipiste 1 on toimiva, pelipiste 2 on rikki ja pelipistettä 999 ei ole olemassa.

1. **Given:** Käyttäjä 1 on kirjautunut sisään ja pelipiste 1 on toimiva.
   **When:** Käyttäjä 1 asettaa pelipisteen 1 tilaksi "rikki".
   **Then:** Pelipisteen tila muuttuu rikkinäiseksi. HTTP-vastaus on 200 OK ja sisältää pelipisteen uuden tilan.
2. **Given:** Käyttäjä 1 on kirjautunut sisään ja pelipiste 2 on rikki.
   **When:** Käyttäjä 1 asettaa pelipisteen 2 tilaksi "toimiva".
   **Then:** Pelipisteen tila muuttuu toimivaksi. HTTP-vastaus on 200 OK ja sisältää pelipisteen uuden tilan.
3. **Given:** Käyttäjä 2 on kirjautunut sisään ja pelipiste 1 on toimiva.
   **When:** Käyttäjä 2 yrittää asettaa pelipisteen 1 tilaksi "rikki".
   **Then:** Toiminto hylätään, koska käyttäjä 2 ei kuulu admin-rooliin. HTTP-vastaus on 403 Forbidden.
4. **Given:** Käyttäjä 1 ei ole kirjautunut sisään.
   **When:** Käyttäjä yrittää asettaa pelipisteen 1 tilaksi "rikki".
   **Then:** Toiminto hylätään. HTTP-vastaus on 401 Unauthorized.
5. **Given:** Käyttäjä 1 on kirjautunut sisään ja kuuluu admin-rooliin.
   **When:** Käyttäjä yrittää muuttaa pelipisteen 999 tilaa.
   **Then:** Toiminto hylätään, koska pelipistettä ei ole olemassa. HTTP-vastaus on 404 Not Found.
6. **Given:** Pelipiste 1:n tila on "rikki".
   **When:** Käyttäjä 2 hakee pelipisteiden saatavuuden reitiltä `GET /api/v1/saatavuus/nyt`.
   **Then:** HTTP-vastaus on 200 OK, ja pelipiste 1 palautetaan tilassa "rikki" (ei vapaana).

## Ei-tavoitteet

- Käyttäjän kirjautuminen ja tunnistautuminen
- Käyttäjän roolien hallinta
- Käyttäjän oikeuksien hallinta
- Pelipisteen varaaminen

## Tehtävät

1. **Domain: Pelipisteen tilan hallinta** (sääntö 11). Valmis kun Domain-testit kriteereille 1–2 ovat vihreät eikä Domain viittaa mihinkään.
2. **Domain: tallennuksen rajapinnat** pelipisteen tilalle: hae pelipisteen tila, tallenna. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: aseta pelipisteen tila** (sääntö 11) muistitallennuksella testissä. Valmis kun kriteerit 1–5 menevät läpi use case -testinä.
4. **Infrastructure: EF Core + SQLite** -toteutus rajapinnoille ja kello. Valmis kun sama use case -testi menee läpi SQLitea vasten ja Domain-projektissa ei ole EF-viittausta.
5. **Application: rikkinäisen pelipisteen näyttäminen saatavuudessa** (sääntö 15) muistitallennuksella testissä. Valmis kun kriteeri 6 menee läpi use case -testinä.
6. **API: reitit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan (`POST /api/v1/pelipisteet/{id}/tila` ja `GET /api/v1/saatavuus/nyt`). Valmis kun kriteerit 1–6 menevät läpi HTTP:llä.
