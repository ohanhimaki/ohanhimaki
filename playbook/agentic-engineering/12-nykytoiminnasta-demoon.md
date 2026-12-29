# Nykytoiminnasta esimerkkeihin ja demoon

Kun painan Julkaise ja saan vihreän kuittauksen, voinko jo soittaa
talousjohtajalle ja pyytää häntä avaamaan raportin? Kysymys kuulostaa helpolta,
kunnes huomaa, että kuittaus tulee yhdestä järjestelmästä ja raportti toisesta.

## Mitä nykyinen toteutus lupaa?

Reverse-spec tarkoittaa tässä nykyisen käyttäytymisen kuvaamista jälkikäteen.
Rajaa selvitys yhteen käyttäjän tavoitteeseen. Anna agentille tutkittava versio
ja pyydä sitä seuraamaan tapahtumaa siihen asti, kun joku käyttää tulosta.

```text
Seuraa ennusteen julkaisua painikkeesta raportin lukukyselyyn.
Milloin käyttäjä saa kuittauksen? Mikä voi vielä epäonnistua sen jälkeen?
Liitä jokaiseen havaintoon lähde ja kerro, miten sen voi toistaa.
Erota ajossa havaittu, koodista päätelty ja avoimeksi jäänyt.
Älä muuta sovellusta tai käynnistä oikeaa julkaisua.
```

Käyttöohje kertoo, mitä käyttäjälle on luvattu. Testi kertoo, mitä joku on
päättänyt tarkistaa. Kumpikin voi olla vanhentunut. Jos ne ovat ristiriidassa,
kirjaa molemmat ja etsi pienin turvallinen koe, joka erottaa tulkinnat.
Esimerkiksi pysäytetty tausta-ajo testiympäristössä tekee lyhyen odotusajan
näkyväksi. Tuoteomistaja ratkaisee erikseen, halutaanko toiminta säilyttää.

## Kenen näkökulma puuttuu?

Pyydä julkaisijaa ja raportin lukijaa kuvaamaan sama hetki omin sanoin.
Kysy ylläpidolta, mistä se tunnistaa kesken jääneen työn. Kehittäjä voi
osoittaa tapahtumien järjestyksen ja testaaja tilanteen, jossa kaksi
tulkintaa tuottaa eri tuloksen. Agentti voi ehdottaa kysymyksiä puuttuvalle
osallistujalle. Merkitse vastaukset avoimiksi, kunnes kyseinen henkilö vastaa.

## BDD ja Example Mapping

BDD:ssä (Behaviour-Driven Development) yhteistä käsitystä rakennetaan
konkreettisilla esimerkeillä jo ennen toteutusta. Example Mapping on yksi
tapa jäsentää keskustelu. Paperilapuilla värit helpottavat ryhmittelyä:

- **Keltainen – tarina:** kuka haluaa tehdä mitä ja miksi?
- **Sininen – sääntö:** minkä pitää päteä kaikissa tämän ryhmän tapauksissa?
- **Vihreä – esimerkki:** mikä on lähtötilanne, mitä tapahtuu ja mitä joku havaitsee?
- **Punainen – kysymys:** mitä emme osaa vielä ratkaista? Kuka selvittää sen?

Vaihda esimerkistä yksi asia kerrallaan. Jos ajo onnistuu tai epäonnistuu,
näkeekö lukija saman luvun? Jos kumpikin vastaus tuntuu mahdolliselta,
kirjaa kysymys. Useaan itsenäiseen sääntöön haarautuvan tarinan voi pilkkoa.
Valitse sovituista esimerkeistä hyväksymistesteihin ne, joiden rikkoutumisen
haluat huomata. Keskusteluun riittää tavallinen kieli.

## Valmistele demo päätöstä varten

Kirjoita ensin kysymys, johon yleisön pitäisi pystyä vastaamaan. Valitse
yksi onnistuminen ja yksi poikkeus. Tee molemmille sama palautettava alkutila
ja käytä helposti toisistaan erottuvia kuvitteellisia arvoja.

Näytä ensin tavallinen käyttäjänäkymä. Pysähdy ennen seuraavaa tapahtumaa
ja pyydä yleisöä ennustamaan lopputulos. Avaa vasta sitten erillinen selitys
piiloon jäävästä toiminnasta: mitä jonossa on, mikä versio on käytössä ja
mikä tapahtuma vaihtaa sen. Jos kyse on käyttöoikeudesta, näytä myös mitä
palvelu tekee suoraan lähetetylle pyynnölle. Piilotettu painike kertoo vain
käyttöliittymästä.

Yhteen HTML-tiedostoon voi upottaa tyylit, esimerkkidatan ja tapahtumien
simuloinnin. Merkitse simulaatio ja ehdotetut muutokset näkyvästi. Kokeile
tiedostoa ilman verkkoyhteyttä esityskoneen selaimessa. Tarkista myös
palautus ja tapahtumien järjestys. Jätä oikeat tunnukset, lokit ja
asiakasdata pois myös tiedoston lähdekoodista.

Kirjaa esityksen jälkeen päätös, sen tekijä ja muuttuneet esimerkit
[muutosspeksiin](../../resources/agentic-engineering/templates/CHANGE-SPEC-template.md).
Sovi erikseen, miten toiminta todennetaan oikeassa järjestelmässä.

[Läpiviety esimerkki ja avattava demo: ennusteen julkaisu](../../resources/agentic-engineering/examples/09-ennusteen-julkaisu.md)

[Oman työympäristöni skillikartasta](https://github.com/ohanhimaki/dotfiles/tree/master/ai-hommat)
näet, miten käytän näihin tehtäviin erikseen tai yhdessä skillejä
`reverse-spec-ohan`, `example-mapping-ohan`, `stakeholder-ohan` ja `prepare-demo-ohan`.
