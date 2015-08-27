Noe konfigurasjon av integrasjonspunkt er felles for alle integrasjonspunkt og noe vil være individuelt og spesifikt for den enkelte organisasjon.

## Felles konfigurasjon
Det som er felles av konfigurasjon ønskes skal være sentralisert slik at det kun er et sted man behøver å oppdatere dersom det skjer endringer. Det som er felles for alle integrasjonspunkt vil være ting som IP-adresse og portnummer for tjenester som Adresseregisteret og Altinn formidlingstjeneste. Dette er viktig for at integrasjonspunktene skal være enkelt for organisasjoner å forvalte.

En mulighet vi ser på for sentralisert konfigurasjon er å bruke en tjeneste som heter Eureka fra Netflix.

### Eureka
Eureka er en teknologi som brukes for at klienter skal kunne kommunisere med tjenester uten å kjenne til deres faktiske IP-adresse og portnummer.

Eureka består av en eller flere dedikerte Eureka servere. Tjenester registrere seg hos dem for å angi hvordan de kan nås. Når en klient ønsker å kommunisere med en tjeneste kontakter den Eureka serveren og får den informasjonen som er registrert av tjenesten.

Eureka serveren holder styr på hvilke tjenester som er registrert til en hver tid, men tjenester som er registrert er selv ansvarlig for å fornye registreringen. Ellers forsvinner de fra Eureka serveren.

## Lokal konfigurasjon
Lokal konfigurasjon dreier seg om det som er spesifikt for organisasjonen. Dette vil blant annet omfatte sertifikater, brukernavn og passord.

I utgangspunktet tenker vi at denne typen konfigurasjon vil være på propertyfiler som man må sørge for å holde vedlike. Integrasjonspunktet skal kunne bruke de siste verdiene i disse filene uten å måtte restarte integrasjonspunktet.