# Esimerkki: bugikorjaus regressiotestillä

## Havainto

Yöajossa syntyy joskus kaksi laskuriviä samalle tilaukselle. Toisto tapahtuu, kun
lähdejärjestelmä lähettää saman tapahtuman uudelleen eri toimitustunnisteella.

## Selvitys

- Odotettu: liiketoimintatapahtuma käsitellään kerran.
- Toteutunut: deduplikointi käyttää toimitustunnistetta, ei tapahtumatunnistetta.
- Juurisyy: integraatiodokumentti kertoo idempotenssiavaimen, mutta toteutus käyttää
  transport-tason tunnistetta.

## Korjaus

1. Lisätään regressiotesti kahdella toimituksella, joilla on sama tapahtumatunniste.
2. Testi epäonnistuu vanhalla toteutuksella.
3. Deduplikointi muutetaan käyttämään tapahtumatunnistetta.
4. Testi ja koko integraatiotestisarja menevät läpi.
5. Olemassa olevien duplikaattien korjaus rajataan erilliseen, hyväksyntää vaativaan
   datakorjaustehtävään.

## Miksi rajaus tärkeä

Koodikorjaus on palautettava ja testattava. Tuotantodatan poistaminen on eri riskin
toimi. Agentti ei yhdistä niitä samaan muutokseen ilman päätöstä.

## Konsolidointi

Integraatiodokumenttiin lisätään kentän selkeä nimi `businessEventId` ja contract
test varmistaa sen käytön jatkossa.

