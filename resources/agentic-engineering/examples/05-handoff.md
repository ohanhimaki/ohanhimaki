# Esimerkki: tehtävän handoff

## Tilanne

Kehittäjä jää lomalle kesken käyttöoikeusmigraation. Toinen kehittäjä tai agentti
jatkaa työtä eri istunnossa.

## Tehtävämuistin handoff-yhteenveto

```text
Tavoite: korvaa vanha roolilista policy-pohjaisella tarkistuksella.
Nykytila: read-polut siirretty, write-polku vielä vanhassa mallissa.
Päätös: ylläpitäjä saa kirjoittaa; katselija vain lukea. ADR-014 hyväksytty.
Avoin: legacy service accountin policy odottaa tietoturvan päätöstä.
Validointi: unit-testit pass; integraatiotesti ei ajettu puuttuvan testitunnuksen vuoksi.
Seuraava: älä muuta service accountia. Toteuta write-polku ja lisää forbidden-testi.
Muutokset: branch feature/policy-auth, viimeinen commit abc123.
```

## Jatkajan aloitus

1. Lue speksi, ADR-014 ja repositoryn ohjeet.
2. Tarkista branchin Git-tila ja diffi.
3. Aja ilmoitetut unit-testit uudelleen omassa ympäristössä.
4. Varmista, ettei avoimeen service account -päätökseen kosketa.
5. Päivitä nykytila toteutuksen jälkeen.

Hyvä handoff kertoo myös sen, mitä ei tiedetä ja mitä ei saa vielä tehdä. Pelkkä
"jatka autentikaatiomuutos loppuun" pakottaisi uuden tekijän arvaamaan rajauksen.

