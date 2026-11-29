# Agent harness ja työkalut

Agent harness on ympäristö, jossa malli tekee kehitystyötä. Coding CLI, IDE-agentti
tai oma orkestrointipalvelu voi toimia harnessina.

## Mitä harness tarjoaa

- mallin ja mahdollisen mallivalinnan;
- keskustelun ja agent loopin;
- kontekstin discovery- ja precedence-säännöt;
- tiedosto-, shell-, selain- ja muut työkalut;
- oikeudet, sandboxin ja hyväksyntäpyynnöt;
- skillsit, promptit tai komennot;
- mahdolliset subagentit ja orkestroinnin;
- hookit, lokit ja istuntohistorian.

Sama malli voi käyttäytyä eri harnesseissa eri tavalla, koska työkalut, konteksti ja
oikeudet muuttuvat.

## Siirrettävä ydin ja harness-kohtainen sovitus

### Mahdollisimman siirrettävää

- speksi ja hyväksymiskriteerit;
- mahdollinen tehtävämuisti;
- repositoryn arkkitehtuuri- ja domain-dokumentaatio;
- build-, testi- ja lint-komennot;
- skillin vastuu, syötteet ja tuotokset;
- review- ja turvallisuusperiaatteet.

### Usein harness-kohtaista

- skillien tiedostomuoto ja discovery;
- `AGENTS.md`- tai muun instruktiotiedoston precedence;
- työkalukutsujen syntaksi;
- subagenttien käyttö;
- hyväksyntä- ja sandbox-malli;
- hookien ja MCP-palvelinten konfiguraatio;
- istunnon jatkaminen ja muistin tiivistys.

Dokumentoi oletukset. Älä kutsu tiedostorakennetta yleiseksi standardiksi ilman
työkalukohtaista todistetta.

## Mallin valinta

Mallia ei tarvitse valita vain koon perusteella. Arvioi:

- tehtävän päättelyn ja kontekstin vaikeus;
- työkalujen käytön luotettavuus;
- viive ja kustannus;
- datan käsittelyehdot;
- toistettavuus ja evaluointitulokset;
- onko nopea malli riittävä rajattuun alitehtävään.

Kriittinen työ tarvitsee edelleen validoinnin mallista riippumatta.

## Oikeudet ja sandbox

Anna pienimmät tehtävän vaatimat oikeudet:

- luku ennen kirjoitusta;
- workspace-kirjoitus ennen koko koneen kirjoitusoikeutta;
- erillinen hyväksyntä verkolle, tuotantoon ja salaisuuksiin;
- tarkat kohteet tuhoaville toimille;
- lokitus ulkoisiin järjestelmiin tehdyistä muutoksista.

Oikeus pyytää hyväksyntää ei tarkoita oikeutta laajentaa tehtävän tavoitetta.

## MCP, scriptit ja suorat työkalut

- **Suora CLI tai scripti:** hyvä paikalliseen, deterministiseen ja versionhallittuun toimintaan.
- **MCP:** hyödyllinen yhteiseen, tyypitettyyn pääsyyn palveluihin ja resursseihin.
- **API-integraatio:** sopii vakaaseen automaatioon, jos ylläpito perustellaan.
- **UI-automaatio:** viimeinen vaihtoehto, kun vakaampaa rajapintaa ei ole.

Älä lisää MCP-palvelinta tai orkestrointikehystä vain siksi, että agentti voi käyttää
sitä. Aloita nykyisillä build-, testi- ja versionhallintatyökaluilla.

## Subagentit ja rinnakkaisuus

Rinnakkaisuus auttaa, kun osatehtävät ovat aidosti riippumattomia ja tuotokset voidaan
yhdistää deterministisesti. Se lisää koordinaatiota, kontekstin kopiointia ja
ristiriitojen riskiä.

Hyvä delegointi kertoo:

- rajatun tavoitteen;
- sallitut tiedostot tai järjestelmät;
- vaaditun lähdekontekstin;
- odotetun tuotoksen ja validoinnin;
- kuka yhdistää tulokset.

Yksi agentti on usein parempi pienessä muutoksessa.
