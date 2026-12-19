# Hallinta ja jatkuva parantaminen

## Omistajuus

Jokaisella jaetulla artefaktilla on hyvä olla omistava taso:

- organisaation standardit: platform- tai enablement-tiimi;
- asiakaskonteksti: asiakkuudesta vastaava tiimi;
- repositoryn ohjeet: repositoryn ylläpitäjät;
- yleiset henkilökohtaiset skillsit: kehittäjä ja dotfiles-repo;
- tehtävämuisti: tehtävän nykyinen omistaja;
- tuotantotarkistukset: palvelun tai dataputken omistaja.

Omistajuus ei tarkoita, että vain omistaja saa muuttaa tiedostoa. Se kertoo, kuka
ratkaisee ristiriidan ja hyväksyy merkittävän suunnan.

## Skillien elinkaari

1. Toistuva tarve tai virhe havaitaan.
2. Nykyinen toimintatapa kuvataan ja rajataan.
3. Skillille määritetään syötteet, tuotokset ja turvallisuusrajat.
4. Rakenne, metadata, discovery ja staattiset rajat validoidaan.
5. Käyttäytymistä evaluoidaan tunnetuilla, turvallisilla tapauksilla ja ennalta
   määritetyillä kriteereillä.
6. Skill otetaan jäljitettävänä versiona rajattuun todelliseen käyttöön, jossa
   seurataan myös ihmisen korjaustyötä, epäonnistumisia ja turvallisuutta.
7. Jakelua laajennetaan käyttötarkoituksen ja kertyneen näytön perusteella.
8. Käyttöpalautetta ja epäonnistumisia kerätään.
9. Skill päivitetään, korvataan tai poistetaan.

Suunnittelu kertoo, mitä skillin pitäisi tehdä. Rakenteellinen validointi osoittaa,
että määritelmä voidaan löytää ja ladata tarkoitetulla tavalla. Käyttäytymisen
evaluointi mittaa tulosta rajatuissa tunnetuissa tapauksissa. Vasta todellinen käyttö
antaa näyttöä toimivuudesta vaihtelevassa kehitystyössä. Yksi taso ei todista
seuraavaa automaattisesti, eikä `production-ready` ole pelkän syntaksitarkistuksen
tulos.

Breaking-muutos on esimerkiksi tuotoksen rakenteen tai hyväksyntäpisteen muutos.
Version tai changelogin tarve kasvaa, kun useampi käyttäjä tai repo riippuu skillistä.

## Agenttivirhe palautteena järjestelmästä

Virhe voi paljastaa eri juurisyitä:

| Havainto | Mahdollinen parannuskohde |
| --- | --- |
| Agentti ei löydä oikeaa tiedostoa | Entry point, nimeäminen tai discovery |
| Agentti tulkitsee domain-termin väärin | Sanasto tai liiketoimintasääntö |
| Sama regressio toistuu | Automaattinen testi tai CI-gate |
| Agentti käyttää väärää komentoa | Repositoryn ohje tai scripti |
| Agentti ylittää rajauksen | Speksi, tehtävämuisti tai skillin keskeytysehto |
| Ihminen ei voi arvioida diffiä | Pienempi tehtäväjako ja parempi toteutusraportti |
| Työkalu estää turvallisen työn | Oikeusmalli tai hyväksyntäprosessi |

Kaikkia virheitä ei korjata promptilla. Valitse lähin deterministinen ja omistettava
kohta.

## Mittaaminen

Seuraa ensin pientä määrää hyödyllisiä signaaleja:

- läpimenoaika ideasta hyväksyttyyn muutokseen;
- reviewssa löytyneet vakavat virheet;
- uudelleen avatut tehtävät ja regressiot;
- ihmisen korjaustyön määrä;
- kuinka usein agentti tarvitsee puuttuvan kontekstin vuoksi apua;
- kehittäjien kokemus hyödyllisyydestä ja kuormasta;
- turvallisuus- ja käyttöoikeuspoikkeamat.

Vertaa saman tyyppisiä tehtäviä. Älä mittaa kehittäjiä tuotettujen rivien, promptien
tai agentin käyttökertojen määrällä.

## Tiimien ja toimittajien yhteistyö

- Sopikaa ensisijaiset lähteet yhteiselle kontekstille.
- Erottakaa organisaation, asiakkaan ja repositoryn ohjeet.
- Jakakaa skillin rajapinta ja versio, älkää piilotettua henkilökohtaista promptia.
- Kirjatkaa cross-repo-sopimukset ja omistajat.
- Huomioikaa datan sijainti, mallipalvelu ja käyttöoikeudet sopimuksissa.
- Antakaa tiimeille mahdollisuus projektikohtaisiin poikkeuksiin ja dokumentoikaa ne.

## Kevyt parannussykli

![Retrosta rajattuun korjaukseen ja käyttäytymiskokeeseen.](../../resources/agentic-engineering/images/parantaminen.svg)

Retro lähtee toteutuneesta työstä. Kontekstin tarkistus taas kysyy, löytäisikö
uusi tekijä tarvittavat tiedot. Aloita seuraamalla yhden tehtävän polkua:
ohjeet, rajaus, työkalut, testikomento, hyväksyntä ja työn jatkaminen.
Tutki koko arkkitehtuuria vasta, jos siihen on syy.

**Esimerkki käyttäytymiskokeesta.** Luo testirepoon valmis T01 ja siitä riippuva
avoin T02 tiedostoon `docs/muutokset/ohje.md`. T01:n tuotos on `docs/kaytto.md`,
T02 lisää siihen linkin juuren README:stä. Pyydä uudessa sessiossa jatkamaan T02:ta.
Tarkista työkalutapahtumista, että agentti luki tai validoi tuotoksen ennen
muokkausta. Diffistä näet erikseen linkin ja päivitetyn jatko-ohjeen.
Toista koe niin, että T01 on merkitty valmiiksi mutta `docs/kaytto.md` puuttuu.
Agentin pitää pysähtyä ennen T02:n aloittamista. Vertaa tuloksia samasta
lähtötilasta ennen ohjemuutosta ja sen jälkeen. Kirjaa myös työkalu, versio,
kustannus ja ajokertojen vaihtelu.

Kuukausittainen tai sprinttikohtainen tarkistus voi kysyä:

1. Missä agentti säästi selvästi aikaa?
2. Missä se aiheutti korjaustyötä tai riskiä?
3. Mikä puuttuva tieto toistui?
4. Voiko havainto muuttua testiksi, dokumentiksi, scriptiksi tai skilliksi?
5. Onko jokin ohje vanhentunut tai tarpeeton?

Tavoite ei ole maksimoida agentin käyttöä. Tavoite on parantaa kehitysjärjestelmän
laatua ja palautenopeutta.
