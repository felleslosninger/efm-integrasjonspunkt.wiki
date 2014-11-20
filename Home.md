#moduler

##Knutepunkt
Denne modulen implementerer en webtjeneste som implementerer BEST/EDU grensesnittet. Implementasjonen er basert på JAX-WS versjon 2.2 som er en del av Java EE7. Prosjektet bygger en app-server agnostisk WAR fil som står på egne ben. 

For å teste komponenten lokalt kan man kjør den i Jetty;

> mvn install jetty:run

Tjenesten blir da gjort tilgjengelig på følgende URL [http://localhost:9090/knutepunkt/noarkExchange](http://localhost:9090/knutepunkt/noarkExchange)

##Heroku deployment

Du må være "collaborator" på heroku-applikasjonen "http://muv-knutepunkt.herokuapp.com/" for å kunne gjøre en push.
Fordi applikasjonen ikke ligger på rotnivå i repository må man gjøre et lite trix for å pushe til Heroku. Man må stå i repositpory rot, og kjøre denne git kommandoen. 

 `git push heroku `git subtree split --prefix praktiskprove master`:master --force`









