# Spec 002 — Varaa koko huone

## Tarina

Admin haluaa varata koko pelihuoneen esimerkiksi tapahtumaa varten. Koko huoneen varaus estää yksittäisten pelipisteiden varaamisen samalle ajalle.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Admin varaa koko huoneen | Käyttäjä on kirjautunut sisään ja admin | Käyttäjä ei ole kirjautunut sisään tai ei ole admin |
| Admin peruu koko huoneen varauksen | Käyttäjä on admin, varaus on olemassa eikä ole vielä alkanut | Käyttäjä ei ole admin, varausta ei ole tai varaus on jo alkanut |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 8, 9, 10: adminin huonevarauksen luonti (Application/use case)
- 4: huonevarauksen peruminen ennen alkua (Varaus)

## Hyväksymiskriteerit

Kello on kiinteä ja siirrettävissä. Käyttäjät 1 ja 4 ovat admineja ja käyttäjät 2 ja 3 ovat tavallisia käyttäjiä. Pelipisteet 1–3 ovat olemassa. Testien aukioloajat ovat 07:00–21:00. Jokainen kriteeri ajetaan eristetyllä alkutilalla, jossa ovat vain kyseisen kriteerin Given-osassa mainitut tiedot.

1. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Kello on yli 60 päivää ennen varauspäivää D. Käyttäjällä 2 on pelipisteen 1 varaus päivänä D.
   **When:** Käyttäjä 1 varaa koko huoneen koko päiväksi D, kello 00:00:sta seuraavan päivän kello 00:00:aan.
   **Then:** Varaus hyväksytään aukioloajan ulkopuolisuudesta, yli 4 tunnin kestosta ja yli 60 päivän ennakkoajasta huolimatta. Käyttäjän 2 päällekkäinen varaus merkitään perutuksi. Koko huone varataan käyttäjälle 1 yhtenä varauksena, jonka kohde näkyy vastauksessa. `GET /api/v1/pelihuone/varaukset` palauttaa huonevarauksen yhtenä aktiivisena varauksena ja `GET /api/v1/pelipisteet/1/varaukset` sisältää saman huonevarauksen, mutta ei peruttua pistevarausta. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

2. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Koko huone on vapaana.
   **When:** Käyttäjä 1 varaa koko huoneen 15 minuutiksi aikavälillä 10:00–10:15.
   **Then:** Varaus hyväksytään alle 30 minuutin kestosta huolimatta. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

3. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Käyttäjällä 2 on pelipisteen 1 varaus ajalle 10:30–11:30 ja käyttäjällä 3 on pelipisteen 2 varaus ajalle 11:00–12:00.
   **When:** Käyttäjä 1 varaa koko huoneen ajalle 10:00–11:00.
   **Then:** Käyttäjän 2 osittain päällekkäinen varaus merkitään kokonaan perutuksi ja Application-tulos tunnistaa käyttäjän 2 ilmoituksen vastaanottajaksi. Käyttäjän 3 varaus, joka vain koskettaa uutta varausta kello 11:00:ssa, säilyy varattuna. Ilmoitusviestiä ei lähetetä tässä versiossa. HTTP-vastaus on 200 OK ja sisältää uuden varauksen tiedot.

4. **Given:** Käyttäjä 1 on admin ja hänellä on voimassa oleva koko huoneen varaus ajalle 10:00–11:00. Käyttäjä 2 on kirjautunut sisään tavallisena käyttäjänä.
   **When:** Käyttäjä 2 yrittää varata pelipisteen 1 samalle ajalle.
   **Then:** Pelipisteen varaus hylätään, koska aktiivinen huonevaraus estää sen. HTTP-vastaus on 409 Conflict.

5. **Given:** Käyttäjä 2 on kirjautunut sisään ja on tavallinen käyttäjä.
   **When:** Käyttäjä 2 yrittää varata koko huoneen ajalle 10:00–11:00.
   **Then:** Koko huoneen varaus hylätään, koska käyttäjällä ei ole adminin oikeuksia. HTTP-vastaus on 403 Forbidden ja sisältää virheilmoituksen, ettei käyttäjällä ole riittävästi oikeuksia.

6. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Käyttäjä 4:llä (admin) on koko huoneen varaus ajalle 10:30–11:30.
   **When:** Käyttäjä 1 varaa koko huoneen ajalle 10:00–11:00.
   **Then:** Käyttäjän 4 koko huoneen varaus merkitään kokonaan perutuksi, Application-tulos tunnistaa käyttäjän 4 ilmoituksen vastaanottajaksi ja uusi huonevaraus hyväksytään. HTTP-vastaus on 200 OK ja sisältää uuden varauksen tiedot.

7. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Hänellä on huonevaraus ajalle 10:00–11:00 ja kello on ennen 10:00.
   **When:** Käyttäjä 1 peruu huonevarauksen.
   **Then:** Huonevaraus perutaan eikä se enää näy aktiivisten huonevarausten listauksessa. HTTP-vastaus on 200 OK.

8. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on adminin oikeudet. Hänellä on huonevaraus ajalle 10:00–11:00 ja kello on 10:00 tai myöhemmin.
   **When:** Käyttäjä 1 yrittää perua huonevarauksen.
   **Then:** Peruminen hylätään, koska varaus on jo alkanut. HTTP-vastaus on 409 Conflict.

## Ei-tavoitteet

- Käyttäjän kirjautuminen ja tunnistautuminen
- Käyttäjän roolien hallinta
- Käyttäjän oikeuksien hallinta
- Toivelistan hallinta

## Tehtävät

1. **Domain: varauksen kohde** pelipisteenä tai koko huoneena ja huonevarauksen perumissääntö (sääntö 4). Valmis kun Domain-testit kattavat kohteen sekä perumisen hyväksymisen ennen alkua ja hylkäyksen alkamishetkellä tai sen jälkeen.
2. **Domain: tallennuksen rajapinnat** varaukselle: hae pelipisteen varauspyynnön estävät varaukset ja huonevarauksen aikavälille osuvat aktiiviset varaukset, tallenna uusi varaus ja merkitse ylikirjoitettavat varaukset perutuiksi. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: varaa ja peru koko huone** (säännöt 8–10 ja 4) muistitallennuksella testissä. Valmis kun kriteerit 1–8 menevät läpi use case -testinä ja ilmoituksen vastaanottaja tunnistetaan.
4. **Infrastructure: EF Core + SQLite** -toteutus rajapinnoille ja kello. Valmis kun samat use case -testit menevät läpi SQLitea vasten ja Domain-projektissa ei ole EF-viittausta.
5. **API: reitit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–8 menevät läpi HTTP:llä.
