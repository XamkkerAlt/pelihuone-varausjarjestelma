# Arkkitehtuuri — pelihuoneen varausjärjestelmä

## Osat

Neljä projektia ja niiden testit. Ei enempää.

| Osa | Saa tehdä |
|-----|-----------|
| **Domain** | Käsitteet, arvot ja säännöt 1, 2, 4, 6, 7, 11, 13, 17, 18 sekä 20–21 (`docs/domain.md`). Tallennuksen rajapinnat (mitä tarvitaan, ei miten). Kellon rajapinta. Sähköpostin lähetyksen, järjestelmäasetusten ja tiivistyksen rajapinnat. Ei viittauksia mihinkään. |
| **Application** | Use caset: yhden tekemisen kulku, usean olion tarkistukset ja adminin toiminnot (säännöt 3, 5, 8–10, 12, 16, 19 sekä 22–26). Lasketut näkymät: saatavuus (sääntö 15) ja käyttäjän päivän käytetty varausaika. Pelipisteen saatavuus lasketaan sen tilasta, omista aktiivisista varauksista ja aikavälille osuvista aktiivisista koko huoneen varauksista. Sääntövirhe on paluuarvo. |
| **Infrastructure** | Tallennuksen toteutus (EF Core, SQLite). Kello. Järjestelmäasetusten lukeminen konfiguraatiosta. Sähköpostin lähetys. Kirjautumiskoodin tiiviste ja satunnaisuus. |
| **API** | HTTP sisään ja ulos: reitit, DTO:t, statuskoodit, istunnon tunnistus pyynnöstä. Ei sääntöjä. |

Testiprojektit: `Domain.Tests` (domainin säännöt 1, 2, 4, 6, 7, 11, 13, 17, 18 ja 20–21 ilman mitään muuta), `Application.Tests` (use caset muistitallennuksella, kiinteillä asetuksilla ja kiinteällä kellolla; säännöt 3, 5, 8–10, 12, 15, 16, 19 ja 22–26), `Api.Tests` (hyväksymiskriteerit HTTP:llä SQLitea vasten).

## Teknologiat

Perus C#-backend. Ei muita kirjastoja kuin nämä; uusi riippuvuus on pysähtymisen paikka (`AGENTS.md`).

| Tarve | Valinta | Miksi juuri tämä |
|-------|---------|------------------|
| Alusta | .NET 10 (LTS), C# 14, `global.json` kiinnittää SDK:n `10.0.x` | Yksi versio koko solutionille; agentti ei valitse. |
| Web | ASP.NET Core Web API, controllerit, `Microsoft.AspNetCore.OpenApi` | Kiellot puhuvat controllerista; OpenAPI on mukana ilman lisäpakettia. |
| Tallennus | EF Core 10 + SQLite, migraatiot koodissa (`dotnet ef migrations`) | Yksi tiedosto, ei palvelinta; `rajapinta.md`:n versiot ja migraatiot kulkevat yhdessä. |
| Testit | xUnit, `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory`) API-testeihin | Ei mock-kirjastoa: fake-toteutukset kirjoitetaan käsin `Application.Tests`-projektiin. |
| Aika | `DateTimeOffset` hetkille (UTC), `TimeOnly` aukioloajoille, `TimeSpan` kestoille, `DateOnly` päiville; `IClock` Domainissa | Kesäaika ei siirrä varauksia (`domain.md`, Arvo vai luku). |
| Tunnisteet | `Guid` entiteeteille, lisäksi numero pelipisteelle (`domain.md`) | Entiteeteillä on oma identiteetti; pelipisteen numero on pelkkä luku. |
| Tiiviste | `SHA-256` + suola konfiguraatiosta kirjautumiskoodille; `RandomNumberGenerator` koodille ja istuntotunnisteelle (32 tavua, base64url) | Koodi on lyhytikäinen; raskaampaa KDF:ää ei tarvita. |
| Konfiguraatio | `appsettings.json` + `appsettings.Development.json`; salaisuudet `dotnet user-secrets` | Aukioloajat, varausrajat (4 h, 30 min, 60 pv), ensimmäiset pääkäyttäjät, SMTP sekä kirjautumiskoodin ja istunnon voimassaoloajat ja koodipyyntöjen rajat luetaan `ISystemSettings`-portin kautta konfiguraatiosta, eivät koodista. |
| Lokitus | `Microsoft.Extensions.Logging`, konsoli | Ei Serilogia tänään. Lokiin ei koodia, tiivistettä eikä sähköpostia (kielto 8). |

