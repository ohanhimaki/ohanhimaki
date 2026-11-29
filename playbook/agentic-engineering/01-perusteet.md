# Agentic engineeringin perusteet

## Neljä eri tasoa

| Taso | Ihmisen rooli | AI:n rooli | Tyypillinen riski |
| --- | --- | --- | --- |
| AI-avusteinen kehitys | Tekee työn, pyytää apua | Selittää, täydentää ja ehdottaa | Ehdotus hyväksytään tarkistamatta |
| Vibe coding | Ohjaa tavoitetta keskustellen | Tuottaa suuren osan toteutuksesta | Ymmärrys ja ylläpidettävyys jäävät jälkeen |
| Agentic coding | Antaa rajatun tehtävän ja valvoo | Tutkii, muuttaa tiedostoja ja ajaa työkaluja | Agentti optimoi väärää tai epäselvää tavoitetta |
| Agentic engineering | Omistaa järjestelmän ja palautesilmukan | Toimii määritellyssä ympäristössä toistettavasti | Prosessi paisuu ilman todettua hyötyä |

Rajat eivät ole virallisia standardeja. Taulukko on tämän materiaalin malli
keskustelun selkeyttämiseen.

Agentic engineering ei tarkoita mahdollisimman autonomista agenttia. Se tarkoittaa
kehitysympäristön, kontekstin, työkalujen ja palautesilmukoiden suunnittelua niin,
että ihminen ja agentti saavat aikaan todennettavan lopputuloksen.

## Agentin toimintasilmukka

Yksinkertainen agent loop:

1. Havaitse nykytila: tehtävä, repo, ohjeet ja työkalujen tulokset.
2. Valitse seuraava rajattu toimenpide.
3. Suorita toimenpide työkalulla.
4. Vertaa tulosta tavoitteeseen ja hyväksymiskriteereihin.
5. Jatka, pyydä päätös tai lopeta todennettuun lopputulokseen.

Malli voi päättää seuraavan askeleen, mutta harness päättää mitä se voi nähdä ja
tehdä. Testit, lintterit ja buildit kertovat, toteutuiko tekninen ehto. Ihminen
arvioi edelleen tarkoituksen, riskin ja käyttökokemuksen.

## Keskeiset rakennusosat

- **Konteksti:** tehtävän kannalta tarpeellinen tieto.
- **Ohjeet:** pysyvät käyttäytymissäännöt, esimerkiksi `AGENTS.md`.
- **Skill:** uudelleenkäytettävä kyvykkyys ja sen työohje.
- **Workflow:** usean toiminnon tai päätöspisteen muodostama etenemismalli.
- **Työkalu:** toiminto, jolla agentti lukee tai muuttaa ulkoista tilaa.
- **Orkestrointi:** tehtävien, agenttien ja työkalujen koordinointi.
- **Guardrail:** ennalta asetettu raja tai tarkistus riskin hallintaan.
- **Evaluointi:** järjestelmällinen tapa mitata agentin tai prosessin tulosta.

Skill on itsenäisesti käytettävä kyvykkyys. Workflow voi yhdistää useita
kyvykkyyksiä, tiloja ja päätöspisteitä, mutta se ei tee yksittäisestä skillistä
pakollista vaihetta eikä määrää yleistä suoritusjärjestystä.

Tarkat määritelmät: [sanasto](sanasto.md).

## Context engineering

Promptin muotoilu on vain osa kontekstia. Context engineering sisältää myös:

- mitä tietoa repossa on;
- miten tieto löydetään;
- missä järjestyksessä sitä ladataan;
- mikä tieto on pysyvää ja mikä tehtäväkohtaista;
- miten vanhentunut tai ristiriitainen tieto tunnistetaan;
- miten työkalujen tulokset palautuvat seuraavaan päätökseen.

Hyvä konteksti ei ole mahdollisimman suuri. Se on riittävä, relevantti,
jäljitettävä ja ajantasainen.

## Human-in-the-loop

Ihmisen hyväksyntä kannattaa sijoittaa kohtiin, joissa päätöksen hinta tai
epävarmuus kasvaa. Esimerkkejä:

- tavoitteen ja hyväksymiskriteerien hyväksyntä;
- arkkitehtuuri- tai tietomallipäätös, jota tavoite tai annettu valtuutus ei jo kata;
- laaja, vaikeasti palautettava tai ulkoiseen järjestelmään vaikuttava muutos;
- manuaalinen hyväksymistestaus;
- julkaisu tuotantoon.

Kaikkiin tiedostomuutoksiin lisätty hyväksyntä voi hidastaa työtä ilman lisäarvoa.
Hyvä raja riippuu muutoksen riskistä, ympäristöstä ja palautettavuudesta.

## Onnistunut ajo ei ole valmis tehtävä

Agentti voi suorittaa suunnitelmansa virheettä ja silti ratkaista väärän ongelman.
Valmius pitää osoittaa suhteessa:

- hyväksymiskriteereihin;
- testeihin ja muihin laatutarkistuksiin;
- todelliseen käyttötilanteeseen;
- dokumentoituihin rajoihin ja tietoturvaan;
- tunnettuun integraatio- ja regressioriskiin.
