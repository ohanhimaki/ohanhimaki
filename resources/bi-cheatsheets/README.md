# BI Cheatsheets

Visuaalinen cheatsheet-kokoelma BI-kehittäjälle ja data-insinöörille. Tiedostot ovat natiiveja, täysin muokattavia Excalidraw-kaavioita — ei litistettyjä kuvia. Sopivat sekä työpöytätaustakuviksi että nopeiksi muistinvirkistyksiksi.

## Tiedostot

| Tiedosto | Sisältö |
| --- | --- |
| `01-bi-overview.excalidraw` | BI:n kokonaiskuva: lähteistä kulutukseen, läpileikkaavat osa-alueet |
| `02-data-fundamentals.excalidraw` | Datan peruskäsitteet: master/transaktiodata, avaimet, normaalimuodot |
| `03-data-architecture.excalidraw` | Data-arkkitehtuuri: OLTP/OLAP, DW/Lake/Lakehouse, Medallion, ETL/ELT |
| `04-data-engineering.excalidraw` | Lataus, CDC/watermark, upsert-logiikka, idempotenssi, laatu |
| `05-dimensional-modeling.excalidraw` | Grain, fact-tyypit, dimensiot, star-skeema, additiivisuus |
| `06-data-historization.excalidraw` | SCD-tyypit, valid-from/to, bitemporaalisuus, point-in-time |

## Tyyli

- **Väriteema:** Tokyo Night (tumma tausta `#1a1b26`, korostukset sininen/violetti/syaani/vihreä/keltainen/oranssi/punainen).
- **Mitat:** 2560×1440 (16:9), suunniteltu suoraan työpöytätaustakuvaksi.
- **Visuaalinen tyyli:** roughness = 0, ei "hand-drawn" -ilmettä, sans-serif (Helvetica).
- **Kieli:** sisältö suomeksi, vakiintuneet alan termit (ETL, ELT, SCD, KPI, CDC, CI/CD jne.) englanniksi.
- **Rakenne per sheetti:** 6 käsitekorttia + konkreettinen esimerkki (taulukko tai mini-kaavio) + "Suunnitteluperiaatteet & sudenkuopat" -osio alareunassa.

## Muokkaus

1. Avaa [excalidraw.com](https://excalidraw.com) → **Open** (tai raahaa tiedosto selaimeen) ja valitse haluttu `.excalidraw`-tiedosto.
2. Vaihtoehtoisesti käytä VS Coden Excalidraw-laajennusta, jolloin tiedostoa voi muokata suoraan editorissa.
3. Kaikki laatikot, tekstit, nuolet ja taulukoiden solut ovat erillisiä, itsenäisesti muokattavia elementtejä.

## Vienti kuvaksi

Excalidraw-sovelluksessa:

1. Valitse kaikki (`Ctrl+A`).
2. Avaa vasemman yläkulman valikko → **Export image** (tai `Ctrl+Shift+E`).
3. Valitse **PNG** tai **SVG**, pidä **Background** päällä ja skaala 1x (kanvas on jo natiivisti 2560×1440).
4. Tallenna kuva — se on suoraan käytettävissä taustakuvana.

## Laajennusideat

Kokoelmaa voi myöhemmin jatkaa esim. SQL-, DAX-, Data Quality-, Kimball- tai Power BI/Fabric -kohtaisilla cheatsheeteilla samalla visuaalisella tyylillä.
