# Agentic engineering — käytännön resurssit

Kansio täydentää [playbookin oppimateriaalia](../../playbook/agentic-engineering/README.md)
uudelleenkäytettävillä pohjilla ja fiktiivisillä esimerkeillä.

## Pohjat

- [Tehtävämuisti](templates/TASK-template.md)
- [Muutosspeksi](templates/CHANGE-SPEC-template.md)
- [Skill-rajapinta](templates/SKILL-INTERFACE-template.md)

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

Esimerkit ovat teknologianeutraaleja eivätkä sisällä asiakastietoa. Ne näyttävät
päätöksenteon ja tilan hallintaa, eivät yhtä pakollista työprosessia.
Useassa esimerkissä käytetään tehtävämuistia pitkäkestoisen työn ja handoffin
havainnollistamiseen; pieni yhden istunnon tehtävä voi toimia ilman sitä.

## Suhde dotfiles-skilleihin

Yleisten henkilökohtaisten prosessiskillien konkreettiset referenssitoteutukset
ylläpidetään
[dotfiles-repossa](https://github.com/ohanhimaki/dotfiles). Tämän kansion
skill-rajapinta auttaa suunnittelemaan niitä, mutta ei ole asennettava skill.