Projektiasetukset `Directory.Build.props`:ssa kaikille: `Nullable` päällä, `ImplicitUsings` päällä, `TreatWarningsAsErrors` päällä, `GenerateDocumentationFile` päällä (jotta puuttuva XML-kommentti on virhe), `LangVersion` 14.

## Kansiorakenne

```
Pelihuone.sln
global.json
Directory.Build.props
.gitignore
.editorconfig
AGENTS.md
docs/            specs/
src/
  Pelihuone.Domain/
    Stations/     GameStation.cs  Status.cs  OpeningHours.cs
    Reservations/ Reservation.cs  ReservationStatus.cs  TimeWindow.cs
    Users/        User.cs  Role.cs  Email.cs  LoginCode.cs  DeviceSession.cs
    Catalog/      Game.cs  Platform.cs  GameSuggestion.cs  NewsPost.cs
    Shared/       Result.cs  RuleViolation.cs  IClock.cs
    Ports/        IReservationRepository.cs  IGameStationRepository.cs  IGameSuggestionRepository.cs
                  IGameRepository.cs  INewsRepository.cs  IUserRepository.cs
                  ISessionRepository.cs  ILoginCodeRepository.cs
                  ISystemSettings.cs  IEmailSender.cs  ICodeHasher.cs  IUnitOfWork.cs
  Pelihuone.Application/
    Reservations/ ReserveStation.cs  CancelReservation.cs  ReserveRoom.cs  CancelRoomReservation.cs
    Availability/ GetAvailabilityNow.cs  GetAvailabilityForDay.cs
    Stations/     SetStationStatus.cs  GetStations.cs  GetStation.cs
    Auth/         RequestLoginCode.cs  LoginWithCode.cs  Logout.cs
    Access/       AssignAdminRole.cs
    Catalog/      AddGameSuggestion.cs  RemoveGameSuggestion.cs  ListGameSuggestions.cs
                  AddGame.cs  PublishNews.cs
    Shared/       ICurrentUser.cs  Page.cs
  Pelihuone.Infrastructure/
    Persistence/  PelihuoneDbContext.cs  Migrations/  Repositories/  EfUnitOfWork.cs
    Time/         SystemClock.cs
    Settings/     ConfigurationSystemSettings.cs
    Auth/         Sha256CodeHasher.cs  SmtpEmailSender.cs
  Pelihuone.Api/
    Controllers/  ReservationsController.cs  RoomReservationsController.cs  AvailabilityController.cs
                  StationsController.cs  WishlistController.cs  AuthController.cs
                  UsersController.cs  GamesController.cs  NewsController.cs
    Contracts/    (pyyntö- ja vastaus-DTO:t reiteittäin, `rajapinta.md`:n kentät)
    Auth/         SessionAuthenticationHandler.cs
    Errors/       RuleViolationMapper.cs   (syy → statuskoodi + viesti)
    Program.cs    appsettings.json
tests/
  Pelihuone.Domain.Tests/        (yksi tiedosto per entiteetti tai arvo)
  Pelihuone.Application.Tests/   Fakes/ (InMemory*Repository, FixedClock, FixedSystemSettings, RecordingEmailSender) + yksi tiedosto per use case
  Pelihuone.Api.Tests/           (yksi tiedosto per spec: Spec001VaraaPelipisteTests.cs …)
```

Alikansio on vain ryhmittely; namespace seuraa kansiota (`Pelihuone.Domain.Reservations`). Uusi kansio tai projekti on pysähtymisen paikka.

## Suunta

Riippuvuudet osoittavat sisäänpäin. Kieltoina:

- Domain ei viittaa mihinkään projektiin eikä tietokanta-, HTTP- tai sähköpostikirjastoon.
- Application viittaa vain Domainiin.
- Infrastructure viittaa Domainiin ja Applicationiin, ei API:in.
- API viittaa Applicationiin ja kokoaa Infrastructuren composition rootissa (`Program.cs`). API ei viittaa Domainin tyyppeihin vastauksissaan.

