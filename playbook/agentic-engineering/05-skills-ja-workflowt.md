# Skillsit, workflowt ja muut ohjausrakenteet

## Erottelu

| Rakenne | Vastaa kysymykseen | Esimerkki |
| --- | --- | --- |
| Skill | Mitä nimettyä kyvykkyyttä agentti osaa käyttää? | Muodosta speksi tarpeesta |
| Workflow | Miten työ etenee tilojen ja päätösten kautta? | Ominaisuus ideasta hyväksyntään |
| Instruktio | Miten agentin pitää käyttäytyä tässä ympäristössä? | Älä committaa salaisuuksia |
| Template | Mitä tietoja tuotoksessa pitää olla? | ADR- tai tehtäväpohja |
| Standardi | Mitä yhteistä käytäntöä ratkaisu noudattaa? | Taulujen nimeäminen |
| Työkalu | Miten agentti lukee tai muuttaa ulkoista tilaa? | Git, test runner tai MCP-palvelu |
| Hook | Mitä suoritetaan tietyn tapahtuman yhteydessä? | Formatter ennen committia |

Erottelu vähentää ylilatausta. Esimerkiksi tietoturvasääntö ei tarvitse omaa
workflowta, eikä monivaiheinen julkaisu mahdu hyvin yhteen skill-ohjeeseen.

## Hyvän skillin rajapinta

Skill kuvaa ainakin:

- nimen ja tarkoituksen;
- aktivointiehdot ja tilanteet, joissa sitä ei käytetä;
- vaaditut syötteet;
- työvaiheet ja hyväksyntäpisteet;
- odotetut tuotokset;
- validoinnin;
- turvallisuus- ja keskeytysehdot;
- suhteen mahdolliseen tehtävämuistiin ja muihin kyvykkyyksiin.

Skill ei saa olettaa tietoa, jota se ei käske etsimään tai pyytämään. Sen pitäisi
olla riittävän rajattu, jotta tulosta voidaan arvioida.

## Capabilities over workflows

Skill tarjoaa nimetyn kyvykkyyden, jota voidaan käyttää itsenäisesti, kun sen
tarvitsema intentio ja konteksti ovat riittävän selvät. Workflow kuvaa yhden
mahdollisen tavan yhdistää kyvykkyyksiä, päätöspisteitä ja ulkoisia toimintoja.
Se ei tee kaikista vaiheista pakollisia eikä tarkoita, että skill käynnistää
automaattisesti seuraavan.

## Skillien koostaminen

Workflow voi käyttää skillsejä tarpeen mukaan:

```text
tarve
  -> grill-me (jos epäselvä tai riskialtis)
  -> to-spec
  -> to-tickets (jos muutos vaatii jaon)
  -> implement
  -> code-review
  -> hyväksyntä
```

Koostaminen ei tarkoita, että skill kutsuu aina seuraavaa skilliä automaattisesti.
Selkeä tuotosrajapinta helpottaa sekä ihmisen että eri harnessin käyttöä.

Esimerkkivastuut:

- `to-spec` lukee tarpeen ja relevantin nykykontekstin, tuottaa speksin eikä toteuta.
- `to-tickets` lukee hyväksytyn speksin, tuottaa toimitettavat tehtävät eikä muuta rajauksia.
- `implement` lukee tehtävän, speksin tai selkeän muutospyynnön, toteuttaa sekä
  kirjaa validoinnin.
- `code-review` lukee diffiin liittyvän tavoitteen ja odotetun käyttäytymisen,
  etsii konkreettiset riskit eikä korjaa löydöksiä automaattisesti.

## Missä skill kuuluu ylläpitää

Erota neljä kysymystä: mitä skill määrittelee, löytääkö työkalu sen,
latautuuko se pyydettäessä ja pystyykö toinen skill käyttämään sitä?
Jos vain ihminen voi käynnistää katselmoinnin, orkestroija joutuu pysähtymään
siihen. Jos katselmoinnin voi ladata agentti, se ei silti saa julkaista kommentteja
ilman valtuutusta. Nimen näkeminen vastauksessa ei todista latausta.

Tiimi voi kopioida tarvittavat kyvykkyydet omaan nimiavaruuteensa. Tarkista
myös sisäiset kutsut, pohjat ja käyttöehdot. Kokeile projektia ympäristössä,
johon henkilökohtaisia skillejä ei ole asennettu. Itsenäisen kopion ylläpidosta
vastaa tiimi. [Esimerkki projektin ohjeesta](../../resources/agentic-engineering/templates/PROSESSI.md).

| Taso | Sisältö | Esimerkki |
| --- | --- | --- |
| Yleinen | Teknologiasta ja organisaatiosta riippumaton prosessi | `to-spec` |
| Henkilökohtainen | Kehittäjän oma toistuva työtapa | Oma review- tai viestintäskill |
| Organisaatio | Yhteiset politiikat ja toimituskäytännöt | Secure coding -review |
| Asiakas | Asiakkaan ympäristö, prosessit ja rajoitteet | Julkaisun hyväksymisprosessi |
| Repository | Koodikannan tarkka rakenne ja komennot | LikeC4-mallin päivitys |

Tässä kokonaisuudessa yleisten henkilökohtaisten prosessiskillien konkreettiset
referenssitoteutukset ylläpidetään
[dotfiles-repossa](https://github.com/ohanhimaki/dotfiles). Asiakas- ja
repositorykohtainen tieto pysyy omassa kontekstissaan.

## Nimeäminen ja törmäykset

- Käytä tehtävää kuvaavaa nimeä, ei epämääräistä `helper`-nimeä.
- Lisää namespace, jos yhteinen nimi voi törmätä: esimerkiksi `team/to-spec` tai
  `customer-x/deploy-review`, jos harness tukee mallia.
- Dokumentoi lähde, versio ja omistaja.
- Vältä saman skillin kopioita eri tasoilla. Tee projektikohtainen lisäohje tai
  wrapper, jos työkalun malli sallii sen.
- Testaa precedence käytetyissä työkaluissa. Globaali ja lokaali samanniminen skill
  voivat käyttäytyä eri tavalla eri harnesseissa.

Polku `.agents/skills/<skill>/SKILL.md` on käyttökelpoinen yhteinen esimerkkimalli,
ei kaikkien agenttityökalujen standardi. Tarvittaessa bootstrap tekee symlinkit
harness-kohtaisiin sijainteihin.

## Versiointi ja jakelu

Vaihtoehtoja:

- **Symlink dotfiles-reposta:** helppo henkilökohtainen käyttö, välitön päivitys.
- **Git submodule tai package:** tarkka versio, mutta lisää ylläpitoa.
- **Bootstrap-kopio:** toimii ilman symlink-tukea, mutta voi vanhentua.
- **Projektikohtainen kopio:** helppo löytää, mutta johtaa helposti haarautumiseen.

Valitse pienin malli, joka ratkaisee jakelun ja version lukituksen tarpeen.
Tuotantokriittisessä ympäristössä skill-version pitää olla jäljitettävissä.

## Skill ei korvaa validointia

Hyvä ohje vähentää virheitä. Testi tai analyysi havaitsee ne deterministisemmin.
Kun sama sääntö voidaan toteuttaa lintterillä, testillä tai käyttöoikeudella,
guardrail kannattaa sijoittaa myös sinne eikä vain luonnollisen kielen ohjeeseen.
