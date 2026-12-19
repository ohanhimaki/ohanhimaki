# Kehitysprosessi: kaksi toisiinsa liittyvää loopia

Prosessi voidaan hahmottaa kahdeksi palautesilmukaksi. Ne ovat oppimista helpottava
malli, eivät pakollinen vaiheistus, komentoketju tai työkalurakenne.

## Definition loop

1. **Tarpeen selvitys:** mikä ongelma ratkaistaan, kenelle ja miksi?
2. **Speksi:** mikä käyttäytyminen muuttuu, mikä jää ulkopuolelle ja miten onnistuminen todetaan?
3. **Tehtäviksi jako:** mikä voidaan toteuttaa ja validoida yhtenä hallittavana muutoksena?

Looppiin palataan, kun toteutus paljastaa ristiriidan, puuttuvan vaatimuksen tai
väärän oletuksen. Speksi ei ole lukko. Se on näkyvä nykyinen yhteisymmärrys.

## Delivery loop

1. **Toteutus:** pieni, rajattu muutos nykyisiä käytäntöjä seuraten.
2. **Code review:** oikeellisuus, ylläpidettävyys, turvallisuus ja rajaus.
3. **Automaattinen validointi:** testit, build, lint, analyysit ja sopimustestit.
4. **Manuaalinen testaus:** todellinen käyttötilanne ja hyväksymiskriteerit.
5. **Palaute ja iterointi:** havainto luokitellaan ja ohjataan oikeaan kohtaan.

Automaattinen validointi kannattaa ajaa myös toteutuksen aikana. Review voi alkaa
ennen kuin koko ominaisuus on valmis, jos riskialtis suunta halutaan varmistaa.

## Skillit kyvykkyyksinä

Seuraavat nimet ovat esimerkkejä yleisistä prosessiskilleistä:

| Skill | Vastuu | Tyypillinen tuotos |
| --- | --- | --- |
| `grill-me` | Haastaa oletukset ja etsii puuttuvat päätökset | Kysymykset, riskit ja vaihtoehdot |
| `to-spec` | Muotoilee tarpeen toteutuskelpoiseksi kuvaukseksi | Speksi ja hyväksymiskriteerit |
| `to-tickets` | Jakaa hyväksytyn speksin toimitettaviin osiin | Tehtävät, riippuvuudet ja validointi |
| `implement` | Toteuttaa rajatun tehtävän ja todentaa sen | Koodi, testit ja toteutusraportti |
| `code-review` | Arvioi muutoksen suhteessa tavoitteeseen ja riskiin | Priorisoidut havainnot |

Jokainen kyvykkyys voidaan käynnistää itsenäisesti riittävän selkeästä syötteestä.
Nämä eivät ole pakollinen komentoketju. Pieni dokumentaatiokorjaus voi tarvita vain
toteutuksen ja linkkitarkistuksen. Epäselvä cross-repo-ominaisuus voi kiertää
`grill-me`- ja `to-spec`-kyvykkyyksien välillä useita kertoja.

