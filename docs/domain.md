# Domain — pelihuoneen varausjärjestelmä

Taktinen DDD-kuvaus: sanasto, käsitteet, säännöt paikkoineen. Ei bounded contexteja, ei domain-eventtejä.

## Sanasto

Asiakkaan sanat. Sama sana koodissa.

| Sana | Koodissa | Yksi lause |
|------|----------|------------|
| Käyttäjä | User | Käyttäjä on järjestelmän käyttöoikeudet omaava henkilö |
| Admin | Admin | Admin on järjestelmän käyttöoikeudet omaava henkilö, jolla on lisäoikeuksia |
| Superadmin | SuperAdmin | Superadmin on järjestelmän käyttöoikeudet omaava henkilö, jolla on lisäoikeuksia ja joka voi lisätä uusia admineja |
| Pelipiste | GameStation | Pelipiste on yksi pelihuoneen laitteista, joko tietokone tai konsoli |
| Varaus | Reservation | Varaus on käyttäjän tekemä varaus tietylle aikavälille joko pelipisteelle tai koko pelihuoneelle |
| Tila | Status | Tila on pelipisteen tila, joko "toimiva" tai "rikki" |
| Aikaikkuna | TimeWindow | Aikaikkuna on varauksen alkamis- ja päättymisaika |
| Sähköposti | Email | Sähköposti on käyttäjän tunnistamiseen käytettävä osoite |
| Kirjautumiskoodi | LoginCode | Kirjautumiskoodi on sähköpostiin lähetettävä kertakäyttöinen vahvistuskoodi |
| Istunto | DeviceSession | Istunto on tunnistettu käyttäjä ja palvelimelle tallennettu kirjautumistunniste |
| Aukioloaika | OpeningHours | Aukioloaika on pelihuoneen aukioloaika, jolloin varauksia voi tehdä |
| Toivelista | Wishlist | Toivelista on käyttäjien tekemien peliehdotusten kokoelma |
| Peliehdotus | GameSuggestion | Peliehdotus on käyttäjän toivelistalle lisäämä pelin nimi, jolla on oma tunniste ja tekijä |
| Peli | Game | Peli on varsinaiseen pelilistaan kuuluva PlayStation- ja/tai Nintendo Switch -peli |
| Uutinen | NewsPost | Uutinen on adminin etusivulle lisäämä tiedote |

## Käsitteet

- **Käyttäjä**: tunniste, näyttönimi, sähköposti, rooli (käyttäjä, admin, superadmin)
- **Pelipiste**: tunniste, nimi, tyyppi (tietokone, konsoli), tila (toimiva, rikki), numero
- **Varaus**: tunniste, käyttäjä, kohde (pelipiste tai koko pelihuone), aikaikkuna, tila (varattu, peruttu, päättynyt)
- **Kirjautumiskoodi**: sähköposti, suolattu tiiviste, luontihetki, epäonnistuneiden vahvistusten määrä ja käytetty/mitätöity-tila
- **Istunto**: tunniste, käyttäjä ja luontihetki
- **Peliehdotus**: tunniste, pelin nimi, tekijä (käyttäjä)
- **Peli**: tunniste, nimi, alustat (PlayStation, Nintendo Switch); yksi peli voi liittyä yhteen tai molempiin alustoihin
- **Uutinen**: tunniste, otsikko, sisältö, julkaisuhetki

## Invariantit

Paikan ratkaisee kysymys: *mitä tietoa tarkistus tarvitsee?* Yhden olion oma data → entiteetti tai arvo. Haku tai toinen olio → use case.

