# Konteksti ja dokumentaatio

Agentti ei tunne järjestelmää keskustelun alussa. Luotettava työ vaatii, että
olennainen tieto voidaan löytää ilman alkuperäisen kehittäjän muistia.

## Kaksi dokumentaation kohdetta

### Järjestelmää kuvaava dokumentaatio

Pitkäikäinen tieto, joka säilyy yksittäisen tehtävän yli:

- sanasto ja domain-malli;
- liiketoimintasäännöt;
- arkkitehtuuri ja integraatiot;
- ADR:t ja standardit;
- kehitys- ja käyttöohjeet;
- runbookit;
- repositoryn `AGENTS.md`.

### Työtä kuvaava dokumentaatio

Rajattuun muutokseen liittyvä tieto:

- tavoite ja rajaus;
- muutosspeksi ja hyväksymiskriteerit;
- nykytila, checklist ja worklog;
- avoimet kysymykset ja tehdyt päätökset;
- validointitulokset ja handoff.

Työdokumenttia ei pidä kasvattaa pysyväksi järjestelmädokumentaatioksi. Tehtävän
lopussa hyödyllinen tieto konsolidoidaan oikeaan pysyvään paikkaan.

## Artefaktien käsitteelliset vastuut

Sama Markdown-tiedosto tai tiketti voi yhdistää useita rooleja. Käsitteellinen
erottelu auttaa silti pitämään tiedon tarkoituksen ja ensisijaisen lähteen selvänä:

| Artefakti | Ensisijainen vastuu | Ei ensisijaisesti kuvaa |
| --- | --- | --- |
| Specification | Tavoite, rajaus, odotettu käyttäytyminen ja hyväksymiskriteerit | Toteutuksen tämänhetkinen tila |
| Task plan | Toteutettavat kokonaisuudet, riippuvuudet ja tehtäväkohtainen validointi | Työn aikana kertynyttä tilaa tai worklogia |
| Task memory | Nykytila, päätökset, blockerit, validointitulokset ja handoff | Järjestelmän pitkäikäistä nykytilaa |
| Validation evidence | Mitä tarkistettiin, miten ja millä todellisella tuloksella | Käyttäjän hyväksyntää tai tuotantoon julkaisua |
| Living documentation | Toteutettu ja riittävästi todennettu järjestelmän nykytila | Suunniteltua muutosta ilman selvää tilamerkintää |
| ADR | Merkittävän, pitkäikäisen arkkitehtuuripäätöksen syy ja trade-offit | Tehtävän koko tapahtumahistoria |

Roolit eivät vaadi kuutta erillistä tiedostoa. Pienessä muutoksessa keskustelu ja
diffi voivat riittää. Laajassa työssä erilliset lähteet voivat vähentää kopiointia ja
selkeyttää omistajuutta. Kun rooleja yhdistetään, suunniteltu, toteutettu, validoitu
ja hyväksytty tila erotetaan toisistaan.

## Living documentation

Dokumentaatio on elävää, kun sillä on:

- nimetty omistajuus;
- luonnollinen päivityspiste samassa muutoksessa kuin koodi;
- löydettävä sijainti ja linkitys;
- tapa havaita vanhentuminen;
- riittävä tarkkuus todelliseen työhön.

Versionhallinta, Markdown ja lähellä koodia oleva sijainti helpottavat tätä, mutta
eivät yksin takaa ajantasaisuutta.

Käytännön dokumentaatiotyypit ja kaksitasoinen central/project-rakenne löytyvät
[esimerkkidokumentaatiosta](../../resources/example-documentation/README.md).

## AGENTS.md entrypointina

`AGENTS.md` voi ohjata ihmisen ja agentin oikeisiin lähteisiin. Hyvä entrypoint on
lyhyt ja sisältää:

- järjestelmän tarkoituksen ja tärkeät rajat;
- ensisijaiset build-, testi- ja validointikomennot;
- turvallisuus- ja datankäsittelysäännöt;
- linkit arkkitehtuuriin, standardeihin ja repo-kohtaisiin ohjeisiin;
- tiedon siitä, mitä skillssejä käytetään ja mistä ne löytyvät.

Kaikkea dokumentaatiota ei kopioida `AGENTS.md`:hen. Pitkä tiedosto kuluttaa
kontekstia jokaisessa tehtävässä ja vanhenee helposti useasta kohdasta.

`AGENTS.md` ei ole kaikkien harnessien virallinen tai identtisesti tulkittu
standardi. Tarkista käytetyn työkalun discovery- ja precedence-säännöt.

## Progressive loading

Kontekstin lataus voidaan tehdä portaittain:

1. Lue workspace- tai repo-tason entrypoint.
2. Tunnista tehtävän koskettamat moduulit ja dokumentaatiotyypit.
3. Lue niiden paikalliset ohjeet ja lähdekoodi.
4. Hae syvempiä ADR:iä, runbookeja tai standardeja vasta tarpeeseen.
5. Tarkista ristiriidassa olevan tiedon omistaja ja tuoreus.

Tavoite on välttää sekä kontekstin puute että koko ympäristön lataaminen jokaiseen
tehtävään.

## Arkkitehtuuri ja päätökset

- **Architecture-as-code** kertoo rakenteesta koneellisesti luettavassa muodossa.
- **ADR** kertoo miksi merkittävä päätös tehtiin ja mitä vaihtoehtoja hylättiin.
- **Reference architecture** näyttää suositellun ratkaisumallin.
- **Deviation** kertoo, miksi projekti poikkeaa yhteisestä standardista.
- **Integration doc** kertoo sopimukset, omistajuudet ja virhetilanteet.
- **Runbook** kertoo, miten järjestelmää operoidaan ja palautetaan.

[LikeC4-esimerkki](../likec4.md) näyttää, miten laaja rakenne voidaan tarjota
agentille pienellä kontekstikululla.

## Konsistenssi ja lähteet

Kun sama tieto on monessa paikassa, nimeä ensisijainen lähde. Esimerkiksi:

- rajapintasopimus: versionhallittu schema tai palvelun lähdekoodi;
- tiimistandardi: central context -repo;
- projektipoikkeus: projektirepon deviation-dokumentti;
- tehtävän nykytila: tehtävämuisti tai muu sovittu tilalähde;
- toteutunut käyttäytyminen: testit ja tuotantokoodi.

Ristiriita ei ratkea sillä, että agentti valitsee pisimmän tiedoston. Ristiriita
nostetaan näkyväksi, omistaja ratkaisee sen ja lähteet korjataan.

## Salaisuudet ja asiakasdata

Kontekstin saatavuus ei oikeuta tallentamaan kaikkea versionhallintaan.

- Tokenit, salasanat ja yhteysmerkkijonot kuuluvat secrets-ratkaisuun.
- Henkilö- ja asiakasdataa ei kopioida promptteihin tai esimerkkeihin ilman lupaa.
- Lokiesimerkit anonymisoidaan.
- Tehtävämuistin retention ja käyttöoikeudet suunnitellaan tiedon herkkyyden mukaan.
- Ulkoisen mallipalvelun dataehdot tarkistetaan organisaation käytäntöjen mukaan.
