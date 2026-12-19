# Tehtävä- ja muistinhallinta

Keskusteluhistoria on hyödyllinen työmuisti, mutta heikko ainoa totuuden lähde.
Historia voi tiivistyä, katketa, jäädä yhdelle kehittäjälle tai sisältää vanhentuneita
oletuksia. Tehtävän tila kannattaa ulkoistaa, kun työ kestää yhtä istuntoa pidempään
tai siirtyy ihmiseltä tai agentilta toiselle.

Tehtävämuisti ei ole jokaisen työn pakollinen artefakti. Task plan kuvaa aiottua
työtä; task memory kuvaa työn aikana muodostuvaa nykytilaa, päätöksiä ja näyttöä.
Ne voidaan pitää eri paikoissa tai yhdistää samaan tiedostoon, kun roolit erotetaan
selvästi.

## Kolme lähestymistapaa

| Malli | Hyödyt | Haitat | Sopii |
| --- | --- | --- | --- |
| Session-centric | Kevyt, ei ylimääräisiä tiedostoja | Heikko handoff ja pitkäaikainen jäljitettävyys | Pieni, yhden istunnon muutos |
| Task-centric | Tila, päätökset ja validointi näkyvät | Vaatii ylläpitoa ja arkistointia | Pitkä tai jaettu tehtävä |
| Hybridi | Keskustelu nopeaan työhön, tiedosto olennaiseen tilaan | Vaatii säännön siitä mitä kirjataan | Useimmat keskisuuret tehtävät |

## Task-centric-rakenne

Yksi jaettu Markdown-tiedosto voi sisältää:

- tavoitteen ja ei-tavoitteet;
- nykytilan;
- viitteet speksiin ja lähdedokumentaatioon;
- hyväksymiskriteerit;
- toteutuschecklistin;
- päätökset perusteluineen;
- avoimet kysymykset;
- validointitulokset;
- seuraavat askeleet;
- tiiviin worklogin.

Pohja: [TASK-template.md](../../resources/agentic-engineering/templates/TASK-template.md).

Tiedoston pitää kuvata nykyinen tila, ei kopioida jokaista agentin viestiä.

## Worklog yhdessä vai erikseen

### Sama tiedosto

Hyvä, kun yksi tekijä tai pieni joukko työskentelee sarjassa. Kaikki löytyy yhdestä
paikasta. Haittana tiedosto kasvaa ja rinnakkaiset muutokset aiheuttavat konflikteja.

### Erilliset merkinnät

Esimerkiksi `tasks/<id>/worklog/2026-11-29-olli.md`. Hyvä rinnakkaiseen työhön ja
auditointiin. Haittana löydettävyys ja kontekstikulutus heikkenevät, ellei päätehtävä
sisällä ajantasaista yhteenvetoa.

Käytännöllinen kompromissi: päätökset ja nykytila päätehtävässä, yksityiskohtaiset
merkinnät erikseen vain tarpeen mukaan.

## Vertailukriteerit

Muistimallia valittaessa arvioi:

- löytääkö uusi kehittäjä nykytilan ilman keskusteluhistoriaa;
- syntyykö Git-konflikteja rinnakkaisessa työssä;
- voiko tehtävän siirtää toiselle agentille tai harnessille;
- kopioidaanko sama tieto speksiin, tikettiin ja worklogiin;
- paljonko vanhaa tietoa ladataan jokaiseen istuntoon;
- säilyykö päätösten perustelu;
- voiko tiedosto sisältää arkaluonteista tietoa.

## Task-centric-mallin elinkaari

Kun tehtävämuisti otetaan käyttöön, sen tyypillinen elinkaari on:

1. **Luonti:** tehtävä saa tarvittavan tunnisteen, tavoitteen, omistajan ja tilan.
2. **Määrittely:** speksi, rajaus ja hyväksymiskriteerit tarkentuvat.
3. **Toteutus:** nykytila, päätökset ja validointi päivittyvät.
4. **Handoff tai tauko:** seuraava askel ja keskeneräiset riskit kirjataan.
5. **Valmis:** tulos linkitetään committeihin, PR:ään tai dokumentaatioon.
6. **Konsolidointi:** pysyvä tieto siirretään testeihin, ohjeisiin tai skilleihin.
7. **Arkistointi tai poisto:** retention määräytyy auditointi- ja tietosuojatarpeesta.

## Muistin konsolidointi

![Kolme kehittäjää ylläpitää yhden muutoksen tilaa.](../../resources/agentic-engineering/images/muutos.svg)

Yksi tapa toteuttaa tehtävämuisti on [muutosdokumentti](../../resources/agentic-engineering/templates/MUUTOS.md).
Sen ensimmäinen näkymä vastaa kysymykseen: mitä voin tehdä nyt ja mihin päätökseen
se perustuu? Kokeile sulkea keskustelu ja anna työ toiselle kehittäjälle.
Jos hänen täytyy kysyä, kumpi kahdesta rajauksesta hyväksyttiin, tallenna
puuttuva päätös ja peruste. Keskustelun kopioiminen siirtäisi saman tulkintatyön hänelle.

Yksi tiedosto sopii hyvin peräkkäiseen työhön. Rinnakkain toimivat kehittäjät
voivat päivittää omia tehtäväosioitaan ja sopia, kuka kokoaa yhteisen tilannekuvan.
Jos Jira omistaa tilan, säilytä tiedostossa tunniste ja jatko-ohje. Kahden
tilaluettelon ylläpito tuottaa helposti ristiriitaisia vastauksia.

Viimeistelyssä testaa, voiko ylläpitäjä toimia lukematta muutoshistoriaa.
Päivitä käyttöohjeet, sopimukset ja päätökset ennen arkistointia. Poisto sopii
vain sovittuun käytäntöön, jossa tarvittava historia todella säilyy muualla.

Tehtävän aikana löytynyt tieto siirtyy pysyvään muotoon, jos sillä on arvoa seuraavalle
tehtävälle:

- toistuva regressio → automaattinen testi;
- epäselvä domain-termi → sanasto;
- tärkeä arkkitehtuuriratkaisu → ADR;
- operatiivinen korjaus → runbook;
- toistuva agenttivirhe → parempi instruktio tai skill;
- manuaalinen tarkistus → scripti, testi tai CI-gate, jos mahdollista.

Kaikkea worklogia ei säilytetä. Pysyväksi nostetaan havainto, ei keskustelun koko
syntymähistoria.
