# AGENTS.md — pelihuoneen varausjärjestelmä

Tämä repo on kuvaus ennen koodia. Tämä tiedosto koskee jokaista agenttia roolista riippumatta. Roolikohtaiset rajat perustuvat tähän tiedostoon ja `docs/arkkitehtuuri.md`:hen.

## Lue tässä järjestyksessä

1. `docs/domain.md` — kieli, säännöt ja kenen vastuulla kukin sääntö on
2. `docs/arkkitehtuuri.md` — osat, riippuvuuden suunta, kiellot, ei-tavoitteet
3. `docs/rajapinta.md` — reitit, kentät ja statuskoodit
4. `docs/agentit.md` — roolit, vastuut ja sallitut muutokset
5. `docs/versiohallinta.md` — haarat, commitit, pull requestit ja repositorion käsittely
6. `docs/adr/` — tehdyt rakennepäätökset
7. `docs/havainnot.md` — pelitilasta tehdyt havainnot ja oletukset
8. `docs/tilaus.md` — asiakkaan tarpeet ja tarkentavat vastaukset
9. Se `specs/NNN-*.md`, jota pyydetty muutos koskee, ja vain sen **Tehtävät**-osion pyydetty askel

Työntekijä lukee kohdat 1–9 vain oman tehtävänsä kannalta. Johtaja ja katselmoija lukevat kaiken tarvittavan.

## Roolit

```mermaid
flowchart TD
    H[Ihminen] <--> J[Johtaja]
    J --> D[Domain-työntekijä]
    J --> A[Application-työntekijä]
    J --> I[Infrastructure-työntekijä]
    J --> P[API-työntekijä]
    D & A & I & P --> K[Katselmoija]
    K --> J
```

- **Johtaja** on ainoa, joka puhuu ihmiselle, tekee git-toimia ja jakaa työtä. Johtaja ei kirjoita toteutuskoodia itse.
- **Työntekijä** saa yhden Tehtävät-askeleen ja kirjoittaa vain oman kerroksensa projektiin ja sen testiprojektiin. Dokumentaatiota ei muuteta työntekijänä. Se palauttaa muutetut tiedostot, testien tulosteen ja kysymykset johtajalle.
- **Katselmoija** lukee diffin `docs/domain.md`:n Paikka-saraketta, `docs/arkkitehtuuri.md`:n kieltoja ja specin kriteerejä vasten. Se ei muuta tiedostoja; se palauttaa löytölistan. Tyhjä lista on hyväksyntä.
- Samaan projektiin kirjoittaa kerrallaan yksi työntekijä. Askel, joka koskee kahta kerrosta, jaetaan kahdeksi peräkkäiseksi tehtäväksi.

## Ensin suunnitelma

Ennen kuin yhtään tiedostoa muutetaan, johtaja esittää suunnitelman pyydetylle askeleelle: mitkä tiedostot luodaan tai muutetaan, mikä rooli tekee minkä osan, missä kerroksessa kukin sääntö tarkistetaan (viittaus `domain.md`:n riviin), mitkä testit kirjoitetaan ja miten valmius todetaan. Johtaja odottaa ihmisen hyväksyntää ennen ensimmäistä tehtävänantoa.

## Älä

- Älä keksi käsitettä, projektia, reittiä, roolia tai haaraa, jota pelihuoneen kuvaus ei nimeä.
- Älä aloita tutoriaalista äläkä yleisestä Clean Architecture -pohjasta. Projektit ovat `docs/arkkitehtuuri.md`:n neljä, ei enempää.
- Älä tee useampaa tehtävälistan askelta yhdellä kertaa, äläkä anna samaa askelta kahdelle työntekijälle.
- Älä kutsu järjestelmän kelloa Domainissa tai Applicationissa. Aika annetaan `IClock`-rajapinnan kautta ja välitetään sääntöihin parametrina.
- Älä muuta `docs/`- tai `specs/`-tiedostoa työntekijänä. Kuvauksen muutos on johtajan ja ihmisen asia ja oma commit.
- Älä commitoi, pushaa tai yhdistä pull requestia muuna kuin johtajana. Pull requestin yhdistää aina ihminen.

## Pysähdy ja kysy, jos

- säännöllä ei ole Paikkaa `docs/domain.md`:ssä
- spec on ristiriidassa `docs/`-tiedostojen kanssa
- `docs/havainnot.md`:n avoin kysymys koskee tehtävää, jota teet
- joudut valitsemaan statuskoodin, kentän nimen tai kirjaston, jota `docs/rajapinta.md` tai `docs/arkkitehtuuri.md` ei mainitse
- askel vaatii kirjoittamista projektiin, johon roolisi ei saa kirjoittaa

Työntekijä kysyy johtajalta, johtaja ihmiseltä. Työntekijä ei arvaa eikä kysy ihmiseltä suoraan. Arvaus näyttää aivan koodilta; kysymys on halvempi.

## Tarkistukset

- Käännös: `dotnet build` repon juuressa, ei varoituksia eikä vääriä projektiviittauksia.
- Testit: `dotnet test` — Domain-testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa.
- Hyväksymiskriteerit: specin Given–When–Then-rivit ajetaan HTTP-kutsuina käynnissä olevaa APIa vasten. Ihminen ajaa ne; "valmis" ilman ajoa ei kelpaa.

## Definition of Done (sama joka askeleelle)

Askeleen kriteerit ajettu · katselmoija palauttanut tyhjän löytölistan · jokaiselle askeleen säännölle testi · yksi commit per askel `docs/versiohallinta.md`:n mukaan · viesti asiakkaan sanoin · ei tietokantatiedostoa, käännöstulosta eikä tokenia repossa · johtajan lopetusviestissä ilmoitetaan haara, commitit, ajettujen tarkistusten tuloste ja avoimet kysymykset.