Tuotantoskillsit kuuluvat [dotfiles-repoon](https://github.com/ohanhimaki/dotfiles).
Tässä repossa kuvataan niiden vastuut ja yhteistoiminta.

## Työnkulku tehtävätyypeittäin

### Ominaisuus

- Selvitä käyttäjän tarve ja nykyinen käyttäytyminen.
- Kirjaa rajaus, hyväksymiskriteerit ja ei-tavoitteet.
- Tunnista käyttöliittymä-, data-, integraatio- ja migraatiovaikutukset.
- Toteuta pieninä pystysuuntaisina osina, jos ominaisuus on suuri.
- Tee automaattinen ja manuaalinen hyväksymistestaus.

### Bugikorjaus

- Kuvaa havaittu ja odotettu käyttäytyminen sekä toisto-ohje.
- Rajaa juurisyy; älä oleta ensimmäistä selitystä oikeaksi.
- Lisää regressiotesti, jos vika voidaan todentaa deterministisesti.
- Korjaa juurisyy ja tarkista lähialueen regressioriski.
- Dokumentoi operatiivinen havainto runbookiin, jos se auttaa seuraavaa häiriötä.

### Refaktorointi

- Kirjaa säilytettävä käyttäytyminen ja muutoksen syy.
- Varmista testiturva ennen rakenteen muutosta.
- Erota käyttäytymismuutos omaksi tehtäväkseen, jos mahdollista.
- Mittaa tavoiteltu parannus: yksinkertaisuus, suorituskyky tai muutettavuus.

### Selvitys tai spike

- Rajaa kysymys, lopetusehto ja päätös, jota selvitys tukee. Lisää timebox, kun se
  auttaa hallitsemaan kustannusta tai epävarmuutta.
- Salli kokeellinen koodi, mutta merkitse sen elinkaari.
- Raportoi havainnot, epävarmuudet ja suositus.
- Älä esitä prototyyppiä tuotantovalmiina toteutuksena.

### Tekninen ylläpito

- Kuvaa nykyinen riski ja päivityksen vaikutus.
- Tarkista release notes, migraatiot ja yhteensopivuus.
- Pidä päivitys erillään tarpeettomasta refaktoroinnista.
- Varmista rollback tai muu palautumiskeino riskin mukaan.

### Dokumentaatiomuutos

- Tunnista tiedon omistaja ja lähde.
- Päivitä linkitetyt indeksit, mallit ja ristiviittaukset.
- Tarkista, ettei uusi teksti ole ristiriidassa koodin tai standardin kanssa.
- Koodiesimerkki validoidaan tai merkitään havainnollistavaksi.

## Palautteen luokittelu

Alla on yksi esimerkki omilla skilleilläni. Jos katselmoinnissa löytyy virhe,
palaan toteutukseen. Jos käyttäjä muuttaa tavoitetta, tarkistan ensin speksin
ja tehtäväjaon. Puuttuva päätös vie takaisin haastatteluun.

![Toteutusvirhe palautuu toteutukseen, uusi vaatimus määrittelyyn.](../../resources/agentic-engineering/images/loopit.svg)

| Havainto | Merkitys | Toimenpide |
| --- | --- | --- |
| Toteutusvirhe | Toteutus ei vastaa hyväksyttyä speksiä | Korjaa delivery-loopissa, lisää testi tarvittaessa |
| Speksivirhe | Hyväksytty käyttäytyminen ei ratkaise tarvetta | Palaa definition-looppiin ja päivitä speksi |
| Epäselvä vaatimus | Speksistä ei voi päätellä odotettua tulosta | Pyydä päätös, kirjaa tulkinta ja hyväksymiskriteeri |
| Scope change | Halutaan aiemmin rajauksen ulkopuolinen muutos | Arvioi vaikutus, hyväksy uusi rajaus ja pilko tarvittaessa |

Luokittelu estää sen, että agentti korjaa speksiä huomaamatta koodissa tai kasvattaa
tehtävää jokaisen testikommentin perusteella.

## Hyväksyntäpisteet

Hyväksyntä kannattaa pyytää ainakin, kun:

- vaihtoehdot muuttavat arkkitehtuuria tai käyttäjäkokemusta olennaisesti eikä
  päätöstä tai valtuutusta ole jo annettu;
- puuttuva tieto muuttaa rajauksen;
- muutos koskee tuotantodataa, oikeuksia tai ulkoista palvelua;
- peruuttaminen on vaikeaa tai kallista;
- manuaalinen testi vaatii liiketoiminnan tulkintaa.

Kevyt työnkulku riittää, kun muutos on pieni, palautettava, hyvin määritelty ja
nykyiset tarkistukset kattavat riskin. Prosessin arvo tulee epävarmuuden
vähentämisestä, ei dokumenttien määrästä.

## Definition of Done

Tehtäväkohtainen lista voittaa yleisen listan. Hyvä perusrunko:

- hyväksymiskriteerit täyttyvät;
- muutos on reviewattu riskin edellyttämällä tavalla;
- relevantit automaattiset tarkistukset menevät läpi;
- tarvittava manuaalinen testaus on tehty;
- dokumentaatio ja migraatio-ohjeet on päivitetty;
- integraatio- ja tietoturvavaikutukset on käsitelty;
- keskeneräiset asiat ja seuraavat askeleet ovat näkyviä.
