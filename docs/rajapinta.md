# Rajapinta — pelihuoneen varausjärjestelmä

## Versio

Kaikki reitit polun `api/v1` alla. Rikkova muutos (kenttä katoaa tai vaihtaa nimeä) on uusi versio, ei hiljainen muutos.

## Reitit

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| POST `pelipisteet/{id}/varaukset` | Luo varaus pelipisteelle | Käyttäjä |
| DELETE `pelipisteet/{id}/varaukset/{varausId}` | Poista varaus pelipisteeltä | Käyttäjä (oma varaus) tai admin (käyttäjän varaus) |
| POST `pelihuone/varaukset` | Luo varaus koko huoneelle | Admin |
| DELETE `pelihuone/varaukset/{varausId}` | Poista ennen alkua oleva varaus koko huoneelta | Admin |
| POST `pelipisteet/{id}/tila` | Aseta pelipisteen tilaksi "toimiva" tai "rikki" | Admin |
| GET `pelipisteet` | Listaa pelipisteet | Kaikki |
| GET `pelipisteet/{id}` | Yksi pelipiste | Kaikki |
| GET `pelipisteet/{id}/varaukset` | Listaa pelipisteen varaukset | Kaikki |
| GET `pelihuone/varaukset` | Listaa koko huoneen varaukset | Kaikki |
| GET `pelipisteet/{id}/tila` | Hakee pelipisteen tilan | Kaikki |
| GET `saatavuus/nyt` | Kertoo pelipisteiden saatavuuden juuri nyt | Kaikki |
| GET `saatavuus/paiva/{paiva}` | Kertoo päivän saatavuuden pelipisteittäin (`YYYY-MM-DD`) | Kaikki |
| POST `toivelista` | Lisää peliehdotus | Käyttäjä |
| DELETE `toivelista/{ehdotusId}` | Poistaa peliehdotuksen | Käyttäjä (oma ehdotus) tai admin (mikä tahansa ehdotus) |
| GET `toivelista` | Listaa peliehdotukset | Kaikki |
| POST `kayttajat/{kayttajaId}/admin-oikeudet` | Anna käyttäjälle adminin oikeudet | Superadmin |
| POST `pelit` | Lisää peli varsinaiseen pelilistaan | Admin |
| POST `uutiset` | Lisää uutinen etusivulle | Admin |
| POST `kirjautumiskoodit` | Pyytää kirjautumiskoodin sähköpostiin | Kaikki |
| POST `istunnot` | Vahvistaa kirjautumiskoodin, luo tarvittaessa käyttäjän ja kirjautuu sisään | Kaikki |
| DELETE `istunnot/nykyinen` | Kirjaa nykyisen käyttäjän ulos | Kirjautunut käyttäjä |

Sarake kertoo, kenelle reitti on tarkoitettu.

Varaus sisältää tunnisteen, kohteen (pelipisteen tunniste tai koko huone), aikavälin, varaajan tunnisteen ja näyttönimen sekä tilan.

## Istunto

Onnistunut `POST /api/v1/istunnot` palauttaa satunnaisen istuntotunnisteen. Asiakas lähettää tunnisteen kirjautumista vaativissa pyynnöissä otsakkeessa `Authorization: Bearer <istuntotunniste>`. Tunniste on palvelimelle tallennettava tunniste, jota asiakas ei tulkitse; se ei ole JWT. API tunnistaa käyttäjän istunnon perusteella, eikä käyttäjää valita pyyntöön erillisellä käyttäjätunnistekentällä. Istunto vanhenee 24 tunnissa luomisestaan. `DELETE /api/v1/istunnot/nykyinen` mitätöi vain nykyisen istunnon.

`POST /api/v1/kirjautumiskoodit` hyväksyy sähköpostiosoitteen. Onnistunut pyyntö palauttaa `200 OK` -vastauksen samalla tavalla riippumatta siitä, onko osoitteella jo käyttäjätili; vastauksesta ei voi päätellä tilin olemassaoloa. Samalle sähköpostille sallitaan enintään kolme pyyntöä missä tahansa liukuvassa 15 minuutissa. Sähköpostin domainin on oltava täsmälleen `xamk.fi`, kirjainkoosta riippumatta.

`POST /api/v1/istunnot` hyväksyy sähköpostiosoitteen ja kuusinumeroisen kirjautumiskoodin. Koodi on voimassa 10 minuuttia, vain uusin koodi kelpaa ja sitä voi käyttää kerran. Viisi väärää vahvistusyritystä mitätöi koodin. Käyttäjä luodaan vasta onnistuneen vahvistuksen yhteydessä, jos osoitteella ei ole vielä käyttäjää.

## Kentät sanoina

Vastauksessa on nämä kentät, **ei muita**. Domain-oliota ei palauteta sellaisenaan.
Kirjautuneen käyttäjän tiedot tulevat istunnosta; niitä ei lähetetä syötekenttinä.