```mermaid
flowchart LR
    API["Pelihuone.Api<br/>controllerit, DTO:t, koodit"] --> APP["Pelihuone.Application<br/>use caset ja tarkistukset"]
    APP --> DOM["Pelihuone.Domain<br/>käsitteet, säännöt 1, 2, 4, 6, 7, 11, 13, 17, 18, 20–21, portit"]
    INF["Pelihuone.Infrastructure<br/>EF Core, SQLite, kello, asetukset, SMTP"] --> APP
    INF --> DOM
    API -. "composition root" .-> INF
```

Kääntäjä valvoo: väärä projektiviittaus ei käänny.

## Konventiot

- **Perusta:** Microsoftin C#-koodauskäytännöt ja .NET-nimeämisohjeet (PascalCase tyypeille, metodeille ja julkisille jäsenille; camelCase parametreille ja paikallisille muuttujille; `_camelCase` yksityisille kentille; `I`-etuliite rajapinnoille; `Async`-pääte asynkronisille metodeille). Yksi tyyppi per tiedosto, tiedoston nimi on tyypin nimi.
- **Ei `var`-avainsanaa.** Tyyppi kirjoitetaan aina näkyviin: `Reservation reservation = ...`, `IReadOnlyList<Reservation> active = ...`. `.editorconfig` pakottaa tämän (`csharp_style_var_* = false:error`).
- **Kommentit:** jokaisella luokalla, rajapinnalla, enumilla ja metodilla on XML-dokumentaatiokommentti (`/// <summary>`), joka kertoo suomeksi, mitä se tekee ja minkä `domain.md`:n säännön tai specin kriteerin se toteuttaa (`/// Toteuttaa säännön 4: peru vain ennen alkua.`). Metodin parametrit ja paluuarvo dokumentoidaan (`<param>`, `<returns>`). Rivikommentteja (`//`) käytetään, kun rivi ei selitä itseään: miksi tarkistus on tässä järjestyksessä, miksi pyöristetään ylös, mikä kriteeri rivin kattaa. Puuttuva XML-kommentti julkisesta jäsenestä on varoitus (`CS1591`), ja varoitukset ovat virheitä.
- **Kieli:** tunnisteet koodissa englanniksi `domain.md`:n Koodissa-sarakkeesta. Reitit, virheviestit, kommentit, testien kuvaukset ja commit-viestit suomeksi asiakkaan sanoin.
- **Use case** on luokka `<Verbi><Kohde>` (`ReserveStation`, `CancelReservation`, `SetStationStatus`) ja sillä on yksi metodi `Execute(<Verbi><Kohde>Command, CancellationToken)`. Pyyntö on `record`-tyyppi `...Command` tai `...Query`, vastaus `Result<T>`.
- **Result:** `Result<T>` on joko arvo tai `RuleViolation(Code, Message, Details)`. `Code` on kebab-case-tunnus (`paallekkainen-varaus`), `Message` asiakkaan sanoin, `Details` sanakirja API-sopimuksen virhetiedoille. Poikkeus heitetään vain, kun jokin on rikki, ei kun sääntö hylkää.
- **Arvot** ovat `readonly record struct` tai `sealed record`, luodaan tehdasmetodilla `Create(...)`, joka palauttaa `Result<T>`. Virheellistä arvoa ei voi luoda.
- **Entiteetit** ovat `sealed class`, kentät `private set`, muutokset vain metodeilla, jotka palauttavat `Result` (`reservation.Cancel(now)`). Ei julkisia settereitä, ei parametritonta julkista konstruktoria (EF saa `private`-konstruktorin).
- **Nyt-hetki ja asetukset** annetaan metodille parametrina (`now`, asetukset), ei luokan kenttänä. Sekä aukioloajat ja varausrajat että tunnistautumisen raja-arvot luetaan järjestelmäasetuksista (`ISystemSettings`).
- **Tilat** ovat `enum`: pelipisteen tila on `Status` (`Working`, `Broken` / "toimiva", "rikki") ja varauksen tila on `ReservationStatus` (`Booked`, `Cancelled`, `Ended`). `Booked` ja `Cancelled` tallennetaan varaukselle, `Ended` lasketaan nykyhetkestä, eikä pelipisteen tilaa sekoiteta varauksen tilaan.
- **Varauksen kohde** on joko yksi pelipiste tai koko pelihuone. Koko huoneen varaus tallennetaan yhtenä varauksena, eikä sitä kopioida erilliseksi varaukseksi jokaiselle pelipisteelle.
- **Portit** (rajapinnat) ovat Domainin `Ports/`-kansiossa, nimi `I<Kohde>Repository`; metodit kertovat tarpeen (`FindActiveBlockingStation(stationId, window, now)` hakee pelipisteen aikaväliä estävät aktiiviset varaukset, myös huonevaraukset, ja `FindActiveOverlappingForRoom(window, now)` hakee huonevarauksen aikavälille osuvat aktiiviset varaukset), eivät kyselyä. `IUnitOfWork.CommitAsync()` päättää yksikön; use case kutsuu sitä kerran.
- **Testien nimet** `Metodi_Tilanne_Lopputulos` suomeksi: `Varaa_PaallekkainenVali_HylkaaPaallekkainenVaraus`. Jokainen testi viittaa kommentissa specin kriteeriin: `// spec 001 kriteeri 2`. API-testit ajavat kriteerit järjestyksessä samoilla tunnuksilla kuin spec (käyttäjät 1, 2, 3 ja pelipisteet 1–5).
- **DTO:t** ovat `record`-tyyppejä `Contracts/`-kansiossa, nimi `<Reitti>Request` / `<Reitti>Response`. Domain-tyyppiä ei palauteta eikä oteta vastaan.
- **Muotoilu:** `dotnet format` ennen committia; `.editorconfig` repon juuressa (4 välilyöntiä, ei `var`, file-scoped namespace, aaltosulkeet aina myös yksirivisissä `if`-lauseissa, `this.`-etuliitettä ei käytetä, `using`-rivit tiedoston alussa aakkosjärjestyksessä).

