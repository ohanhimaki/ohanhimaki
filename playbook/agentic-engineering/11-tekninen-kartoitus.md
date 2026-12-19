# Ratkaisun teknisten lähtökohtien selvittäminen

Missä sovellusta käytetään ja kuka pitää sen toiminnassa vuoden päästä?
Omassa projektissa käyttäjä, kehittäjä ja ylläpitäjä voivat olla sama henkilö.
Tiimissä tai asiakkaalle tehtävässä ratkaisussa nämä roolit voivat jakautua
usealle taholle. Ero vaikuttaa jo ohjelmointikielen, tietokannan ja
julkaisualustan valintaan.

## Oma projekti: lukupäiväkirja

Haluan kirjata lukemani kirjat kannettavalla myös ilman verkkoyhteyttä.
Osaan Pythonia ja käytän komentoriviä päivittäin. En halua ylläpitää palvelinta.

```text
@technical-discovery-ohan Suosittele lukupäiväkirjalle teknologiapinoa.
Käytän sitä yksin yhdellä koneella, myös offline-tilassa. Osaan Pythonia.
Vertaa paikallista sovellusta ja verkkopalvelua. Miten palautan tiedot,
jos kone hajoaa? Mikä saisi sinut muuttamaan suositusta?
```

Valitsisin Pythonin, komentorivikäyttöliittymän ja SQLiten. Pythonin mukana
tuleva `sqlite3` riittää kirjausten tallentamiseen ja hakuun. Erillistä
tietokantapalvelinta tai pilvialustaa ei tarvita. Ylläpidettäväksi jää silti
varmistus: kokeilisin ensin, saanko toiselle laitteelle tallennetun varmuuskopion
palautettua ja kirjaukset näkyviin puhtaassa asennuksessa.

Jos haluaisin kirjata kirjoja myös puhelimella, selvittäisin ensin, tarvitaanko
offline-kirjoitusta molemmilla laitteilla. Jos verkkoyhteyttä voi edellyttää,
pieni verkkosovellus voisi riittää. Jos molemmilla pitää voida kirjoittaa ilman
verkkoa, tarvitaan myös tapa yhdistää muutokset. Pelkkä vaihto PostgreSQL:ään
ei ratkaise sitä.

## Organisaation sisäinen ilmoituslomake

Organisaation IT ylläpitää hallittuja verkkosovelluksia. Lomake
tarvitsee kertakirjautumisen ja yhteyden yksityisessä verkossa olevaan rajapintaan.
Kehitystiimillä on valmis klusteripohja, mutta organisaatiossa ei ole klusterien ylläpitäjää.

| Vaihtoehto | Hyöty | Ratkaistava kysymys |
|---|---|---|
| Nykyinen hallittu sovellusalusta | IT tuntee valvonnan ja päivitykset | Onnistuuko yksityinen verkkoyhteys vaaditulla palvelutasolla? |
| Uusi klusteri | Tiimin julkaisumalli voidaan hyödyntää | Kuka päivittää klusterin ja päivystää häiriöissä? |

Ensisijainen ehdotus on nykyinen alusta, jos verkkoyhteys, tunnistautuminen
ja palautuminen voidaan osoittaa. Ennen päätöstä IT tarkistaa yhteyden
testiympäristössä. Vertailuun kuuluvat myös ylläpitotyö, hinnoittelun
epävarmuudet ja poistumiskustannus. Jos vaatimus ei täyty, vaihtoehdot avataan
uudelleen. Valmista alustaa ei valita pelkän tuttuuden vuoksi.

## Mitä agentti voi selvittää?

Anna agentille käytettävissä olevat ympäristökuvaukset ja [kartoituspohja](../../resources/agentic-engineering/templates/KARTOITUS.md).
Pyydä erottamaan ympäristön todetut rajoitteet teknisistä suosituksista.
Omaan projektiin voi riittää yksi perusteltu valinta ja pieni kokeilu.
Kun ylläpito jakautuu usealle taholle, selvitä myös vastuut.
Kysy puuttuvat tiedot oikeilta rooleilta. Esimerkiksi palveluomistaja määrittää
siedettävän katkon ja ylläpito kertoo, milloin palautus on testattu.

Käykää lopuksi läpi yksi epäonnistunut julkaisu. Kuka saa hälytyksen, kuka voi
palauttaa edellisen version ja mistä ohje löytyy? Jos vastaus edellyttää
yksittäisen kehittäjän henkilökohtaista tunnusta, ylläpito riippuu hänestä.
Sovi puuttuva vastuu ennen toteutusta. Kirjaa varsinainen projektipäätös
perusteluineen arkkitehtuurisuunnittelun yhteydessä.
