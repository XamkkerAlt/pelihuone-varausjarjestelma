# Spec 001 — Varaa pelipiste

## Tarina

Käyttäjä haluaa varata pelipisteen.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Varaa pelipiste | Pelipiste on vapaana | Pelipiste ei ole vapaana |
| Peruuta pelipisteen varaus | Varaus on olemassa ja alkamisajankohta ei ole vielä mennyt | Varausta ei ole olemassa tai alkamisajankohta on jo mennyt |


## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 1, 2, 3, 5, 6, 7, 16: varauksen luonti
- 4: varauksen peruminen
## Hyväksymiskriteerit

Kello on kiinteä ja siirrettävissä. Varausta luovissa kriteereissä kello on ennen varauksen alkua, ellei Given-osassa muuta sanota. Testien aukioloajat ovat 07:00–21:00. Jokainen kriteeri ajetaan eristetyllä alkutilalla: käyttäjillä ja varauksilla on vain kyseisen kriteerin Given-osassa mainitut tiedot. Käyttäjät 1 ja 2 ovat tavallisia käyttäjiä. Pelipiste 1 on toimiva, pelipiste 2 on toimiva, pelipiste 3 on rikki, pelipiste 4 on Nintendo Switch 2 ja pelipiste 5 on PlayStation 5. Varauksen tila (vapaa tai varattu) määritellään kunkin kriteerin Given-osassa.

1. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
   **When:** Käyttäjä varaa pelipisteen 1 aikavälille 10:00–12:00.
   **Then:** Pelipiste varataan käyttäjälle 1 ja varaus tallennetaan järjestelmään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

2. **Given:** Käyttäjä 1 on kirjautunut sisään ja pelipiste 2 on käyttäjälle 2 varattu ajalle 10:00–12:00.
    **When:** Käyttäjä 1 yrittää varata pelipisteen 2 aikavälille 10:00–12:00.
   **Then:** Pelipiste varaus hylätään ja käyttäjälle 1 ilmoitetaan virheilmoitus. HTTP-vastaus on 409 Conflict ja sisältää virheilmoituksen, että pelipiste on jo varattu.

3. **Given:** Käyttäjä 1 on kirjautunut sisään ja pelipiste 1 on toimiva ja vapaa varattavaksi. Käyttäjällä 1 on samalle päivälle varaus ajalle 08:00–12:00.
   **When:** Käyttäjä 1 yrittää varata pelipisteen 1 ajalle 13:00–15:00.
   **Then:** Varaus hylätään, koska uuden varauksen kanssa käyttäjän päivän varausten yhteiskesto ylittäisi 4 tuntia. HTTP-vastaus on 409 Conflict.

4. **Given:** Käyttäjä 1 on kirjautunut sisään ja pelipiste 3 on rikki ja vapaa varattavaksi.
   **When:** Käyttäjä 1 yrittää varata pelipisteen 3 ajalle 10:00–12:00.
   **Then:** Pelipiste varaus hylätään ja käyttäjälle 1 ilmoitetaan virheilmoitus. HTTP-vastaus on 409 Conflict ja sisältää virheilmoituksen, että pelipiste on rikki.

5. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on pelipisteen 1 varaus ajalle 10:00–12:00.
   **When:** Käyttäjä 1 peruu pelipisteen 1 varauksen ennen kello 10:00:tä.
   **Then:** Pelipisteen varaus perutaan ja käyttäjälle 1 ilmoitetaan vahvistus. HTTP-vastaus on 200 OK ja sisältää vahvistuksen varauksen perumisesta.

6. **Given:** Käyttäjä 1 on kirjautunut sisään ja hänellä on pelipisteen 1 varaus ajalle 10:00–12:00. Kello on 10:00 tai myöhemmin.
   **When:** Käyttäjä 1 yrittää perua pelipisteen 1 varauksen.
   **Then:** Pelipisteen varauksen peruminen hylätään ja käyttäjälle 1 ilmoitetaan virheilmoitus. HTTP-vastaus on 409 Conflict ja sisältää virheilmoituksen, että varauksen alkamisajankohta on jo mennyt.
7. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole varauksia varauspäivänä ja pelipiste 1 on toimiva ja vapaa.
   **When:** Käyttäjä 1 yrittää varata pelipisteen 1 30 minuutiksi aikavälillä, joka alkaa 60 päivän ja yhden minuutin kuluttua.
   **Then:** Pelipiste varaus hylätään ja käyttäjälle 1 ilmoitetaan virheilmoitus. HTTP-vastaus on 409 Conflict ja sisältää virheilmoituksen, että varauksen alkamisajankohta on liian kaukana tulevaisuudessa. 

8. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
   **When:** Käyttäjä 1 yrittää varata pelipisteen 1 aikavälille 10:00–10:29.
   **Then:** Pelipiste varaus hylätään ja käyttäjälle 1 ilmoitetaan virheilmoitus. HTTP-vastaus on 409 Conflict ja sisältää virheilmoituksen, että varauksen pituus on liian lyhyt.

9. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
   **When:** Käyttäjä 1 yrittää varata pelipisteen 1 aikavälille 10:00–14:01.
   **Then:** Varaus hylätään, koska käyttäjän päivän varausten yhteiskesto ylittäisi 4 tuntia. HTTP-vastaus on 409 Conflict.

10. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 varaa pelipisteen 1 aikavälille 10:00–14:00.
    **Then:** Neljän tunnin varaus hyväksytään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

11. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 varaa pelipisteen 1 aikavälille 10:00–10:30.
    **Then:** Täsmälleen 30 minuutin varaus hyväksytään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

12. **Given:** Käyttäjä 1 on kirjautunut sisään, kello on testissä asetettu kello 10:00:een, hänellä ei ole varauksia varauspäivänä ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 varaa pelipisteen 1 aikavälille 10:00–10:30 päivänä, joka on täsmälleen 60 päivän kuluttua.
    **Then:** Varaus hyväksytään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

13. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 varaa pelipisteen 1 aikavälille 07:00–07:30.
    **Then:** Aukioloajan alkamishetkellä alkava varaus hyväksytään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

14. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 yrittää varata pelipisteen 1 aikavälille 06:59–07:29.
    **Then:** Aukioloaikaa edeltävä varaus hylätään. HTTP-vastaus on 409 Conflict.

15. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 varaa pelipisteen 1 aikavälille 20:30–21:00.
    **Then:** Aukioloajan päättymishetkeen päättyvä varaus hyväksytään. HTTP-vastaus on 200 OK ja sisältää varauksen tiedot.

16. **Given:** Käyttäjä 1 on kirjautunut sisään, hänellä ei ole samalle päivälle muita varauksia ja pelipiste 1 on toimiva ja vapaa.
    **When:** Käyttäjä 1 yrittää varata pelipisteen 1 aikavälille 20:31–21:01.
    **Then:** Aukioloajan päättymisen ylittävä varaus hylätään. HTTP-vastaus on 409 Conflict.

17. **Given:** Kello on ennen 10:00. Käyttäjä 2 on kirjautunut sisään ja pelipisteellä 4 (Nintendo Switch 2) on varaus ajalle 10:00–11:00. Pelipiste 5 (PlayStation 5) on vapaa.
    **When:** Käyttäjä 1 yrittää varata pelipisteen 5 samalle ajalle 10:00–11:00.
    **Then:** Varaus hylätään Nintendo Switch 2:n ja PlayStation 5:n yhtäaikaisen varauksen eston vuoksi. HTTP-vastaus on 409 Conflict.

18. **Given:** Kello on ennen 10:00. Käyttäjä 2 on kirjautunut sisään ja pelipisteellä 5 (PlayStation 5) on varaus ajalle 10:00–11:00. Pelipiste 4 (Nintendo Switch 2) on vapaa.
    **When:** Käyttäjä 1 yrittää varata pelipisteen 4 samalle ajalle 10:00–11:00.
    **Then:** Varaus hylätään Nintendo Switch 2:n ja PlayStation 5:n yhtäaikaisen varauksen eston vuoksi. HTTP-vastaus on 409 Conflict.


## Sääntöjen kattavuus

| Sääntö | Kriteerit |
|--------|-----------|
| 1 — Varaus aukioloaikojen sisällä | 13–16 |
| 2 — Pelipiste on toimiva | 4 |
| 3 — Pelipiste ei ole jo varattu | 2 |
| 4 — Varauksen voi perua ennen sen alkua | 5–6 |
| 5 — Päivän varausten yhteiskesto on enintään 4 tuntia | 3, 9–10 |
| 6 — Varauksen pituus on vähintään 30 minuuttia | 8, 11 |
| 7 — Varaus tehdään enintään 60 päivää etukäteen | 7, 12 |
| 16 — Nintendo Switch 2:ta ja PlayStation 5:tä ei varata samaan aikaan | 17–18 |


## Ei-tavoitteet

- Käyttäjän kirjautuminen ja tunnistautuminen
- Käyttäjän roolien hallinta
- Käyttäjän oikeuksien hallinta
- Toivelistan hallinta



## Tehtävät

1. **Domain: Pelipisteen varaus ja peruminen** (säännöt 1, 2, 4, 6, 7). Valmis kun Domain-testit kriteerien 1, 4–8 ja 10–16 sääntöosille ovat vihreät eikä Domain viittaa mihinkään.
2. **Domain: tallennuksen rajapinnat** varaukselle: hae tunnisteella, hae pelipisteen estävät aktiiviset varaukset, hae käyttäjän päivän varaukset, tallenna, poista. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: varaa pelipiste** (säännöt 1–3, 5–7, 16; use case tarkistaa säännöt 3, 5 ja 16 sekä kutsuu domainia säännöille 1, 2, 6, 7) muistitallennuksella testissä. Valmis kun kriteerit 1–4 ja 7–18 menevät läpi use case -testinä.
4. **Application: peruuta pelipisteen varaus** (sääntö 4) muistitallennuksella testissä. Valmis kun kriteerit 5–6 menevät läpi use case -testinä.
5. **Infrastructure: EF Core + SQLite** -toteutus rajapinnoille ja kello. Valmis kun sama use case -testi menee läpi SQLitea vasten ja Domain-projektissa ei ole EF-viittausta.
6. **API: reitit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–18 menevät läpi HTTP:llä.