## Kiellot

1. Älä tarkista päällekkäisyyttä, päiväkohtaista varausaikaa tai Switch 2:n ja PlayStation 5:n samanaikaista varausta controllerissa. Ne tarkistetaan use casessa (säännöt 3, 5 ja 16).
2. Älä tarkista aikavälin muotoa, kestoa, ennakkoaikaa tai aukioloaikaa controllerissa. Ne ovat Aikaikkunan, Varauksen ja Aukioloajan omaa dataa (säännöt 1, 6 ja 7).
3. Älä vie EF Corea, SQLiten nimeä tai `DbContext`iä Domainiin tai Applicationiin.
4. Älä anna API:n ohittaa use casea ja kutsua tallennusta suoraan.
5. Älä kutsu järjestelmän kelloa (`DateTime.Now`, `DateTimeOffset.UtcNow`) Domainissa tai Applicationissa. Nyt-hetki tulee `IClock`-rajapinnan kautta, jonka toteutus on Infrastructuressa. Testissä kello on kiinteä ja siirrettävä.
6. Älä tallenna saatavuutta, käytettyä aikaa tai päättynyt-tilaa. Ne lasketaan joka kysymyksellä (`domain.md`, Laskettu näkymä). Päättynyt varaus on tietokannassa `Booked`; `StatusAt(now)` kertoo totuuden.
7. Älä aja taustaprosessia, ajastinta tai `BackgroundService`-palvelua varauksien päättymiselle. Kaikki lasketaan `now`-parametrista.
8. Älä tallenna kirjautumiskoodia selväkielisenä. Vain tiiviste. Älä palauta koodia, tiivistettä tai sähköpostiosoitetta missään vastauksessa tai lokissa; käyttäjä näkyy tunnisteena ja näyttönimenä.
9. Älä kirjoita varaus- ja kirjautumisrajojen lukuarvoja sääntöihin. Aukioloajat, varausrajat (vähimmäiskesto, päiväkohtainen yläraja, ennakkoaika) sekä kirjautumiskoodin voimassaolo, pyyntökiintiö, väärien yritysten raja ja istunnon voimassaolo ovat järjestelmäasetuksia (`ISystemSettings`), jotka annetaan säännöille ja use caseille parametrina. Oletusarvot ovat konfiguraatiossa ja testien kiinteissä asetuksissa.
10. Älä lisää domainiin käsitteitä, joita `domain.md` ei määrittele.
11. Älä lähetä sähköpostia tai Discord-viestiä use casesta muusta kuin kirjautumiskoodista. Use case palauttaa, kenelle pitäisi ilmoittaa; lähetys on ei-tavoite tässä versiossa.
12. Älä lisää NuGet-pakettia, jota Teknologiat-taulukko ei nimeä. Ei MediatR:ää, AutoMapperia, FluentValidationia, Serilogia, Moqia.

