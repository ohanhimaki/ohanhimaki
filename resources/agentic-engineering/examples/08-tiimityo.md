# Sama muutos kolmella kehittäjällä

Raportissa on 20 riviä. Suodatus jättää viisi, joista sivulle mahtuu kaksi.
Mitä CSV-tiedostoon kuuluu?

1. **Määrittelijä** vahvistaa, että kaikki viisi suodatettua riviä viedään.
   Hän kirjaa esimerkin ja rajaa sarakevalinnat pois. Päätös jaetaan samassa
   haarassa kuin tehtäväjako. Seuraava tehtävä on T01: käytä raportin suodatusta viennissä.
2. **Toteuttaja** avaa uuden session, tarkistaa haaran ja lukee päätöksen.
   Hän lisää testin, joka epäonnistuu 20 rivin tuloksella, korjaa kyselyn ja
   kirjaa uuden tuloksen. Hän jakaa muutokset ja vaihtaa jatko-ohjeen:

   ```text
   Lue docs/muutokset/vienti.md. Tarkista T01:n muutos ja kokeile seuraavaa sivua.
   Odotus: samat viisi riviä riippumatta siitä, kummalta sivulta vienti käynnistyy.
   ```

3. **Katselmoija** kokeilee toista sivua. Jos vientiin tulee vain kaksi riviä,
   kyseessä on toteutusvirhe. Hän kirjaa toisto-ohjeen R01 ja palauttaa tehtävän
   toteuttajalle. Toive valita sarakkeet on erillinen päätös.

Uusintatarkistuksen jälkeen käyttöohje kertoo, että vienti koskee koko suodatettua
tulosta. Ohje jää käyttöön, vaikka muutosdokumentti arkistoidaan.