| # | Sääntö | Paikka | Miksi juuri siinä |
|---|--------|--------|-------------------|
| 1 | Käyttäjä voi varata pelipisteen vain aukioloaikojen sisällä | Varaus | Aukioloaika annetaan parametrina varauksen luonnille ja verrataan varauksen aikaikkunaan |
| 2 | Käyttäjä voi varata pelipisteen vain, jos se on toimiva | Varaus | Pelipisteen tila tarkistetaan varauksen luonnissa |
| 3 | Pelipisteen voi varata vain, jos sillä tai koko huoneella ei ole aktiivista päällekkäistä varausta | Application/use case | Pelipisteen ja huoneen aktiiviset varaukset haetaan ennen pelipistevarauksen tallentamista |
| 4 | Varaus voidaan perua vain ennen sen alkua; tämä koskee myös adminin huonevarauksen perumista | Varaus | Varauksen tila, alkamisajankohta ja parametrina annettu nykyhetki tarkistetaan ennen perumista |
| 5 | Käyttäjän kaikkien varausten yhteiskesto ei saa ylittää 4 tuntia päivässä, mukaan lukien luotava varaus | Application/use case | Käyttäjän päivän aktiiviset varaukset haetaan use casessa ja lasketaan yhteen uuden varauksen kanssa |
| 6 | Käyttäjä voi varata pelipisteen vain, jos varauksen pituus on vähintään 30 minuuttia | Varaus | Varauksen pituuden tarkistus on osa varauksen luontia (raja annetaan parametrina) |
| 7 | Käyttäjä voi varata pelipisteen vain, jos varauksen alkamisajankohta on enintään 2 kuukautta (60 päivää) tulevaisuudessa | Varaus | Varauksen alkamisajan vertailu nykyhetkeen on osa varauksen luontia (raja annetaan parametrina) |
| 8 | Admin voi varata koko huoneen myös aukioloajan ulkopuolella ja yli 60 päivän päähän sekä alle 30 minuutiksi; käyttäjän 4 tunnin päiväkohtainen raja ei koske adminia | Application/use case | Adminin rooli ja varauksen poikkeukset tarkistetaan koko huoneen varauksen luonnissa |
| 9 | Koko päivän huonevaraus alkaa kalenteripäivän kello 00:00 ja päättyy seuraavan päivän kello 00:00 | Application/use case | Koko päivän aikaväli rajataan huonevarauksen muodostuksessa |
| 10 | Adminin koko huoneen varaus ylikirjoittaa vain aikaväliltään päällekkäiset pelipiste- ja huonevaraukset; ylikirjoitetut varaukset merkitään perutuiksi ja niiden omistajat tunnistetaan ilmoitusta varten. Viestiä ei lähetetä tässä versiossa | Application/use case | Päällekkäiset varaukset ja niiden omistajat haetaan huonevarauksen yhteydessä |
| 11 | Admin voi asettaa pelipisteen tilaksi "rikki" tai "toimiva" | Pelipiste | Pelipisteen tilan muutos on osa pelipisteen hallintaa |
| 12 | Vain admin voi lisätä pelejä varsinaiseen pelilistaan ja uutisia etusivulle | Application/use case | Adminin rooli tarkistetaan pelin tai uutisen lisäämisen yhteydessä; HTML-editori kuuluu käyttöliittymälle (ei-tavoite) |
| 13 | Superadmin voi lisätä uusia admineja | Käyttäjä | Käyttäjän roolin tarkistus on osa käyttäjän hallintaa |
| 14 | Käyttäjä voi nähdä ohjelman halutulla kielellä (Suomi/Englanti) | Ei-tavoite (käyttöliittymä) | Kielivalinta kuuluu käyttöliittymälle eikä backendin tähän versioon |
| 15 | Jos pelipisteellä on tila "rikki", tila palautetaan pelipiste- ja saatavuusvastauksissa | Application/API | Saatavuus- ja pelipistenäkymät palauttavat pelipisteen tilan suoraan |
| 16 | Nintendo Switch 2:ta ja PlayStation 5:tä ei voi varata samaan aikaan | Application/use case | Tarkistus vaatii toisen konsolin aktiivisten varausten haun samalle aikavälille |
| 17 | Käyttäjä voi poistaa vain oman peliehdotuksensa | Peliehdotus | Ehdotuksen tekijä tarkistetaan poistamisen yhteydessä |
| 18 | Admin voi poistaa minkä tahansa peliehdotuksen | Peliehdotus | Adminin oikeus tarkistetaan poistamisen yhteydessä |
| 19 | Käyttäjä voi lisätä saman pelin toivelistalle enintään kerran; eri käyttäjät voivat ehdottaa samaa peliä erikseen | Application/use case | Saman käyttäjän aiemmat ehdotukset on haettava ennen tallennusta |
| 20 | Sähköpostiosoitteen domainin on oltava täsmälleen `xamk.fi`; domainin kirjainkoko ei vaikuta vertailuun | Sähköposti | Osoitteen domain tarkistetaan sähköpostiarvoa luotaessa ennen kirjautumiskoodin pyytämistä |
| 21 | Kirjautumiskoodi on kuusinumeroinen, voimassa 10 minuuttia ja käytettävissä vain kerran | Kirjautumiskoodi | Koodin muoto, voimassaolo (suhteessa `now`-parametriin) ja käyttö tarkistetaan vahvistuksessa |
| 22 | Samalle sähköpostille kelpaa vain uusin pyydetty kirjautumiskoodi | Application/use case | Aiempi koodi mitätöidään uuden koodin luomisen yhteydessä |
| 23 | Viisi väärää vahvistusyritystä mitätöi kirjautumiskoodin | Application/use case | Epäonnistuneita yrityksiä seurataan koodin vahvistuksen yhteydessä |
| 24 | Samalle sähköpostille sallitaan enintään kolme koodipyyntöä missä tahansa liukuvassa 15 minuutin jaksossa | Application/use case | Pyyntökiintiö tarkistetaan aiempien pyyntöjen perusteella ennen uuden koodin luontia |
| 25 | Uusi käyttäjä luodaan vasta sähköpostikoodin onnistuneen vahvistuksen yhteydessä | Application/use case | Käyttäjä luodaan vasta, kun koodi on vahvistettu oikein |
| 26 | Istunto vanhenee 24 tunnin kuluttua luomisestaan; uloskirjautuminen mitätöi vain nykyisen istunnon | Application/use case | Istunto tunnistetaan ja mitätöidään palvelimella |

## Arvo vai luku