## Tunnistautumisen kulku

Kirjautumiskoodia pyydettäessä Application tarkistaa sähköpostin ja pyyntökiintiön. Sähköpostin domainin on oltava täsmälleen `xamk.fi` kirjainkoosta riippumatta. Samalle sähköpostille sallitaan enintään kolme koodipyyntöä missä tahansa liukuvassa 15 minuutissa; uuden koodin luonti mitätöi aiemman koodin. Käyttäjätiliä ei luoda koodipyynnön yhteydessä.

Infrastructure luo kuusinumeroisen koodin arvaamattomasti, tallentaa vain suolatun tiivisteen ja lähettää koodin sähköpostitse. Koodi on voimassa 10 minuuttia, käy kerran ja mitätöidään viiden väärän vahvistusyrityksen jälkeen. Application hyväksyy koodin vain, jos se on uusin, voimassa ja käyttämätön; vasta onnistuneen vahvistuksen yhteydessä luodaan tarvittaessa käyttäjä.

Onnistuneessa vahvistuksessa Infrastructure luo arvaamattoman istuntotunnisteen ja tallentaa sen palvelimelle. Istunto vanhenee 24 tunnissa. Uloskirjautuminen mitätöi vain nykyisen istunnon. API tunnistaa kirjautuneen käyttäjän otsakkeessa annetusta istuntotunnisteesta.

Kirjautumattoman näkyvyys ei muutu: hän näkee vapaat pelipisteet mutta ei nimiä. Sähköpostiosoitetta, kirjautumiskoodia tai koodin tiivistettä ei palauteta API-vastauksissa eikä kirjoiteta lokeihin.

## Elinkaari

Muistissa pidetty tallennus (testit) elää prosessin ajan, koska varaukset eivät saa nollautua pyyntöjen välillä. Tietokantaan kytketty tallennus (`DbContext`) elää yhden pyynnön ajan (scoped), koska yhteys on kallis ja pyynnöt eivät saa jakaa toistensa tilaa. Ne eivät ole sama asia: ensimmäinen *on* tila, toinen *avaa yhteyden* tilaan.

Kello on yksi koko prosessille (singleton), koska sillä ei ole tilaa. Testissä sen tilalla on kiinteä kello, jota testi siirtää. Use caset ovat scoped, koska ne saavat scoped-tallennuksen.

Päällekkäisyystarkistus ja tallennus tehdään samassa yksikössä (`IUnitOfWork`, SQLiten transaktio) sekä pelipiste- että huonevarauksissa. Pelipistekohtainen uniikki-indeksi vartioi saman pelipisteen varauksia, mutta huone- ja pelipistevarausten välisen päällekkäisyyden esto kuuluu myös Infrastructure-toteutuksen vastuulle.

## Varauksen tilat ja varaa-use casen kulku

```mermaid
stateDiagram-v2
    [*] --> Booked : Varaa (säännöt 1–3, 5–7, 16)
    Booked --> Cancelled : Peru ennen alkua (4)
    Booked --> Ended : laskettu, now ≥ loppu
    note right of Ended : ei tallenneta
```

Tietokantaan kirjoitetaan vain `Booked` ja `Cancelled`. `Ended` on laskettu tila, joka saadaan `reservation.StatusAt(now)`-metodilla.

Sama `Booked` / `Cancelled` / `Ended` -elinkaari koskee sekä pelipiste- että huonevarausta. Admin voi perua huonevarauksen vain ennen sen alkua. `Ended` lasketaan eikä sitä tallenneta.

