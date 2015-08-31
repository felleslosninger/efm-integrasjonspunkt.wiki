Eureka er en teknologi som brukes for at klienter skal kunne kommunisere med tjenester uten å kjenne til deres faktiske IP-adresse og portnummer.

Eureka består av en eller flere dedikerte Eureka servere. Tjenester registrerer seg hos dem for å angi hvordan de kan nås. Når en klient ønsker å kommunisere med en tjeneste kontakter den Eureka serveren og får den informasjonen som er registrert av tjenesten.

Eureka serveren holder styr på hvilke tjenester som er registrert til en hver tid, men tjenester som er registrert er selv ansvarlig for å fornye registreringen. Ellers forsvinner de fra Eureka serveren.

## Vårt oppsett

Eureka serveren ble installert som en applikasjon i en Tomcat kontainer. Vi konfigurerte opp adresseregisteret til å registrere seg selv i Eureka serveren. Deretter fikk vi Integrasjonspunktet til å koble seg opp mot Eureka serveren for å hente IP adresse og port til adresseregisteret.

## Eureka til dynamisk konfigurasjon
Vi så for oss at Eureka kan bidra med dynamisk konfigurasjon av det som vil være felles for integrasjonspunktene. Men de vi innså er at for å få full glede av Eureka til dynamisk konfigurasjon må vi ha kontroll over tjenestene slik at de selv kan registrere seg i Eureka. For pilotens del har vi kontroll over adresseregisteret ettersom det er vår mock implementasjon av den. Vi vet ikke hvordan det vil være seg med adresseregisteret i fremtiden. Altinn som vi integrerer med har vi ikke kontroll over, så det vil ikke være naturlig å bruke Eureka der.

Hvis vi på et tidspunkt deler opp integrasjonspunktet til å bestå av flere mikrotjenester kan det være fordelaktig å bruke Eureka mellom disse.

## Eureka og overvåking av integrasjonspunkter
Spring Boot bruker Eureka til å oppdage og registrere metrikker fra registrerte applikasjoner. Her ser vi en umiddelbar gevinst på bruk av Eureka. Eureka brukes da indirekte via Spring Boot. Det er enkelt og krever minimalt med innsats til å få overvåking av integrasjonspunktene.

Se [Integrasjonspunkt monitorering](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/tree/master/monitorering) for mer informasjon.