# AI-kehitys monirepo-ympäristössä

Tämä on referenssi kehittäjän paikallisesta workspacesta, jossa useita asiakkaan tai
tuotteen repositoryja käsitellään rinnakkain. Rakenne ei ole asennettava framework
eikä ainoa oikea tapa.

## Hyödyt

- Saadaan automaattisesti tietoa upstreamista tähän projektiin
- Voidaan välttää ai-kontekstin, best-practices ja skillsien monistaminen.

## Ongelmia

Mitä ongelmia tässä nyt sitte on, miksei voi vaan kloonata kaikkia repoja ja alkaa töihin?

Kontekstin entrypoint (AGENTS.md, CLAUDE.md) pitäis saada juureen, mutta silti versionhallintaan.
Ei välttämättä haluta kloonata repositoryjä toisten repositoryjen kansiorakenteen sisälle, koska se aiheutta omia ongelmiansa:
pitää joko lisätä kansio .gitignore-tiedostoon (rikkoo työkaluissa mm. hakutoiminnallisuuksia) tai lisätä submodulena (aiheuttaa ehkä ylimääräistä päänvaivaa).

## Ratkaisu

Lähdetään rakentamaan tiedostorakennetta esimerkiksi tähän malliin.

```
aidrivenworkflow/
├── local-dev/              # kehittäjän oma kansio, voi olla local git jos haluaa
│   └─ tasks/               # sisältönä localissa lyhyen elinkaaren tavaraa, esim taskien ideointia jne.
│
├── central-context/        # kehitystiimin yhteinen konteksti ai työkaluille, voi olla oma, tai keskitetysti esim ympäristön infrat sisältävässä repossa.
│   ├─ docs/                # Yhteinen domain-, teknologia- ja arkkitehtuurikonteksti.
│   ├─ README.md            # Kuvaus projektista, kehitys envin setup ohjeet.
│   ├─ setup.ps1            # Bootstrap Windowsille.
│   ├─ setup.sh             # setup scriptit voivat sisältää myös mm. ympäristön repojen kloonaamisen komennot.
│   └─ root-ai-files/       # Tänne tulee esim AGENTS.md, joka symlinkillä osoitetaan projektin juureen
│     ├─ skills/            # täällä on ympäristön yhteisiä skillsejä,
│     │  ├─── definition-of-done-and-next-steps/SKILL.md   # kehitystiimin yhteisiin käytänteisiin ohjaavia ai-skillsejä
│     │  └─── best-practices/SKILL.md
│     └───── AGENTS.md          # AI työkalujen entrypoint
│
├── company-portal/         # Ympäristön lähdekoodeja
│   ├─ docs/                # sisältävät repokohtaisen dokumentaation
│   └─ AGENTS.md            # voi sisältää omia conteksti-filuja.
└── finance/                # Ympäristön lähdekoodeja, domainin monoliitti repo
```

Tämän jälkeen `central-context/setup.ps1` tai `setup.sh` luo workspace-juureen
`AGENTS.md`:n ja `.agents/skills/`-hakemiston symlinkkeinä. Jos symlink ei onnistu,
PowerShell-versio käyttää kopiota ja kertoo siitä.

## Omistajuus ja elinkaari

| Osa | Omistaja | Elinkaari |
| --- | --- | --- |
| `central-context/` | Asiakas-/platform-tiimi | Pitkäikäinen, versionhallittu |
| Repositoryn oma `AGENTS.md` ja `docs/` | Repositoryn ylläpitäjät | Päivittyy koodin kanssa |
| `.agents/skills/` | Skillin määritelty omistaja | Versioitu; bootstrap jakaa |
| `local-dev/tasks/` | Tehtävän tekijä tai tiimi | Tehtäväkohtainen, arkistoidaan tai poistetaan |
| Repositoryn worktree | Kehittäjä | Branchin tai tehtävän elinkaari |

## Kontekstin discovery

1. Workspace-juuren `AGENTS.md` kertoo yhteiset rajat ja linkit.
2. Kohderepon `AGENTS.md`/README kertoo repo-kohtaisen kontekstin ja validoinnin.
3. `central-context/docs/` tarjoaa yhteisen domain-, teknologia- ja arkkitehtuuritiedon.
4. Jos tehtävämuisti on käytössä, se kertoo työn nykytilan ja viittaa tarvittaviin
   lähdeartefakteihin.
5. Syvempi tieto ladataan tarpeen mukaan, ei kokonaan joka tehtävään.

`central-context/` voi olla erillinen customer home -repo: asiakkaan ympäristön
yhteinen aloituspiste, joka ei omista yksittäisten sovellusten lähdekoodia. Pienessä
ympäristössä sama sisältö voi olla yhden päärepon `docs/`-kansiossa. Erillinen repo
on perusteltu vasta, kun yhteisellä tiedolla on useita kuluttajia ja selkeä omistaja.

Eri harnessit löytävät ohjeet ja skillsit eri tavoin. `.agents/skills/` on tämän
esimerkin kanoninen workspace-polku. Bootstrap voidaan sovittaa tekemään siitä
harness-kohtaiset symlinkit.

## Yhden ja usean repon vaihtoehdot

Yhden repon projektissa yhteinen konteksti, mahdollinen tehtävämuisti ja projektikoodi
voivat olla samassa repossa. Erillinen `central-context` on hyödyllinen vasta, kun
samaa tietoa kuluttaa usea repo tai omistajuus on aidosti yhteinen.

Monirepo-muutoksessa yhteinen muutosspeksi ja task state voivat sijaita
`local-dev/tasks/<id>/`-kansiossa tai yhteisessä tikettijärjestelmässä. Jokainen repo
säilyttää omat branchinsa, PR:nsä ja validointinsa. Git worktreet voivat auttaa
rinnakkaisissa brancheissa, mutta niitä ei tarvita tavalliseen sarjatyöhön.

## Skillien rajaus

Tämän esimerkin kaksi skilliä havainnollistavat asiakas- tai workspace-tason
käytäntöjä. Yleisten henkilökohtaisten kyvykkyyksien, kuten `grill-me`, `to-spec`,
`to-tickets`, `implement` ja `code-review`, referenssitoteutukset ylläpidetään
[dotfiles-repossa](https://github.com/ohanhimaki/dotfiles), ei tässä esimerkissä.

Laajempi perustelu löytyy
[agentic engineering -playbookista](../../playbook/agentic-engineering/README.md).
