# Central context docs

Tänne kuuluu usealle repositorylle yhteinen, pitkäikäinen konteksti:

- domain-sanasto ja yhteiset liiketoimintasäännöt;
- järjestelmäkartta ja cross-repo-integraatiot;
- yhteiset arkkitehtuuripäätökset ja standardit;
- teknologioiden yhteiset käyttörajat;
- yhteiset runbookit, jos niiden omistajuus ei kuulu yhdelle repolle.

Repo-kohtainen tieto kuuluu kyseisen repon `docs/`-kansioon. Tehtävän worklog ja
nykytila kuuluvat `local-dev/tasks/`-kansioon tai yhteiseen tikettijärjestelmään.

## Teknologiakonteksti

Teknologiakohtainen ohje kannattaa lisätä vain, kun usea repo käyttää samaa sovittua
tapaa. Esimerkiksi `technology/dotnet.md` voi kertoa tuetun SDK-version ja yhteisen
testikomennon. Yleinen .NET-opas ei kuulu asiakaskontekstiin.

Linkitä nämä dokumentit workspace-`AGENTS.md`:stä tai repo-ohjeista. Älä lataa kaikkea
jokaiseen tehtävään.

