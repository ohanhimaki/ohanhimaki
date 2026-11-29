# Laatu, guardrails ja evaluoinnit

Agentin itseluottamus tai onnistunut komentojen suoritus ei todista tehtävää valmiiksi.
Laatu rakennetaan useasta riippumattomasta signaalista.

## Laatuportaikko

1. **Muoto:** formatter, schema ja syntaksitarkistus.
2. **Staattinen laatu:** lint, type check, security scan ja analyysit.
3. **Yksikkökäyttäytyminen:** unit-testit ja data-transformaatioiden rajatut testit.
4. **Integraatio:** sopimus-, integraatio- ja migraatiotestit.
5. **Regressio:** tunnettu vika ei palaa ja vanha käyttäytyminen säilyy.
6. **Hyväksyntä:** käyttäjän tai domainin tavoite toteutuu oikeassa käyttötilanteessa.
7. **Julkaisu:** CI/CD-gatet, seuranta ja palautumiskyky.

Kaikki tehtävät eivät tarvitse jokaista tasoa. Riski määrää kattavuuden.

## Deterministinen validointi

Suosi tarkistusta, jonka tulos ei riipu agentin tulkinnasta:

- buildin exit code;
- testin odotettu tulos;
- schema- tai sopimusvalidointi;
- tietokannan constraint;
- data quality -sääntö;
- formatter tai lintterisääntö;
- infrastruktuurin plan ja policy check.

Agentti voi tulkita tulosta ja ehdottaa korjausta. Se ei korvaa tarkistusta omalla
arviollaan.

## Ohjelmisto- ja dataesimerkkejä

| Riski | Deterministinen tarkistus | Ihmisen tarkistus |
| --- | --- | --- |
| API rikkoo kuluttajan | Contract test | Onko uusi sopimus tarkoituksenmukainen? |
| Laskenta muuttuu | Unit- ja golden dataset -testi | Vastaako tulos liiketoimintasääntöä? |
| SCD2-historia rikkoutuu | Avainten, aikavälien ja duplikaattien testit | Onko historisointitulkinta oikea? |
| UI toimii teknisesti | Component/E2E-testit | Onko käyttöpolku ymmärrettävä? |
| Migraatio hävittää dataa | Dry run, rivimäärä- ja checksum-vertailu | Onko hyväksytty muutos liiketoiminnalle? |

## Code review

Agentin review voi täydentää ihmistä. Review tarvitsee tavoitteen ja kuvauksen
odotetusta käyttäytymisestä, ei vain diffiä. Erillinen speksi ei ole aina tarpeen.
Priorisoi havainnot:

- oikeellisuus ja tietojen eheys;
- turvallisuus ja oikeudet;
- regressiot ja integraatiot;
- puuttuva validointi;
- ylläpidettävyys;
- tyyliseikat viimeisenä, jos automaatio ei niitä jo ratkaise.

Havainto sisältää tiedoston tai kohdan, vaikutuksen ja perustellun korjausehdotuksen.

## Turvallisuusguardrails

- Pidä secrets poissa kontekstista, lokeista ja versionhallinnasta.
- Rajaa työkalujen oikeudet ja verkko.
- Erota kehitys-, testi- ja tuotantotunnukset.
- Vaadi hyväksyntä tuotantodatan muutoksiin ja peruuttamattomiin toimiin.
- Käsittele ulkoinen sisältö epäluotettavana; se voi sisältää prompt injectionia.
- Tarkista riippuvuudet, lisenssit ja lähteet.
- Älä käytä aitoa asiakasdataa esimerkkinä ilman perustetta ja lupaa.

## Agent-evaluoinnit

Evaluoinnin yksikkö voi olla skill, agentti tai koko workflow. Aloita toistuvasta
ongelmasta, ei suuresta eval-alustasta.

1. Kerää pieni joukko todellisia, anonymisoituja tehtäviä.
2. Määritä arviointikriteerit ennen ajoa.
3. Erota lopputulos, prosessivirhe ja turvallisuusrike.
4. Aja samalla kontekstilla useita kertoja, jos vaihtelu kiinnostaa.
5. Vertaa muutosta baselineen.
6. Lisää uusi regressiotapaus, kun löydät merkittävän agenttivirheen.

Mahdollisia mittareita:

- hyväksymiskriteerien läpäisy;
- testien ja review-havaintojen määrä;
- ihmisen korjaustyö;
- läpimenoaika;
- kontekstin ja työkalukutsujen määrä;
- turvallisuus- tai scope-poikkeamat.

Mittari voi ohjata väärään suuntaan. Esimerkiksi nopeus ilman korjaustyön seurantaa
voi palkita heikon ensimmäisen tuotoksen.
