##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

Konfigurasjon leses fra fire kilder;

- application.properties - teknisk konfigurasjon som eureka, server, ASCI-Banner osv. En lokal installasjon skal aldri behøve å endre dette. Denne filen er pakket inn i applikasjonen.
- System. (-D) opsjoner satt når VMen startes opp. Sensitive opplysninger som keystore lokasjon og brukernavn/passord settes her
- integrasjonspunkt.properties - Her ligger defaultverdier fra DIFI. Denne filen er pakket inn i applikasjonen.
- integrasjonspunkt-local.properties - Overstyrer konfigurasjon fra overnevnte kilder. Denne filen ligger i oppstartsmappen til integrasjonspunktet 

##Integrasjonspunktets parametere 

|parameter|betydning|kategori|
|---|---|----|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore | Java VM arg|
|keystorelocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet | Java VM arg|
|privatekeypassword | passord for privatnøkkel | Java VM arg|
|noarksystem.endpointURL|endepunkt til Sak/arkivløsning sin NOARK webtjeneste| integrasjonspunkt.properties |
|adresseregister.endPointURL | URL til endepunkt for adresseregister eks (http://http://integrasjonstest-miif.difi.local:9999/) |integrasjonspunkt.properties|
|altinn.streamingservice.url | URL til endepunkt for nedlasting i Altinn |integrasjonspunkt.properties|
|altinn.brokerservice.url | URL til endepunkt for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.username | teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.password | passord for teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|