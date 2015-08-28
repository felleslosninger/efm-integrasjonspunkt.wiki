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

Denne typen konfigurasjon vil gis ved propertyfiler eller oppstartsparametere til Java VM. I de tilfellene der propertyfiler brukes kan verdiene endres, uten omstart av integrasjonspunkt.

### nøkler og oppstart av integrasjonspunkt

Integrasjonspunktet trenger tilgang til et virksomhetssertifikat i en Java Key Store (JKS) på lokalt filsystem. Oppstartsparametere brukes for å bestemme lokasjon, passord og alias for privatnøkkelen.  
 
Integrasjonspunktet startes slk

> java -jar -Dprivatekeyalias=987464291 -Dkeystorelocation=test-certificates.jks -Dprivatekeypassword=changeit target/integrasjonspunkt-1.0-SNAPSHOT.jar no.difi.meldingsutveksling.IntegrasjonspunktApplication --spring.profiles.active=dev

|parameter|betydning|
|---|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore |
|privatekeylocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet |
|privatekeypassword | passord for privatnøkkel |

Integrasjonspunktet loggfører viktige hendelser, og disse gjøres tilgjengelig via et REST grensesnitt.
http://localhost:9090/api/eventLog/event