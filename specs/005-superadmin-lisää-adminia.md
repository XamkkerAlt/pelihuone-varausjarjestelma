# Spec 005 — Superadmin lisää adminin
## Tarina

Superadmin haluaa antaa käyttäjälle adminin oikeudet. Superadminilla on oikeus muuttaa käyttäjän roolia.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekeminen

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Anna käyttäjälle adminin oikeudet | Käyttäjä on kirjautunut sisään, on superadmin ja kohdekäyttäjä on olemassa | Käyttäjä ei ole kirjautunut sisään, ei ole superadmin tai kohdekäyttäjää ei ole olemassa |


## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 13: Superadmin voi lisätä uusia admineja — Käyttäjä

## Hyväksymiskriteerit


Käyttäjä 1 on superadmin, käyttäjä 2 on tavallinen käyttäjä ja käyttäjä 3 on admin. Käyttäjää 999 ei ole olemassa.

1. **Given:** Käyttäjä 1 on kirjautunut sisään ja käyttäjä 2 on tavallinen käyttäjä.
   **When:** Käyttäjä 1 antaa käyttäjälle 2 adminin oikeudet.
   **Then:** Käyttäjä 2:n rooliksi asetetaan admin. HTTP-vastaus on 200 OK ja sisältää käyttäjän uuden roolin.
2. **Given:** Käyttäjä 3 on kirjautunut sisään ja käyttäjä 3 on admin.
   **When:** Käyttäjä 3 yrittää antaa käyttäjälle 2 adminin oikeudet.
   **Then:** Toiminto hylätään, koska käyttäjä 3 ei ole superadmin. HTTP-vastaus on 403 Forbidden ja sisältää virheilmoituksen, ettei käyttäjällä ole riittävästi oikeuksia.
3. **Given:** Käyttäjä 2 ei ole kirjautunut sisään.
   **When:** Käyttäjä yrittää antaa käyttäjälle 3 adminin oikeudet.
   **Then:** Toiminto hylätään. HTTP-vastaus on 401 Unauthorized.
4. **Given:** Käyttäjä 1 on kirjautunut sisään ja käyttäjä 1 on superadmin.
   **When:** Käyttäjä 1 yrittää antaa käyttäjälle 999 adminin oikeudet.
   **Then:** Toiminto hylätään. HTTP-vastaus on 404 Not Found.

   



## Ei-tavoitteet

- Käyttäjän kirjautuminen ja tunnistautuminen
- Pelipisteiden tilan hallinta



## Tehtävät

1. **Domain: käyttäjän roolin muuttaminen** (sääntö 13). Valmis kun superadminin oikeus lisätä adminia on mallinnettu eikä Domain viittaa mihinkään.
2. **Domain: tallennuksen rajapinnat** käyttäjälle: hae käyttäjä, muuta käyttäjän roolia ja tallenna. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: anna adminin oikeudet** (sääntö 13) muistitallennuksella testissä. Valmis kun kriteerit 1–4 menevät läpi use case -testinä.
4. **Infrastructure: EF Core + SQLite** -toteutus rajapinnoille ja kello. Valmis kun sama use case -testi menee läpi SQLitea vasten ja Domain-projektissa ei ole EF-viittausta.
5. **API: reitit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–4 menevät läpi HTTP:llä.
