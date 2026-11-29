# Kehittäjäkokemus ja asteittainen käyttöönotto

## Eteneminen pienestä alkaen

### 1. Avustettu työ

- Käytä agenttia selityksiin, testiehdotuksiin ja pieniin korjauksiin.
- Tarkista jokainen diffi ja aja nykyiset testit.
- Kerää toistuvat kontekstipuutteet.

### 2. Repo valmiiksi agenteille

- Lisää lyhyt entrypoint ja oikeat build/test-komennot.
- Kirjaa tärkeät domain-termit ja arkkitehtuurilinkit.
- Siirrä pysyvä tekninen tieto versionhallittuun, koneellisesti luettavaan muotoon.

### 3. Näkyvä tehtävätila

- Käytä speksiä ja hyväksymiskriteerejä keskisuurissa muutoksissa.
- Ulkoista tehtävämuisti pitkissä ja siirtyvissä töissä.
- Luokittele palaute toteutus-, speksi- ja scope-muutoksiin.

### 4. Uudelleenkäytettävät skillsit

- Tee skill vasta toistuvasta, suhteellisen vakaasta työtavasta.
- Rajaa syötteet, tuotokset ja validointi.
- Testaa käytetyissä harnesseissa.

### 5. Mittaaminen ja orkestrointi

- Lisää evaluointeja toistuviin virheisiin.
- Lisää rinnakkaisuutta tai automaatiota vasta, kun pullonkaula tunnetaan.

## Kehittäjän pikaohje

### Aloita tehtävä

1. Kerro tavoite ja käyttäjälle näkyvä tulos.
2. Anna tai pyydä agenttia etsimään relevantti repo-konteksti.
3. Rajaa ei-tavoitteet ja riskialueet.
4. Sovi hyväksymiskriteerit.
5. Valitse kevyt keskustelu tai pysyvä tehtävämuisti työn koon mukaan.

### Työn aikana

- Pyydä havaintoja ja vaihtoehtoja ennen merkittävää päätöstä.
- Pidä tehtävän nykytila ja päätökset ajan tasalla.
- Aja halvat tarkistukset aikaisin.
- Anna palaute havaintona: odotettu, toteutunut ja miten se toistetaan.
- Luokittele palaute ennen scopea muuttavaa korjausta.

### Jatka keskeytynyttä tehtävää

1. Lue tavoite ja saatavilla oleva nykytila. Jos tehtävämuisti on käytössä, tarkista
   sen ajantasaisuus ja seuraavat askeleet.
2. Tarkista Git-tila ja viimeisimmät muutokset.
3. Varmista avoimet päätökset ja validointitulokset.
4. Päivitä vanhentunut yhteenveto ennen uutta toteutusta.

### Vaihda agenttia tai harnessia

- Siirrä tavoite, relevantit lähdeartefaktit, nykytila ja validointikomennot.
- Älä oleta skillien tai instruktioiden löytyvän samasta polusta.
- Kerro tehdyt muutokset, tuntemattomat asiat ja turvallisuusrajat.
- Varmista uusi ympäristö pienellä read-only-tehtävällä ennen laajaa muutosta.

### Lopeta tehtävä

- Vertaa tulosta hyväksymiskriteereihin.
- Raportoi ajetut tarkistukset täsmällisesti.
- Kerro tekemättömät asiat ja cross-repo-vaikutukset.
- Konsolidoi pysyvä tieto oikeaan dokumenttiin, testiin tai skilliin.
- Arkistoi tehtävämuisti sovitun retention mukaan.

## Hyvän palautteen kaava

```text
Konteksti: missä ja millä syötteellä testasin.
Odotin: käyttäjälle näkyvä tai tekninen odotus.
Toteutui: havaittu tulos ja virhe.
Rajaus: korjataanko nykyiseen tehtävään vai arvioidaanko uutena muutoksena.
```

Kuva, loki tai toisto-ohje auttaa, kun se ei sisällä salaisuuksia tai asiakasdataa.

## Yleiset epäonnistumismallit

- Epäselvä tavoite korvataan agentin oletuksella.
- Keskusteluhistoria toimii ainoana speksinä.
- `AGENTS.md` kasvaa koko dokumentaation kopioksi.
- Agentti muuttaa scopea korjatessaan palautetta.
- Testien läpäisy tulkitaan automaattisesti käyttäjän hyväksynnäksi.
- Skill luodaan yhden poikkeustapauksen perusteella.
- Prosessi vaatii raskaan speksin myös yhden rivin korjaukseen.
- Useita agentteja käytetään ilman selviä vastuita ja yhdistämistapaa.
- Harness-kohtainen toiminto kuvataan yleisenä standardina.
