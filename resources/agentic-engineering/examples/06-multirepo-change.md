# Esimerkki: usean repositoryn muutos

## Tilanne

`orders-api` lisää toimituksen arvioidun aikavälin. `customer-portal` näyttää sen ja
`notifications` käyttää sitä viestipohjassa.

## Yhteinen muutosspeksi

- API lisää taaksepäin yhteensopivan `estimatedDeliveryWindow`-kentän.
- Kenttä voi olla puuttuva vanhoille tilauksille.
- Portal näyttää aikavälin käyttäjän aikavyöhykkeellä.
- Notification käyttää aikaväliä vain, jos molemmat rajat ovat saatavilla.
- Vanhojen tilausten backfill ei kuulu muutokseen.

## Tehtäväjako

1. `orders-api`: schema, toteutus ja contract test.
2. `customer-portal`: clientin päivitys, fallback ja UI-testit.
3. `notifications`: template-logiikka ja snapshot-testit.
4. Yhteinen integraatiotesti julkaistulla testiversiolla.

## Tila ja järjestys

Yhteinen tehtävämuisti pitää sopimuksen ja repo-kohtaiset tilat. Jokaisella repolla
on oma branch/PR ja omat validointitulokset. API:n schema julkaistaan testiversiona
ennen kuluttajien lopullista integraatiotestiä.

## Päätöspisteet

- API-omistaja hyväksyy sopimuksen.
- Kuluttajat hyväksyvät puuttuvan kentän fallbackin.
- Julkaisujärjestys ja rollback sovitaan ennen tuotantoa.

## Valmis kun

- kaikkien repojen omat testit menevät läpi;
- contract test estää rikkovan schema-muutoksen;
- cross-repo-integraatiotesti menee läpi;
- julkaisu- ja rollback-järjestys on dokumentoitu;
- jokainen PR linkittää yhteiseen speksiin ja muihin PR:iin.

Monirepo ei tarkoita yhtä jättiagenttia, joka muuttaa kaiken samalla kertaa.
Yhteinen sopimus ja tila yhdistävät itsenäisesti validoitavat muutokset.

