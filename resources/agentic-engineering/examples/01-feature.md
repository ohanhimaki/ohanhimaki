# Esimerkki: ominaisuus tarpeesta hyväksyntään

## Tilanne

Sisäisen varauspalvelun käyttäjä haluaa kopioida aiemman varauksen uudelle päivälle.
Nykyisin kaikki kentät syötetään uudelleen.

## Definition loop

`grill-me` nostaa esiin kysymykset: kopioidaanko osallistujat, saako menneen hinnan
kopioida ja mitä tapahtuu poistetulle palvelulle?

`to-spec` tuottaa rajauksen:

- Kopioidaan paikka, palvelu ja osallistujamäärä.
- Päivä ja kellonaika kysytään aina uudelleen.
- Hinta lasketaan nykyisellä hinnastolla.
- Poistettua palvelua ei voi kopioida; käyttäjälle näytetään syy.
- Maksu- tai henkilötietoa ei kopioida.

Hyväksymiskriteeri: kun käyttäjä kopioi voimassa olevan varauksen ja valitsee vapaan
ajan, uusi luonnos sisältää sovitut kentät ja nykyisen hinnan.

Muutos mahtuu yhteen toimitettavaan tehtävään. `to-tickets` ei ole tarpeen.

## Delivery loop

1. Toteuttaja lisää kopiointikomennon ja domain-palvelun.
2. Unit-testit kattavat kentät, nykyhinnan ja poistetun palvelun.
3. Review havaitsee, että aikavyöhyke käsitellään käyttöliittymässä eikä domainissa.
4. Toteutus korjataan nykyisen arkkitehtuurin mukaiseksi.
5. Automaattiset testit ja build menevät läpi.
6. Tuoteomistaja testaa kopioinnin testijärjestelmässä ja hyväksyy käyttökokemuksen.

## Konsolidointi

Uusi liiketoimintasääntö hinnan uudelleenlaskennasta lisätään varausdomainin
dokumentaatioon. Tehtävämuisti arkistoidaan PR:n valmistuttua.

