# Esimerkki: speksimuutos löytyy toteutuksessa

## Alkuperäinen speksi

Asiakas voi perua tilauksen ennen toimituspäivää. Peruutus vapauttaa varaston heti.

## Toteutuksessa löytyvä ristiriita

Kehittäjä löytää laskutusintegraation, joka veloittaa käsittelymaksun, jos tilaus on
jo pakattu. Speksi ei kerro pakatun tilauksen peruutuksesta.

## Väärä ratkaisu

Agentti valitsee itsenäisesti, että kaikki pakatut tilaukset voidaan perua ilman
maksua, ja muuttaa laskutusta. Tämä olisi piilotettu liiketoimintapäätös.

## Oikea palautesilmukka

1. Toteutus pysähtyy ristiriidan kohdalla.
2. Tehtävämuistiin kirjataan löydetty sääntö, lähde ja vaikutus.
3. Definition loopiin palautetaan kysymys peruutuksesta, maksusta ja varaston tilasta.
4. Domain-omistaja päättää: pakatun tilauksen voi perua, mutta käsittelymaksu säilyy
   ja varasto vapautuu vasta purun jälkeen.
5. Speksi ja hyväksymiskriteerit päivitetään.
6. `to-tickets` erottaa pakkausprosessin muutoksen omaksi tehtäväkseen.

Toteutuslöytö johti speksimuutokseen ja scope-muutokseen. Niitä ei piilotettu
alkuperäisen tehtävän koodiin.

