#moduler

##Integrasjonspunkt
Denne modulen implementerer en webtjeneste som implementerer BEST/EDU grensesnittet. Komponenten har to funksjoner. og eksponerer en web-tjeneste med to endepunkter. 

- Motta meldinger, på standardisert format, for videre arkivering i saksbehandlingsystem (`{host}/receive`)
- Ta imot meldinger fra saksbehandlingsystem og videreformidle til transportlaget (`{host}/noarkExchange` )

Implementasjonen er basert på JAX-WS versjon 2.2 som er en del av Java EE7. Prosjektet bygger en app-server agnostisk WAR fil som står på egne ben. I prosjektet har vi kjørt en instans av knutepunktet på skytjenesten Heroku. 

For å teste komponenten lokalt kan man kjøre den i Jetty;

> mvn install jetty:run

Tjenesten blir da gjort tilgjengelig på følgende URL [http://localhost:9090/knutepunkt/noarkExchange](http://localhost:9090/knutepunkt/noarkExchange)

### Hendelseslogg
Knutepunktet loggfører viktige hendelser, og disse gjøres tilgjengelig via et REST grensesnitt.

GET operasjon
http://localhost:9090/integrasjonspunkt/api/eventLog/event

"since" er dato i Java System.currentTimeMillis() -format og angir den eldste hendelsen man vil hente. Bruker man 0 får man alle. Dette er en valgfri parameter parameter, default =0. 

POST operasjon skriver til loggen
http://localhost:9090/integrasjonspunkt/api/eventLog/event

Eksempel request
`{`
  `"uuid": "d146db30-7094-11e4-9803-0800200c9a66",`
  `"sender": "111111111", `
  `"receiver": "2222222", `
  `"timeStamp": "0", `
  `"processState": "AAPNINGS_KVITTERING_SENT"`
`}`

## Hvordan pushe til Heroku?

Fordi applikasjonen ikke ligger på rotnivå i repository må man gjøre et lite triks for å pushe til Heroku. Man må stå i repositpory rot, og kjøre denne git kommandoen. 

 `git push heroku `git subtree split --prefix praktiskprove master`:master --force`

## konfigurasjon
Integrasjonspunktet har en konfigurasjonsfil som brukes til å angi hvor saksbehandlingsystemet sin web-tjeneste for å motta dokumenter finnes.  

`knutepunkt.proeprties`
noarksystem.endpointURL=http://muv-saksbehandling.herokuapp.com/noarkExchange

Integrasjonspunktet leser også adresseregister.properties for å angi adressen til adresseregister

## Adresseregister

Adresseregisteret slår opp virksomhetssertifikat basert på organisasjonsnummer. Denne komponenten er laget i Spring Boot. 

startkommando (fra modulen adresseregister-web)

`java -jar target/adresseregister-web-1.0-SNAPSHOT.jar`










