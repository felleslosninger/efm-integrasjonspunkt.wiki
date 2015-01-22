#moduler

##Knutepunkt
Denne modulen implementerer en webtjeneste som implementerer BEST/EDU grensesnittet. Komponenten har to funksjoner

- Motta meldinger, på standardisert format, for videre arkivering i saksbehandlingsystem
- Ta imot meldinger fra saksbehandlingsystem og videreformidle til transportlaget 

Komponenten eksponerer en web-tjeneste med to endepunkter

http://localhost:9090/knutepunkt/noarkExchange



Implementasjonen er basert på JAX-WS versjon 2.2 som er en del av Java EE7. Prosjektet bygger en app-server agnostisk WAR fil som står på egne ben. I prosjektet har vi kjørt en instans av knutepunktet på skytjenesten Heroku. 



For å teste komponenten lokalt kan man kjør den i Jetty;

> mvn install jetty:run

Tjenesten blir da gjort tilgjengelig på følgende URL [http://localhost:9090/knutepunkt/noarkExchange](http://localhost:9090/knutepunkt/noarkExchange)

### Norak Exchange BEST/EDU grensesnitt mot P360 moduler
http://muv-knutepunkt.herokuapp.com/noarkExchange

### Et REST grenesnitt mot hendelsesloggen
Knutepunktet loggfører viktige hendelser, og disse gjøres tilgjengelig via et REST grensesnitt.
http://muv-knutepunkt.herokuapp.com/api/eventLog/

GET operasjon
http://muv-knutepunkt.herokuapp.com/api/eventLog/event?since=0

Since er dato i Java System.currentTimeMillis() -format og angir den eldste hendelsen man vil hente. Bruker man 0 får man alle. Opsjonell parameter, default =0. 

POST operasjon skriver til loggen
http://muv-knutepunkt.herokuapp.com/api/eventLog/event

Eksempel request
`{`
  `"uuid": "d146db30-7094-11e4-9803-0800200c9a66",`
  `"sender": "111111111", `
  `"receiver": "2222222", `
  `"timeStamp": "0", `
  `"processState": "AAPNINGS_KVITTERING_SENT"`
  
`}`

## Hvordan pushe til Heroku?

Du må være "collaborator" på heroku-applikasjonen "http://muv-knutepunkt.herokuapp.com/" for å kunne gjøre en push.
Fordi applikasjonen ikke ligger på rotnivå i repository må man gjøre et lite trix for å pushe til Heroku. Man må stå i repositpory rot, og kjøre denne git kommandoen. 

 `git push heroku `git subtree split --prefix praktiskprove master`:master --force`

## konfigurasjon
Knutepunktet har en konfigurasjonsfil 

`knutepunkt.proeprties`
noarksystem.endpointURL=http://muv-saksbehandling.herokuapp.com/noarkExchange

Denne brukes 






