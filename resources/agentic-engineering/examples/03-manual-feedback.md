# Esimerkki: manuaalinen palaute keskeneräiseen ominaisuuteen

## Tilanne

Raportin vienti CSV-muotoon on toteutuksessa. Automaattiset testit kattavat sarakkeet
ja merkistön. Käyttäjä testaa keskeneräistä versiota.

## Palaute

> Kun valitsen vain näkyvät rivit, CSV sisältää myös suodatetut rivit. Odotin samaa
> rajausta kuin näytöllä. Testasin raportilla, jossa oli 20 riviä ja 5 näkyvissä.

## Luokittelu

Speksi sanoo viennin käyttävän aktiivista suodatusta. Tämä on toteutusvirhe, ei uusi
vaatimus. Tehtävän scope ei muutu.

## Toimet

1. Havainto lisätään tehtävämuistiin toisto-ohjeella.
2. Lisätään testi: 20 lähderiviä, suodatus palauttaa 5, CSV sisältää 5.
3. Korjataan vienti käyttämään samaa query-objektia kuin näkymä.
4. Käyttäjälle annetaan uusi testiversio.
5. Havainto merkitään valmiiksi vasta automaattisen ja manuaalisen tarkistuksen jälkeen.

Keskeneräisen ominaisuuden palaute nopeutti delivery-looppia. Uutta speksausta ei
tarvittu, koska hyväksytty odotus oli yksiselitteinen.

