# Agentic engineering — käytännön resurssit

Kansio täydentää [playbookin oppimateriaalia](../../playbook/agentic-engineering/README.md)
uudelleenkäytettävillä pohjilla ja fiktiivisillä esimerkeillä.

## Pohjat

- [Tehtävämuisti](templates/TASK-template.md)
- [Muutosspeksi](templates/CHANGE-SPEC-template.md)
- [Skill-rajapinta](templates/SKILL-INTERFACE-template.md)
- [Yksi muutosdokumentti koko työn ajaksi](templates/MUUTOS.md)
- [Projektin prosessikäytännöt](templates/PROSESSI.md)
- [Teknisen toimintaympäristön kartoitus](templates/KARTOITUS.md)

Pohjat ovat lähtökohtia. Poista tarpeettomat osat pienestä tehtävästä. Älä täytä
kohtia vain prosessin vuoksi. Specification, task plan, task memory, validation
evidence, living documentation ja ADR ovat eri käsitteellisiä vastuita, mutta niiden
ei tarvitse olla erillisiä tiedostoja. Pohja voi yhdistää rooleja, kun niiden tila ja
ensisijainen lähde pysyvät selvinä.

## Läpiviedyt esimerkit

- [Ominaisuus tarpeesta hyväksyntään](examples/01-feature.md)
- [Bugikorjaus regressiotestillä](examples/02-bugfix.md)
- [Manuaalinen palaute keskeneräiseen ominaisuuteen](examples/03-manual-feedback.md)
- [Toteutuksessa löytyvä speksimuutos](examples/04-spec-change.md)
- [Handoff toiselle kehittäjälle tai agentille](examples/05-handoff.md)
- [Usean repositoryn muutos](examples/06-multirepo-change.md)
- [Agenttiympäristö kehityskohteena](examples/07-agenttiymparisto.md)
- [Sama muutos kolmella kehittäjällä](examples/08-tiimityo.md)
- [Ennusteen julkaisu: reverse-spec, Example Mapping ja offline-demo](examples/09-ennusteen-julkaisu.md)

Esimerkki 07 kuvaa omaa kehitystyötäni. Muut tapaukset ovat fiktiivisiä. Ne näyttävät
päätöksenteon ja tilan hallintaa, eivät yhtä pakollista työprosessia.
Useassa esimerkissä käytetään tehtävämuistia pitkäkestoisen työn ja handoffin
havainnollistamiseen; pieni yhden istunnon tehtävä voi toimia ilman sitä.

## Kuvat ja muokattavat lähteet

| Esikatselu | Excalidraw |
|---|---|
| [Palautesilmukat](images/loopit.svg) | [Lähde](images/loopit.excalidraw) |
| [Ohjattu ja orkestroitu työ](images/tyotavat.svg) | [Lähde](images/tyotavat.excalidraw) |
| [Muutosdokumentti](images/muutos.svg) | [Lähde](images/muutos.excalidraw) |
| [Jatkuva parantaminen](images/parantaminen.svg) | [Lähde](images/parantaminen.excalidraw) |

## Suhde dotfiles-skilleihin

Yleisten henkilökohtaisten prosessiskillien konkreettiset referenssitoteutukset
ylläpidetään
[dotfiles-repossa](https://github.com/ohanhimaki/dotfiles). Tämän kansion
skill-rajapinta auttaa suunnittelemaan niitä, mutta ei ole asennettava skill.