```mermaid
sequenceDiagram
    participant C as ReservationsController
    participant U as ReserveStation (use case)
    participant R as GameStation / Reservation / TimeWindow (Domain)
    participant P as Portit (repositoriot, ISystemSettings, IClock)
    participant DB as SQLite

    C->>U: Execute(ReserveStationCommand)
    U->>P: clock.Now(), settings (aukioloajat + rajat), FindStation(id)
    U->>R: TimeWindow.Create, Reservation.Create (säännöt 1, 2, 6, 7)
    R-->>U: Result
    U->>P: FindActiveBlockingStation, FindUserReservationsOnDay, FindActiveConflictingConsole
    U->>U: säännöt 3, 5, 16
    alt sääntö hylkää
        U-->>C: Result.Fail(RuleViolation)
        C-->>C: RuleViolationMapper → 409 + syy + viesti
    else kaikki läpi
        U->>P: reservations.Add(reservation), unitOfWork.CommitAsync()
        P->>DB: INSERT (transaktio)
        U-->>C: Result.Ok(reservation)
        C-->>C: ReservationResponse (`rajapinta.md`:n kentät)
    end
```

## Testit

Kolme tasoa, kolme projektia. Jokaisella säännöllä on testi tasolla, joka vastaa sen Paikkaa `domain.md`:ssä. Jokaisella specin hyväksymiskriteerillä on testi vähintään yhdellä tasolla.

| Taso | Projekti | Mitä todistaa | Mitä ei saa olla |
|------|----------|---------------|------------------|
| **Domain-testit** | `Pelihuone.Domain.Tests` | Domainiin sijoitetut säännöt 1, 2, 4, 6, 7, 11, 13, 17, 18 ja 20–21: arvo ei synny virheellisenä, entiteetin metodi hylkää virheellisen toiminnan. Yksi testiluokka per entiteetti tai arvo. | Ei tallennusta, ei fakeja, ei web-palvelinta, ei `Task`-koodia. Vain `new` ja parametrina annettu `now` ja asetukset. |
| **Use case -testit** | `Pelihuone.Application.Tests` | Applicationiin sijoitetut säännöt 3, 5, 8–10, 12, 15, 16, 19 ja 22–26: usean olion tarkistukset kuten päällekkäiset varaukset, käyttäjän päiväkohtainen varausaika, konsolirajoitus, adminin oikeudet, toivelista, tunnistautuminen ja saatavuus. Fake-tallennus (`InMemoryReservationRepository`), `FixedClock`, `FixedSystemSettings`, `RecordingEmailSender`. Yksi testiluokka per use case. | Ei EF:ää, ei SQLitea, ei HTTP:tä. Fake on lista, ei mock-kirjasto. |
| **API-testit** | `Pelihuone.Api.Tests` | Specin kriteerit sellaisenaan HTTP:llä `WebApplicationFactory`-isännällä ja SQLitella tilapäistiedostossa: statuskoodi, `syy`, vastauksen kentät (`rajapinta.md`) ja kriteeri "vastauksessa ei ole sähköpostia". Yksi testiluokka per spec, testit kriteerinumeron järjestyksessä. | Ei yksikkötestejä controllerille erikseen; kriteeri on testi. Ei oikeaa SMTP:tä. |

Pakolliset testit tasoittain:

- **Jokaiselle domainiin sijoitetulle säännölle (1, 2, 4, 6, 7, 11, 13, 17, 18 ja 20–21) vähintään yksi hylkäystesti** (sääntö hylkää) ja yksi läpimenotesti Domain-tasolla. Applicationiin sijoitetut säännöt (3, 5, 8–10, 12, 16, 19 ja 22–26) testataan use case -tasolla hylkäys- ja läpimenotapauksilla. Kattavuus luetaan domain-kuvauksesta.
- **Jokaiselle `rajapinta.md`:n virheriville** API-testi, joka tuottaa dokumentoidun virhekoodin ainakin kerran.
- **Rinnakkaisuustesti** SQLitea vasten: kaksi `ReserveStation`-kutsua samalle pisteelle ja välille samasta lähtötilasta tuottaa yhden varauksen (`spec 001`, Tehtävät 5 ja `ADR 0001`).
- **Tietosuojatesti** API-tasolla: jokaisen vastauksen runko tarkistetaan säännöllisellä lausekkeella, ettei siinä ole `@`-merkkiä sähköpostin muodossa, kirjautumiskoodia eikä tiivistettä.
- **Kellotesti** Domain-tasolla: sama varaus, kello siirretään alun yli, `Cancel` hylkää. Todistaa, että kelloa ei lueta koneesta.
- **Arkkitehtuuritesti** `Domain.Tests`:ssä: `typeof(Reservation).Assembly.GetReferencedAssemblies()` ei sisällä `Microsoft.EntityFrameworkCore`-, `Microsoft.AspNetCore`- eikä `Pelihuone.Application`-viittausta (kiellot 3, 4).
- **Asetustesti** use case -tasolla: sama pyyntö onnistuu asetuksilla A ja hylätään asetuksilla B ilman koodimuutosta (kielto 9).

