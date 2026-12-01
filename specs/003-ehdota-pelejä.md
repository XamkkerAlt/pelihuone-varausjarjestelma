# Spec 003 — Lisää peli toivelistalle
## Tarina

Käyttäjä haluaa ehdottaa peliä pelihuoneen toivelistalle. Admin voi tarkastella ja poistaa toivelistan ehdotuksia.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Lisää peliehdotus | Käyttäjä on kirjautunut sisään eikä ole jo ehdottanut samaa peliä | Käyttäjä ei ole kirjautunut sisään tai on jo ehdottanut saman pelin |
| Poista oma peliehdotus | Käyttäjä on kirjautunut sisään ja ehdotus kuuluu hänelle | Käyttäjä ei ole kirjautunut sisään tai ehdotus kuuluu toiselle käyttäjälle |
| Poista käyttäjän peliehdotus | Käyttäjä on admin | Käyttäjä ei ole admin |


## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 17: Käyttäjä voi poistaa vain oman peliehdotuksensa — Peliehdotus
- 18: Admin voi poistaa minkä tahansa peliehdotuksen — Peliehdotus
- 19: Käyttäjä voi lisätä saman pelin toivelistalle enintään kerran; eri käyttäjät voivat ehdottaa samaa peliä erikseen — Application/use case

## Hyväksymiskriteerit

Käyttäjä 1 on admin ja käyttäjä 2 on tavallinen käyttäjä. Käyttäjä 2 ei ole vielä ehdottanut peliä ”Peli A” eikä peliä ”Peli B”.

1. **Given:** Käyttäjä 2 on kirjautunut sisään.
   **When:** Käyttäjä 2 lisää peliehdotuksen ”Peli A”.
   **Then:** Ehdotus lisätään käyttäjän 2 toivelistalle. HTTP-vastaus on 200 OK ja sisältää ehdotuksen tiedot.
2. **Given:** Käyttäjä 2 ei ole kirjautunut sisään.
   **When:** Käyttäjä yrittää lisätä peliehdotuksen ”Peli B”.
   **Then:** Toiminto hylätään. HTTP-vastaus on 401 Unauthorized.
3. **Given:** Käyttäjä 2 on kirjautunut sisään ja on lisännyt peliehdotuksen ”Peli A” toivelistalle.
   **When:** Käyttäjä 2 poistaa oman peliehdotuksensa.
   **Then:** Ehdotus poistetaan toivelistalta. HTTP-vastaus on 200 OK ja sisältää vahvistuksen poistamisesta.
4. **Given:** Käyttäjä 2 on kirjautunut sisään ja käyttäjä 1 on lisännyt peliehdotuksen ”Peli B” toivelistalle.
   **When:** Käyttäjä 2 yrittää poistaa käyttäjän 1 peliehdotuksen sen tunnisteella.
   **Then:** Poisto hylätään, koska ehdotus kuuluu toiselle käyttäjälle. HTTP-vastaus on 403 Forbidden.
5. **Given:** Käyttäjä 1 on kirjautunut sisään ja käyttäjä 2 on lisännyt peliehdotuksen ”Peli B” toivelistalle.
   **When:** Käyttäjä 1 poistaa käyttäjän 2 peliehdotuksen.
   **Then:** Ehdotus poistetaan toivelistalta. HTTP-vastaus on 200 OK.
6. **Given:** Käyttäjä 2 on kirjautunut sisään ja on jo lisännyt peliehdotuksen ”Peli A”.
   **When:** Käyttäjä 2 yrittää lisätä peliehdotuksen ”Peli A” uudelleen.
   **Then:** Lisäys hylätään, koska käyttäjä on jo ehdottanut saman pelin. HTTP-vastaus on 409 Conflict.


   



## Ei-tavoitteet

- Käyttäjän kirjautuminen ja tunnistautuminen
- Käyttäjän roolien hallinta
- Käyttäjän oikeuksien hallinta
- Varausten hallinta
- Pelin lisääminen varsinaiseen pelilistaan



## Tehtävät

1. **Domain: Peliehdotus ja poistamisen säännöt** (säännöt 17–18). Valmis kun Domain-testit osoittavat, että käyttäjä voi poistaa oman ehdotuksensa mutta ei toisen käyttäjän ehdotusta, ja admin voi poistaa ehdotuksen; Domain ei viittaa mihinkään.
2. **Domain: tallennuksen rajapinnat** peliehdotukselle: hae tunnisteella, hae käyttäjän saman pelin ehdotus, tallenna ja poista ehdotus. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: lisää peliehdotus** (sääntö 19) muistitallennuksella testissä. Valmis kun kriteerit 1, 2 ja 6 menevät läpi use case -testinä.
4. **Application: poista oma peliehdotus** (sääntö 17) muistitallennuksella testissä. Valmis kun kriteerit 3–4 menevät läpi use case -testinä.
5. **Application: admin poistaa peliehdotuksen** (sääntö 18) muistitallennuksella testissä. Valmis kun kriteeri 5 menee läpi use case -testinä.
6. **Infrastructure: EF Core + SQLite** -toteutus rajapinnoille. Valmis kun samat use case -testit menevät läpi SQLitea vasten ja Domain-projektissa ei ole EF-viittausta.
7. **API: reitit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–6 menevät läpi HTTP:llä.
