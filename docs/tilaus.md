# Tilaus — pelihuoneen varausjärjestelmä

Asiakkaan tilaus kirjattu luokassa ennen havainnointia. Asiakas on kurssin opettaja. Tarkentavat vastaukset on koottu havainnoista; tulkinnat ovat `domain.md`:ssä.

## Asiakkaan tilaus

Opiskelijakunta ylläpitää kampuksen **pelihuonetta**. Siellä on pelitietokoneita ja konsoleita. Nyt varaukset tehdään Discord-kanavalla ja oven paperilapulla. Se ei toimi: sama kone on luvattu kahdelle, joku istuu koneella koko iltapäivän, ja turnauspäivänä tilassa on ihmisiä, jotka "varasivat koneen viime viikolla".

Asiakas kuvaa tarpeen näin:

> Opiskelijan pitää pystyä varaamaan yksi pelipiste tietyksi ajaksi. Adminin pitää pystyä järjestämään tapahtuma, joka varaa koko tilan. Kenen tahansa pitää nähdä, mikä on vapaana juuri nyt ja tänään.
>
> Säännöt ovat ehdottomia: samaa pelipistettä ei saa kahdelle samaan aikaan, tapahtuman aikana ei ole yksittäisvarauksia, varaus on aukioloaikojen sisällä, varauksella on yläraja, ja varauksen voi perua vain ennen sen alkua.
>
> Sääntöjen ei pidä olla kiinni tallennustavassa. Ensi vuonna tila laajenee toiselle kampukselle, ja silloin katsotaan uudestaan, mihin data menee.
>
> Seuraava tekijä ei ole käynyt huoneessa eikä muista tätä keskustelua. Ennen kuin se kirjoittaa ohjelman, sen pitää lukea reposta kieli, säännöt ja niiden paikka, osien rajat ja se, miten repoa käsitellään.



## Tarkentavat kysymykset

| Kysymys | Vastaus |
|---------|---------|
| Mitkä varauksen rajoitukset täsmentävät asiakkaan tilausta? | Käyttäjän varaus saa kestää enintään 4 tuntia päivässä, ja varauksen vähimmäispituus on 30 minuuttia. Varauksen voi tehdä enintään kaksi kuukautta etukäteen. Kaikkien sääntöjen pitää olla muokattavissa ja järjestelmän laajennettavissa. |
| Mitä lisäoikeuksia adminilla ja superadminilla on? | Admin voi varata koko tilan koko päiväksi ja tehdä varauksia milloin vain, ylikirjoittaa varauksia sekä asettaa laitteiden tilaksi "rikki" tai "toimiva". Admin voi lisätä pelejä ja etusivun uutisia HTML-editorilla. Jos admin poistaa käyttäjän varauksen, asiakkaalle lähetetään ilmoitus. Superadmin voi lisäksi lisätä admineja. |
| Mitä käyttäjän käyttöliittymässä ja etusivulla pitää olla? | Ohjelmaa voi käyttää suomeksi tai englanniksi. Rikkinäisen laitteen tila näkyy käyttäjälle, ja käyttäjä voi lisätä pelejä toivelistalle. Etusivulla näytetään uutisia ja pelilista. Ohjelmassa käytetään XAMKin värejä, ja siinä on light/dark-teema, pelihuoneen säännöt ja ohjeet sekä varaustilan kalenteri ja pelikoneiden numerot näyttävä kartta. |
| Millä tavalla käyttäjä luo tilin? | Käyttäjä antaa sähköpostiosoitteen ja vahvistaa sen sähköpostitse saadulla koodilla. Sähköpostiosoitteen pitää päättyä `xamk.fi`. |
| Onko laitteiden samanaikaiseen varaamiseen liittyviä lisärajoituksia? | Nintendo Switch 2:ta ja PlayStation 5:tä ei voi varata samaan aikaan. |

## Tässä vielä nopeat omat muistiinpanot hieman sekaisin:

Kaikkien sääntöjen on oltava muokattavissa. Ne eivät saa olla kiinni tallennustavassa. Pitää olla mahdollista laajentaa.

Käyttäjät:
- Voivat varata aikoja
- Ajat oltava aukioloaikojen sisällä
- Varauksilla on yläraja
- Varauksen voi perua vain ennen sen alkua
- Jos admin poistaa Käyttäjän varauksen --> siitä ilmoitus
- Yksi käyttäjän varaus max 4 tuntia per päivä
- Varaus voi kattaa koko tilan
- Käyttäjä voi nähdä ohjelman halutulla kielellä (Suomi/Englanti)
- Jos laitteella on tila "rikki" se näkyy käyttäjälle
- Varaus max 2 kuukautta ennen
- Puoli tuntia minimi varauspituus
- Ohjelmassa on toivelista peleille, joihin asiakkaat voivat lisätä toiveita.

Admin-rooli:
- Admin voi varata koko tilan suoraan (koko päiväksi) (esimerkiksi järjestettäville tapahtumille.)
- Henkiökunta voi ylikirjoittaa varauksia
- Voi asettaa laitteetn tilaan "rikki/toimiva"
- Adminin varaukset voi tehdä milloin vain
- Admin voi lisätä uusia pelejä listaan
- Admin on mahdollista lisätä uusia uutisia etusivulle (HTML-editor)

Super Admin rooli:
- Sama kuin admin, mutta voi lisätä uusia admineja

Ohjelmasta / koskee kumpaakin käyttäjää ja adminia:

- Etusivu, joissa uutisia (esim uusista peleistä)
- Ohjelmassa pitää näkyä lista peleistä
- Ohjelma XAMKin väreissä
- Ohjelmassa mahdollisuus light/dark teema
- Ohjelmassa on nähtävä pelihuoneen säännöt ja ohjeet
- Varaustilassa nähtävä kalenteri ja havainnollistava kartta, jossa näkyy pelikoneiden numerot

Kirjautuminen/käyttäjän luonti: 
- Aseta sähköposti ja vahvistus koodi sähköpostiin
- Sähköposti on loputtava ...xamk.fi
- Nintendo Switch 2:sta ja PlayStation 5:sta ei voi varata samaan aikaan