- **Aikaikkuna** on arvo (value object): kaksi kellonaikaa, joilla on yhteinen sääntö (alku ennen loppua), eikä omaa identiteettiä. Kaksi samanlaista ikkunaa ovat sama ikkuna.
- **Aukioloaika** on arvo (value object): kaksi kellonaikaa, joilla on yhteinen sääntö, eikä omaa identiteettiä. Kaksi samanlaista aukioloaikaa ovat sama aukioloaika.
- **Tila** on arvo (value object / enum): sallitut pelipisteen tilat (`toimiva`, `rikki`), joilla ei ole omaa identiteettiä.
- **Sähköposti** on arvo (value object): muoto- ja domainsääntö (`xamk.fi`), ei omaa identiteettiä.
- **Pelipiste** on entiteetti (entity): sillä on oma identiteetti, joka erottaa sen muista pelipisteistä.
- **Varaus** on entiteetti (entity): sillä on oma identiteetti, joka erottaa sen muista varauksista.
- **Käyttäjä** on entiteetti (entity): sillä on oma identiteetti, joka erottaa sen muista käyttäjistä.
- **Peliehdotus** on entiteetti (entity): sillä on oma tunniste ja tekijä.
- **Peli** on entiteetti (entity): sillä on oma tunniste. Samannimiset pelit voivat olla erillisiä tietueita.
- **Uutinen** on entiteetti (entity): sillä on oma tunniste ja julkaisuhetki.
- **Toivelista** ei ole entiteetti eikä arvo, vaan kokoelma käyttäjien peliehdotuksia; peliehdotus ei ole varsinaisen pelilistan Peli.
- **Pelipisteen numero jää luvuksi.** Sillä ei ole omaa sääntöä irrallaan pelipisteestä.
- **Pelin nimi ja uutisen otsikko jäävät merkkijonoiksi.** Niillä ei ole monimutkaista arvosääntöä irrallaan omasta entiteetistään.

## Laskettu näkymä

- **Saatavuus (*vapaana nyt / päivän saatavuus*):** saatavuutta ei tallenneta tietokantaan. Se lasketaan jokaisella kyselyllä pelipisteen tilasta (`toimiva`/`rikki`), sen omista aktiivisista varauksista ja aikavälille osuvista aktiivisista koko huoneen varauksista annetun nykyhetken (`now`) perusteella.
- **Varauksen `päättynyt`-tila (`Ended`):** päättynyttä tilaa ei tallenneta. Se päätellään varauksen aikaikkunasta ja nykyhetkestä (`now >= loppu`), jos varausta ei ole peruttu.

Tallennettu kopio voisi vanhentua tai poiketa lähteestään, jos varauksia lisätään, perutaan tai aika kuluu; laskettu näkymä on aina ajantasainen ilman taustaprosessia.

## Käyttäytymiset

| Tekeminen | Kuka aloittaa | Sitovat säännöt | Mitä se ei tee |
|-----------|---------------|-----------------|----------------|
| Varaus | Käyttäjä | 1, 2, 3, 5, 6, 7, 16 | Ei muuta pelipisteen tilaa |
| Peruminen | Käyttäjä | 4 | Ei muuta pelipisteen tilaa |
| Peruminen | Admin | 4 | Koskee huonevarausta, eikä ole sallittua varauksen alettua |
| Koko huoneen varaus | Admin | 8, 9, 10 | Ei muuta pelipisteiden tilaa |
| Aseta pelipisteen tila | Admin | 11 | Ei muuta varauksia |
| Katso saatavuus | Kaikki | 15 | Ei palauta varaajien nimiä kirjautumattomalle |
| Lisää peli pelilistaan | Admin | 12 | Ei muuta toivelistan peliehdotuksia eikä varauksia |
| Lisää uutinen | Admin | 12 | Ei muuta varauksia |
| Lisää admin | Superadmin | 13 | Ei muuta varauksia |
| Pyydä kirjautumiskoodi | Käyttäjä | 20–24 | Ei luo käyttäjätiliä |
| Vahvista koodi ja kirjaudu sisään | Käyttäjä | 21–23, 25–26 | Luo käyttäjätilin vain tarvittaessa vahvistuksen jälkeen |
| Kirjaudu ulos | Käyttäjä | 26 | Mitätöi vain nykyisen istunnon |
| Lisää peliehdotus | Käyttäjä | 19 | Ei muuta varsinaista pelilistaa eikä varauksia |
| Poista peliehdotus | Käyttäjä | 17 | Vain oma ehdotus poistuu |
| Poista peliehdotus | Admin | 18 | Poistaa minkä tahansa peliehdotuksen |

## Yksi päätös

"Varaus voidaan perua vain ennen sen alkua" (sääntö 4) on **Varaus**-entiteetissä, koska tarkistus tarvitsee vain varauksen oman tilan, aikaikkunan ja parametrina annetun nykyhetken (`now`) — silloin sääntöä ei voi ohittaa mistään reitistä. "Pelipisteen voi varata vain, jos sillä tai koko huoneella ei ole päällekkäistä varausta" (sääntö 3) on **use casessa**, koska se vaatii haun kaikista aktiivisista pelipiste- ja huonevarauksista; yksittäinen varausolio ei voi tietää muista varauksista.
