# Yksi tapa ohjata ja orkestroida muutoksia

Kun korjaan yksittäistä virhettä, aloitan usein toisto-ohjeesta ja testistä.
Kun muutos jatkuu seuraavana päivänä tai toisella kehittäjällä, haluan pystyä
sulkemaan keskustelun menettämättä päätöksiä. Silloin kokoan muutoksen tiedot
[yhteen tiedostoon](../../resources/agentic-engineering/templates/MUUTOS.md).

![Ohjattu ja orkestroitu työ rinnakkain.](../../resources/agentic-engineering/images/tyotavat.svg)

Tummat nuolet näyttävät, miten työ etenee. Oranssi nuoli kertoo, mihin palaan
ja miksi. Esimerkiksi yhden testin epäonnistuminen ei vielä muuta vaatimusta.

| Mitä kierroksella ratkeaa? | Kuva | Muokattava lähde |
|---|---|---|
| Puuttuuko päätös vai onko toteutuksessa virhe? | [Määrittely ja toimitus](../../resources/agentic-engineering/images/loopit.svg) | [Excalidraw](../../resources/agentic-engineering/images/loopit.excalidraw) |
| Kuka valitsee seuraavan työvaiheen? | [Työnjako](../../resources/agentic-engineering/images/tyotavat.svg) | [Excalidraw](../../resources/agentic-engineering/images/tyotavat.excalidraw) |
| Mitä katselmoija palauttaa toteuttajalle? | [CSV-viennin korjaus](../../resources/agentic-engineering/images/muutos.svg) | [Excalidraw](../../resources/agentic-engineering/images/muutos.excalidraw) |
| Auttoiko ohjeen korjaus seuraavaa kehittäjää? | [Retro ja uusi kokeilu](../../resources/agentic-engineering/images/parantaminen.svg) | [Excalidraw](../../resources/agentic-engineering/images/parantaminen.excalidraw) |

## Kun haluan ohjata työtä itse

Oletetaan, että käyttäjä haluaa viedä raportin CSV-tiedostoon. Ennen toteutusta
selvittäisin, tarkoittaako ”näkyvät rivit” yhtä sivua vai koko suodatettua tulosta.
Kumpikin on helppo toteuttaa, mutta vain toinen vastaa käyttäjän odotusta.

Alla käytän [omien skillieni](https://github.com/ohanhimaki/dotfiles/tree/master/ai-hommat/.agents/skills)
nimiä ja OpenCoden kutsutapaa. Polku on esimerkki. Käynnistän vaiheet erikseen.

```text
@grill-me-ohan Selvitä raportin CSV-viennin rajaus. Mitä käyttäjän pitää voida tarkistaa?
```

Kun olen vahvistanut yhteisen näkemyksen, tarkistan että päätös löytyy tiedostosta.

```text
@to-spec-ohan Muodosta speksi tiedostoon docs/muutokset/vienti.md sen päätösten perusteella.
```

Hyväksyn speksin ennen tehtäväjakoa. Jos työ on pieni, voin ohittaa tehtäväjaon.

```text
@to-tickets-ohan Jaa hyväksytty docs/muutokset/vienti.md testattaviin tehtäviin.
```

Hyväksyn tehtäväjaon erikseen. Tässä esimerkissä T01 on jo toteutettu ja
testattu. Ennen T02:n aloittamista pyydän vielä tarkistamaan edellytykset.

```text
@implement-ohan Lue docs/muutokset/vienti.md. Tarkista riippuvuudet ja toteuta vain T02.
```

Katselmoinnin ajoitan kohtaan, jossa toiminnallisuutta voi arvioida kokonaisuutena.
Esimerkiksi suodatus kannattaa tarkistaa sekä kyselystä että ladatusta tiedostosta.

```text
@code-review-ohan Vertaa muutosta tiedoston docs/muutokset/vienti.md kriteereihin. Tarkista myös sivutus.
```

## Kun delegoin kokonaisuuden

Kun tavoite ja rajat ovat selvät, voin antaa seuraavan pyynnön heti määrittelyn
jälkeen. Tämä on uudistetun työnkulun kokeiltava vaihtoehto.

```text
@orchestrate-ohan Lue docs/muutokset/vienti.md. Johda vahvistetusta rajauksesta speksi
ja tehtävät. Toteuta ne peräkkäin, katselmoi ja viimeistele. Pysähdy, jos tarvitaan
uusi tuotepäätös. Älä julkaise.
```

Orkestroija tarkistaa tehtäväjaon suhteessa alkuperäiseen tavoitteeseen.
Se kokoaa toteutuksen, tarkistaa yhteisvaikutukset ja palauttaa virheet korjattaviksi.
Tuore katselmoija voi havaita eri asioita kuin toteuttaja. Jos sama agentti
tarkistaa työnsä, haluan tietää sen. Rinnakkaisuus kannattaa vasta, kun työn
riippuvuudet, tiedostot ja testiympäristöt sen sallivat.

## Milloin työ päättyy?

Ohjatussa työssä voin viimeisen katselmoinnin jälkeen pyytää:

```text
@finalize-ohan Tarkista docs/muutokset/vienti.md, käyttöohje ja testitulokset.
Kirjaa avoimet hyväksynnät ja arvioi, mitä työskentelyssä kannattaisi parantaa.
```

Testit voivat olla vihreät, vaikka käyttäjä ei olisi vielä kokeillut ominaisuutta.
Pidän siksi teknisen valmiuden, hyväksynnän ja julkaisun erillään.
Jos seuraava vaihe on käyttäjän kokeilu, jatko-ohjeessa lukee mitä testata.

[Esimerkki työn siirrosta toiselle kehittäjälle](../../resources/agentic-engineering/examples/08-tiimityo.md)
