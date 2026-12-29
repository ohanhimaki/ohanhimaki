# Agentic engineering

Tämä kokonaisuus käsittelee agenttien käyttöä ohjelmisto- ja data-kehityksessä.
Tavoite ei ole määritellä yhtä oikeaa prosessia. Materiaali auttaa tunnistamaan
vaihtoehdot, niiden kustannukset ja tilanteet, joissa kevyempi toimintamalli riittää.

Ensisijainen kohderyhmä on kehittäjä, jolla on vähän tai ei lainkaan kokemusta
agenttisesta kehityksestä.

## Lähtöperiaatteet

- Ihminen omistaa päätökset, rajaukset ja lopputuloksen.
- Skillit ovat itsenäisiä kyvykkyyksiä. Workflow kuvaa mahdollista koostamista,
  ei pakollista suoritusjärjestystä.
- Agentti tarvitsee löydettävän kontekstin ja näkyvän tehtävän tilan.
- Validointi on mahdollisuuksien mukaan determinististä.
- Monimutkaisuutta lisätään vasta todettuun tarpeeseen.
- Yhteiset käytännöt sallivat projekti- ja asiakaskohtaiset sovitukset.
- Toistuvat virheet käytetään dokumentaation, testien ja skillsien parantamiseen.
- Ydintyötapa pidetään mahdollisimman riippumattomana yhdestä mallista tai
  agenttityökalusta.

## Oppimispolku

1. [Perusteet](01-perusteet.md) — mitä agentic engineering tarkoittaa ja mitä se ei tarkoita.
2. [Kehitysprosessi](02-kehitysprosessi.md) — definition- ja delivery-loopit eri tehtävätyypeille.
3. [Konteksti ja dokumentaatio](03-konteksti-ja-dokumentaatio.md) — miten repo kertoo järjestelmästä agenteille ja ihmisille.
4. [Tehtävämuisti](04-tehtavamuisti.md) — tehtävän tila keskusteluhistorian ulkopuolelle.
5. [Skillsit ja workflowt](05-skills-ja-workflowt.md) — uudelleenkäytettävät kyvykkyydet ja niiden rajat.
6. [Harness ja työkalut](06-harness-ja-tyokalut.md) — ympäristö, jossa agentti toimii.
7. [Laatu ja guardrails](07-laatu-ja-guardrails.md) — todennus, turvallisuus ja evaluoinnit.
8. [Käyttöönotto](08-kayttoonotto.md) — asteittainen eteneminen ja kehittäjän pikaohje.
9. [Hallinta ja jatkuva parantaminen](09-hallinta-ja-parantaminen.md) — omistajuus, versiointi ja mittaaminen.
10. [Sanasto](sanasto.md) — tässä materiaalissa käytetyt termit.

Käytännön pohjat ja esimerkit löytyvät
[resources/agentic-engineering/](../../resources/agentic-engineering/README.md)-kansiosta.
Monirepo-työympäristö löytyy
[resources/ai-enabled-multirepoenv/](../../resources/ai-enabled-multirepoenv/README.md)-kansiosta.

## Teoria ja referenssitoteutukset

Tämä repo sisältää oppimateriaalin, vaihtoehtojen vertailun ja esimerkit.
Henkilökohtaisten, yleiskäyttöisten skillien konkreettiset referenssitoteutukset
ylläpidetään erillisessä
[dotfiles-repossa](https://github.com/ohanhimaki/dotfiles). Näin dokumentaatio ei
ajaudu kahdeksi eri totuudeksi.

Tässä materiaalissa nimet `grill-me`, `to-spec`, `to-tickets`, `implement` ja
`code-review` kuvaavat kyvykkyyksiä ja mahdollisia skill-rajapintoja. Dotfiles-repon
toteutukset ovat yksi tapa toteuttaa nämä vastuut, eivät playbookin vaatima workflow
tai ainoa oikea ratkaisu. Nimet eivät takaa, että tietty harness löytää tai suorittaa
samannimisen skillin samalla tavalla.

## Käytännön syventävät esimerkit

- [Yksi tapa ohjata ja orkestroida muutoksia](10-oma-tyotapa.md)
- [Ratkaisun teknisten lähtökohtien selvittäminen](11-tekninen-kartoitus.md)
- [Nykytoiminnasta esimerkkeihin ja demoon](12-nykytoiminnasta-demoon.md)
- [Kolme kehittäjää jatkaa samaa muutosta](../../resources/agentic-engineering/examples/08-tiimityo.md)
- [Agenttiympäristö kehityskohteena](../../resources/agentic-engineering/examples/07-agenttiymparisto.md)

## Aiempi materiaali

- [AI-enabled workflow](../AI-enabled-workflow.md) tiivistää lähtöajatuksen.
- [LikeC4](../likec4.md) näyttää architecture-as-code-lähestymisen.
- [Esimerkkidokumentaatio](../../resources/example-documentation/README.md) näyttää
  BI- ja data-ympäristön dokumentaatiorakenteen.