Mitä ei testata: getterit ja setterit, DTO:n kenttien kopiointi erikseen (API-testi kattaa), EF:n toimivuus sinänsä, SMTP-yhteys.

Komennot ja mitä niiden pitää tulostaa:

```
dotnet build                      →  Build succeeded. 0 Warning(s) 0 Error(s)
dotnet test tests/Pelihuone.Domain.Tests        →  Passed! ... kesto alle 2 s
dotnet test                       →  Passed! kaikki kolme projektia
dotnet test --filter "FullyQualifiedName~Spec001"  →  spec 001:n kriteerit järjestyksessä
```

Hyväksymiskriteerien ajaminen HTTP:llä ihmisen toimesta (`AGENTS.md`, Tarkistukset) tehdään samoilla pyynnöillä, jotka `Api.Tests` lähettää; testiprojekti on siis myös ajettava dokumentti.

## Ei-tavoitteet

Koottu specien ei-tavoitteista. Agentti ei rakenna näitä, vaikka ne tuntuisivat luontevilta:

- Ei ilmoitusten lähetystä (sähköposti, Discord, push) muusta kuin kirjautumiskoodista. Use case palauttaa tiedon.
- Ei selainta, ei käyttöliittymää, ei HTML-editoria, ei kieliversioita, ei teemoja. Backend tallentaa sisällön ja palauttaa sen.
- Ei CQRS:ää, ei domain-eventtejä, ei bounded contexteja, ei MediatR:ää.
- Ei pilveä, ei Dockeria, ei CI:tä, ei reverse proxya.
- Ei toista pelihuonetta tässä versiossa. Aukioloajat ja varausrajat kulkevat silti asetusten (`ISystemSettings`) kautta.
- Ei salasanoja, ei OAuthia, ei JWT-kirjastoa: istuntotunniste on satunnainen merkkijono, jonka Infrastructure tallentaa.
- Ei taustaprosesseja.
- Ei huonekarttaa, pohjakuvan tiedostoa, naapurihakua eikä pelisuodatusta saatavuudessa.
- Ei lautapelejä, Steam Deckiä, fyysisiä pelikopioita, tallennustilan laskentaa.
- Ei automaattista jäähyä, ei tilastoja, ei käyttöastetta, ei lokia, ei varaushistoriaa.
- Käynnistys ei lisää demodataa. Pelipisteet, asetukset ja ensimmäinen pääkäyttäjä tulevat konfiguraatiosta tai API:n kautta.

## Valmis

Sanoin, ei skriptinä:

- Toinen varaus samalle pisteelle päällekkäiselle välille hylätään, ja vastaus kertoo syyn asiakkaan sanoin.
- Käyttäjä ei saa varata yli neljää tuntia päivässä.
- Nintendo Switch 2:ta ja PlayStation 5:tä ei voi varata samaan aikaan.
- Varausta ei voi perua alun jälkeen, perui sen kuka tahansa.
- Kirjautumaton näkee vapaat pisteet mutta ei yhtään nimeä; kukaan ei näe sähköpostia tai koodia missään vastauksessa.
- Domain-sääntöjen 1, 2, 4, 6, 7, 11, 13, 17, 18 ja 20–21 testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa, ja kelloa voi siirtää ilman odottamista.
- Kun asetus muuttuu, vanhat varaukset eivät muutu, ja uusi varaus tarkistetaan uusilla arvoilla ilman uudelleenkäännöstä.
- `dotnet build` tulostaa `0 Warning(s)`, ja `dotnet test` läpäisee kaikki domainin ja applicationin säännöille kirjoitetut testit.