| Reitti | Sisään | Ulos |
|--------|--------|------|
| Luo varaus pelipisteelle | aikaväli (alku, loppu) | varaus (tunniste, kohde, aikaväli, varaaja, tila) |
| Poista varaus pelipisteeltä | — (tunnisteet polussa) | — |
| Luo varaus koko huoneelle | aikaväli (koko päivän varauksessa 00:00–seuraavan päivän 00:00) | varaus (tunniste, kohde, aikaväli, varaaja, tila) |
| Poista varaus koko huoneelta | — (tunniste polussa) | — |
| Aseta pelipisteen tilaksi "toimiva" tai "rikki" | tila | tunniste, tila |
| Listaa pelipisteet | — | pelipisteet (tunniste, nimi, tyyppi, tila, numero) |
| Yksi pelipiste | — (tunniste polussa) | tunniste, nimi, tyyppi, tila, numero |
| Listaa pelipisteen varaukset | sivu, sivukoko | sivu, sivukoko, kokonaismäärä, aktiiviset varaukset (sisältää aikavälille osuvat huonevaraukset) |
| Listaa koko huoneen varaukset | sivu, sivukoko | sivu, sivukoko, kokonaismäärä, aktiiviset huonevaraukset |
| Hakee pelipisteen tilan | — (tunniste polussa) | tila |
| Saatavuus nyt | — | pelipisteet (tunniste, nimi, tyyppi, tila, vapaana nyt, mahdollisen estävän varauksen päättymisaika) |
| Päivän saatavuus | — (`paiva` polussa, `YYYY-MM-DD`) | päivä, aukioloaika, pelipisteet (tunniste, nimi, tyyppi, tila, varatut aikavälit) |
| Lisää peliehdotus | pelin nimi | tunniste, nimi, tekijä |
| Poista peliehdotus | — (tunniste polussa) | — |
| Listaa peliehdotukset | sivu, sivukoko | sivu, sivukoko, kokonaismäärä, peliehdotukset (tunniste, nimi, tekijä) |
| Pyytää kirjautumiskoodin | sähköposti | — (200 OK; sama tulos riippumatta käyttäjätilin olemassaolosta) |
| Vahvistaa koodin ja kirjautuu sisään | sähköposti, kuusinumeroinen kirjautumiskoodi | istuntotunniste |
| Kirjaa nykyisen käyttäjän ulos | — | — |
| Antaa käyttäjälle adminin oikeudet | — (käyttäjän tunniste polussa) | tunniste, näyttönimi, rooli |
| Lisää peli varsinaiseen pelilistaan | nimi, alustat | tunniste, nimi, alustat |
| Lisää uutinen etusivulle | otsikko, sisältö | tunniste, otsikko, sisältö, julkaistu |

Sähköpostiosoitetta, kirjautumiskoodia tai koodin tiivistettä ei palauteta missään vastauksessa. Kirjautumaton käyttäjä näkee saatavuuden ja pelipisteiden tilan, mutta ei varaajien nimiä.


## Virheet

| Tilanne | Koodi | Miksi |
|---------|-------|-------|
| Pyyntö puuttuu vaaditun kentän tai kentän syntaksi/tyyppi on virheellinen | 400 Bad Request | Pyyntöä ei voi käsitellä annetussa muodossa. |
| Kirjautuminen puuttuu tai istunto/kirjautumiskoodi on virheellinen, vanhentunut, käytetty tai mitätöity | 401 Unauthorized | Pyyntö ei sisällä voimassa olevaa tunnistautumista. |
| Käyttäjällä ei ole vaadittua roolia tai oikeutta, tai hän yrittää poistaa toisen käyttäjän toivelistakohteen | 403 Forbidden | Käyttäjä on tunnistettu, mutta ei saa tehdä toimintoa. |
| Pyydetty pelipiste, varaus tai käyttäjä ei ole olemassa | 404 Not Found | Tunniste ei osu olemassa olevaan resurssiin. |
| Pyyntö on muodoltaan kelvollinen, mutta domain-sääntö tai nykyinen tila estää sen | 409 Conflict | Esimerkiksi päällekkäinen varaus, rikkinäinen pelipiste, varausrajan tai aukioloajan rikkominen, liian lyhyt/pitkä tai liian kauas ajoitettu varaus, jo alkaneen varauksen peruminen, Switch 2:n ja PlayStation 5:n yhtäaikainen varaus tai sähköpostin domain, joka ei ole `xamk.fi`. |
| Sähköpostille on tehty jo kolme kirjautumiskoodipyyntöä liukuvassa 15 minuutin jaksossa | 429 Too Many Requests | Pyyntökiintiö on täynnä; uutta koodia ei luoda eikä lähetetä. |

Tässä versiossa ei käytetä 422 Unprocessable Content -koodia. Sääntövirhe on use casen paluuarvo, ei poikkeus; API muuntaa sen tässä taulukossa määritellyksi statuskoodiksi ja virheviestiksi. Poikkeus jää yllätyksille: tietokanta ei vastaa.

## Paginaatio

Varauslistat (`GET pelipisteet/{id}/varaukset` ja `GET pelihuone/varaukset`) sekä toivelista (`GET toivelista`) palautetaan sivuina: `sivu`, `sivukoko` ja `kokonaismäärä`. Sivukoon oletus on 20 ja enimmäisarvo 100.

Pelipisteiden listausta (`GET pelipisteet`) ja saatavuusreittejä (`GET saatavuus/nyt`, `GET saatavuus/paiva/{paiva}`) ei sivuteta, koska pelihuoneessa on vain pieni kiinteä määrä pelipisteitä ja koko tilan tilanne halutaan nähdä yhdellä kutsulla.
