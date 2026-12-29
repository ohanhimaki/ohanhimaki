# Milloin ennuste on julkaistu?

Fiktiivinen esimerkki luvusta [Nykytoiminnasta esimerkkeihin ja demoon](../../../playbook/agentic-engineering/12-nykytoiminnasta-demoon.md).
Myös lähteet, koetulokset ja päätökset ovat keksittyjä.

## Reverse-spec: nykytila versiossa 2.4

Suunnittelija julkaisee maaliskuun ennusteen 120 000 €. Kokouksessa
raportilla lukee edelleen 100 000 €. Tuki epäilee selaimen välimuistia.

| Lähde | Havainto | Mitä siitä voi päätellä? |
|---|---|---|
| Käyttöohje, kohta Julkaisu | ”Kuittauksen jälkeen voit avata uuden ennusteen raportilla.” | Lukijalle luvataan välitön muutos. |
| `Publish()` ja `POST /forecasts` | Käyttöliittymä näyttää ”Julkaistu”, kun palvelu palauttaa jonotuksen jälkeen `202`. | Kuittaus perustuu pyynnön vastaanottoon. |
| `RefreshReport()` ja näkymä `CurrentForecast` | Lukukysely käyttää viimeisintä onnistuneesti aktivoitua versiota. | Koodin perusteella virhe ennen aktivointia jättää vanhan luvun näkyviin. |
| Koe testiympäristössä | Keskeytettiin jonon käsittely, lähetettiin v8 ja avattiin raportti toisessa selaimessa. Myös suora lukukysely palautti v7:n. Ajon jälkeen molemmat näyttivät v8:n. | Viive toistui selaimesta riippumatta. Virhepolkua ei ajettu. |

## Sama kuittaus, kolme kysymystä

- Suunnittelija: ”Milloin uskallan lähettää kokouskutsun liitteen?”
- Raportin lukija: ”Mistä tiedän, kumpaa versiota katson?”
- Ylläpito: ”Miten löydän epäonnistuneen ajon, jos samana päivänä julkaistiin kahdesti?”

Kehittäjä näyttää, että pyynnöllä on jo ajotunnus. Testaaja ehdottaa
epäonnistumista juuri ennen version vaihtoa. Tuoteomistaja rajaa keskustelun
yhteen julkaisuun kerrallaan.

## Example Mapping: ehdotettu toiminta

**Tarina:** Suunnittelijana haluan tietää, milloin voin jakaa päivitetyn
raportin, jotta kokouksessa käytetään oikeaa lukua.

Kaikissa esimerkeissä raportilla on aluksi v7 (100 000 €). Julkaistava
versio on v8 (120 000 €).

| Sääntö | Esimerkki | Avoin kysymys ja vastuuhenkilö |
|---|---|---|
| S1. Vastaanotettu pyyntö näkyy keskeneräisenä. | E1. Ajo 42 jonossa: suunnittelija näkee ”Jonossa”, lukija v7:n. | Saako saman version lähettää uudelleen? Tuoteomistaja. |
| S2. Vasta aktivointi kuittaa julkaisun. | E2. Ajo 42 aktivoi v8:n: tila on ”Julkaistu” ja uudelleen avattu raportti näyttää 120 000 €. | Päivittyykö jo avoin raportti itsestään? Raporttitiimi. |
| S3. Virhe säilyttää viimeisen julkaistun version. | E3. Ajo 42 keskeytyy ennen aktivointia: suunnittelija näkee virheen ja ajotunnuksen, lukija edelleen 100 000 €. | Kuka käynnistää uuden ajon? Ylläpito. |

## Esitys ja päätös

Tallenna [HTML-demo](09-ennusteen-julkaisu.html) paikallisesti ja avaa
tiedosto selaimessa ilman verkkoa. Demo simuloi ehdotusta. Lukijan kortti
vastaa jokaisen vaiheen jälkeen uudelleen avattua raporttia.

1. Valitse **Julkaise v8**. Kysy, voiko liitteen jo lähettää. Avaa
   **Taustalla** ja vertaa vanhaa kuittausta uuteen (E1).
2. Valitse **Aktivoi v8**. Pyydä lukijaa tunnistamaan versio (E2).
3. Palauta alkutila, julkaise uudestaan ja valitse **Keskeytä ajo**.
   Pyydä suunnittelijaa kertomaan tuelle, mikä ajo epäonnistui (E3).

Esityksessä tuoteomistaja hyväksyy S1–S3 ja pyytää lisäämään ajotunnuksen
myös jonotuskuittaukseen. E1:n hyväksymisehdoksi tarkentuu ”Jonossa · ajo 42”.
Demo sisältää tarkennuksen. Kolme avointa kysymystä jäävät
taulukon vastuuhenkilöille. Demon painikkeiden lukitus rajaa esityksen
yhteen ajoon; uusintalähetyksen säännöstä ei tehty päätöstä.

Toteutuksen jälkeen testaaja toistaa E1–E3 testiympäristössä ja vertaa
käyttöliittymää raportin lukukyselyyn. E3:ssa hän aiheuttaa hallitun virheen
ennen aktivointia ja tarkistaa lisäksi, että tuki löytää ajon tunnuksella.
Nämä tarkistukset ovat vielä tekemättä.
