# ADR 0001 — Päällekkäiset varaukset estetään ennen tallennusta

**Tila:** hyväksytty · **Päivä:** 2026-11-05

## Tilanne

Samaa pelipistettä ei saa varata kahdelle käyttäjälle samalle ajalle. Varauspyyntöjä voi kuitenkin tulla samaan aikaan, jolloin kaksi pyyntöä voi ensin nähdä pelipisteen vapaana.

Pelkkä sovelluksen tekemä tarkistus ei riitä, jos kaksi pyyntöä suoritetaan samanaikaisesti. Toisaalta pelkkä tietokannan rajoite ei riitä, koska päällekkäisyys on asiakkaalle näkyvä liiketoimintasääntö ja hylkäykselle pitää palauttaa selkeä syy.

## Vaihtoehdot

1. **Tarkistetaan päällekkäisyys vain Application-kerroksessa.** Use case hakee aktiiviset varaukset ja hylkää pyynnön, jos aikavälit menevät päällekkäin.
2. **Luotetaan vain tietokannan rajoitteeseen.** Tietokanta estää päällekkäisen varauksen uniikki-indeksillä tai muun rajoitteen avulla.
3. **Tarkistetaan ja tallennetaan samassa yksikössä sekä käytetään tietokannan suojaa.** Application tarkistaa säännön, tallennus tehdään saman transaktion sisällä ja tietokanta estää samanaikaisen ristiriidan viimeisenä suojana.

## Päätös

Valitaan vaihtoehto 3.

ReserveStation-use case tarkistaa päällekkäiset varaukset ennen uuden varauksen tallentamista. Tarkistus ja tallennus tehdään saman `IUnitOfWork`-yksikön sisällä. SQLite-tietokantaan lisätään tietokannan rajoite varmistukseksi, jotta samanaikaiset pyynnöt eivät voi luoda ristiriitaista tilannetta.

Tietokannan virhe muunnetaan Application- tai Infrastructure-kerroksen sovitulla rajalla `RuleViolation`-tulokseksi. API palauttaa asiakkaalle saman päällekkäisen varauksen syyn kuin tavallisessa tarkistuksessa. Poikkeus ei saa vuotaa API-vastaukseen.

## Seuraukset

- Päällekkäisyys on näkyvä domain-sääntö, jonka käyttäjä saa selkeänä virheenä.
- Tarkistus ei jää controllerin vastuulle, vaan se tehdään use casessa ja domainin määrittelemällä tavalla.
- Tarkistus ja tallennus kuuluvat samaan transaktioon, joten kahden samanaikaisen varauspyynnön ei pitäisi molempien onnistua.
- Tietokannan rajoite toimii toisena suojakerroksena, mutta se ei korvaa Application-kerroksen tarkistusta.
- Varausten tallennus tarvitsee transaktion ja tietokannan rajoitteen myös testitapauksessa, jossa kaksi pyyntöä käynnistyy samasta lähtötilasta.
- In-memory-testit voivat todentaa liiketoimintasäännön, mutta samanaikaisuuden lopullinen testi tehdään SQLitea vasten API- tai Infrastructure-testissä.