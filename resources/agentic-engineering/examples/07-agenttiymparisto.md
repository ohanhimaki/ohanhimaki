# Agenttiympäristö kehityskohteena

Halusin voida jatkaa ohjelmistomuutosta uudessa keskustelussa ilman, että
joudun selostamaan aikaisemmat päätökset uudelleen. Samalla halusin säilyttää
mahdollisuuden tehdä pienen korjauksen suoraan. Nämä tavoitteet vaikuttivat
sekä henkilökohtaisiin skilleihini että siihen, miten kuvaan työtä tässä oppaassa.

## Yksi muutos kahdessa repossa

Kokosin tavoitteen, rajat, hyväksymiskriteerit ja kuusi tehtävää samaan
muutosdokumenttiin. Skillien toteutus kuuluu dotfiles-repoon, oppimateriaali
tähän repoon. Tehtävätaulukossa jokaisella työllä oli kohderepo ja riippuvuudet.
Näin esimerkiksi oppaan jatkokehotteita pystyi vertaamaan toteutettuihin
kyvykkyyksiin ilman toista ylläpidettävää tehtävälistaa.

## Odottamaton rajapinta

Yksi suunnittelukysymys oli, voiko koordinoiva agentti käynnistää samat
työvaiheet kuin käyttäjä. Pelkkä skillin nimi ohjeessa ei ratkaise kysymystä.
Työkalu voi tarjota käyttäjälle komennon, jota agentti ei näe valittavien
kyvykkyyksien joukossa.

Pidin orkestroinnin käynnistämisen käyttäjän päätöksenä. Sen tarvitsemat
työvaiheet ovat erikseen ladattavissa. Valtuutuksen rajat on kuvattava myös
työvaiheen sisällä: esimerkiksi speksin laatiminen ei oikeuta julkaisemaan
tehtäviä ulkoiseen järjestelmään.

## Mitä kokeilu osoitti?

OpenCode latasi muutoksen käsittelyn, viimeistelyn ja retron ohjeet samassa
istunnossa. Codexin listauksessa näkyivät sekä henkilökohtaiset skillit että
väliaikaiseen testiprojektiin toisilla nimillä kopioidut versiot. Nämä ovat
eri tarkistuksia: ensimmäinen osoittaa lataamisen, toinen löydettävyyden.

Kumpikaan havainto ei osoita, että uusi kehittäjä osaisi jatkaa tehtävää.
Sitä varten tarvitaan erillinen koe. Anna toiselle kehittäjälle pääsy
muutokseen, mutta älä alkuperäiseen keskusteluun. Tarkista, löytääkö hän
seuraavan tehtävän ja tunnistaako hän tilanteen, jossa edellinen tehtävä on
merkitty valmiiksi mutta sen toteutus puuttuu.

Tärkein oppi oli erottaa ohjeen olemassaolo, sen lataaminen ja sen vaikutus
työhön. Vasta viimeinen kertoo, helpottiko muutos kehittäjän työtä.
