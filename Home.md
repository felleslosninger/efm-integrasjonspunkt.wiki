#moduler

##Integrasjonspunkt
Denne modulen implementerer en webtjeneste som implementerer BEST/EDU grensesnittet. Komponenten har to funksjoner. og eksponerer en web-tjeneste med to endepunkter. 

- Motta meldinger, på standardisert format, for videre arkivering i saksbehandlingsystem (`{host}/receive`)
- Ta imot meldinger fra saksbehandlingsystem og videreformidle til transportlaget (`{host}/noarkExchange` )

Implementasjonen er basert på JAX-WS versjon 2.2 som er en del av Java EE7. Prosjektet bygger en app-server agnostisk WAR fil som står på egne ben. I prosjektet har vi kjørt en instans av integrasjonspunktet på skytjenesten Heroku. 

For å teste komponenten lokalt kan man kjøre den i Jetty;

> mvn install jetty:run

Tjenesten blir da gjort tilgjengelig på følgende URL [http://localhost:9090/integrasjonspunkt/noarkExchange](http://localhost:9090/integrasjonspunkt/noarkExchange)

### Hendelseslogg
integrasjonspunktet loggfører viktige hendelser, og disse gjøres tilgjengelig via et REST grensesnitt.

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

## Konfigurasjon
Integrasjonspunktet har en konfigurasjonsfil som brukes til å angi hvor saksbehandlingsystemet sin web-tjeneste for å motta dokumenter finnes.  

`integrasjonspunkt.proeprties`
noarksystem.endpointURL=http://muv-saksbehandling.herokuapp.com/noarkExchange

Integrasjonspunktet leser også adresseregister.properties for å angi adressen til adresseregister

## Adresseregister

Adresseregisteret brukes til å slå opp virksomhetssertifikat basert på organisasjonsnummer. For at integrasjonspunktet skal fungere må sertifikat til både mottaker og avsender være i adresseregisteret. 
 
Denne komponenten er laget i Spring Boot. Startkommando (fra modulen adresseregister-web)

`java -jar target/adresseregister-web-1.0-SNAPSHOT.jar`

Vi anbefaler på det sterkeste å bruke en REST plugin til nettleser. For eksempel Postman når man jobber mot adresseregisteret. For å registrere et sertifikat kan eksempelvis følgende Http operasjon utføres 

`{
"organizationNumber" : "958935429", 
"orgName" : "DIFI",
  "pem" : "-----BEGIN CERTIFICATE-----\nMIIEmzCCA4OgAwIBAgIJAKLxkkVLygWUMA0GCSqGSIb3DQEBBQUAMIGPMQswCQYD\nVQQGEwJOTzENMAsGA1UECBMET3NsbzENMAsGA1UEBxMET3NsbzEUMBIGA1UEChQL\nTMOlbmVrYXNzZW4xDDAKBgNVBAsTA0lLVDEbMBkGA1UEAxQSZ2xlbm4uYmVjaEBk\naWZpLm5vMSEwHwYJKoZIhvcNAQkBFhJnbGVubi5iZWNoQGRpZmkubm8wHhcNMTQx\nMjE3MTE1NjM2WhcNMTcxMjE2MTE1NjM2WjCBjzELMAkGA1UEBhMCTk8xDTALBgNV\nBAgTBE9zbG8xDTALBgNVBAcTBE9zbG8xFDASBgNVBAoUC0zDpW5la2Fzc2VuMQww\nCgYDVQQLEwNJS1QxGzAZBgNVBAMUEmdsZW5uLmJlY2hAZGlmaS5ubzEhMB8GCSqG\nSIb3DQEJARYSZ2xlbm4uYmVjaEBkaWZpLm5vMIIBIjANBgkqhkiG9w0BAQEFAAOC\nAQ8AMIIBCgKCAQEA2UwzotUR05wxGS6mpDof5R0vxdskqwuraDHZG/7cw0YjhkTu\nLgfnqUXyRlaO2Ux2OdZwlkZzT1xnIGmg6M/EP24jPGbz7tOnaImNwhD1DapygcSe\nS5qKNERjiA/uz1X6lhXIy5qMG8zTNBaRc8cj324KxgJQrih6ZHAN7lZ8Fq9XeSLa\nNWw5/trM80lGWrDYc8vovYGx2IeBtGc6UfCoVrlSG7u9itNq5OTRPKdbGc+e3A/0\n4jys6/3COAeYdCBpPGm3L0lnecASsKRMDxYsd85cuTwgMMvtcmqakHIPHHYaX7bD\neOpq/Q092kK/wL9RSnpotnlyM0HHAoKvGpX2/QIDAQABo4H3MIH0MB0GA1UdDgQW\nBBSTn4LQH8qALT5tIxabZbDdzbhe4TCBxAYDVR0jBIG8MIG5gBSTn4LQH8qALT5t\nIxabZbDdzbhe4aGBlaSBkjCBjzELMAkGA1UEBhMCTk8xDTALBgNVBAgTBE9zbG8x\nDTALBgNVBAcTBE9zbG8xFDASBgNVBAoUC0zDpW5la2Fzc2VuMQwwCgYDVQQLEwNJ\nS1QxGzAZBgNVBAMUEmdsZW5uLmJlY2hAZGlmaS5ubzEhMB8GCSqGSIb3DQEJARYS\nZ2xlbm4uYmVjaEBkaWZpLm5vggkAovGSRUvKBZQwDAYDVR0TBAUwAwEB/zANBgkq\nhkiG9w0BAQUFAAOCAQEAZkzOXB7I6MB+7cwjMPo7pXiV0vH6CqQQco54xLM/gNtX\nP0w+lZjJoMc9uF1ShqnVAqZ1B0VS8bRxmBlJeFHaewAkQ+qOlZ3JnYKgYjztRTuh\n5OdRkzNkiO9h6d4otGbMoXHPZRz+5B3b1haxF5GxS0sLv5D9gTQX3U2AapNlAQ8a\nH3fsVPy8S9zDBsO2BHNhBuXKEmVo2dhMwyFRlELbqV3AjrYy3IQZyX4+k9JjStfw\n4CRj9kO+rhniZx9q142NWUH2sK+EY0vX/wyq9vyTNOmxkLDxXc0P9xQesozfufzX\nFSqcwvKypwReOVTYQSFGZIdNA5db87kzLZMKWnMObg==\n-----END CERTIFICATE-----"}

Får å kopiere PEM filer inn i en JSON streng må de "escapes", det finnes et bra verktøy her;
http://bernhardhaeussner.de/odd/json-escape/ - klipp bare PEM filen inn i verktøyet, så får man en streng ut man kan klippe inn i postman (eller annen REST plugin)


