##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

Konfigurasjon leses fra fire kilder;

- application.properties - teknisk konfigurasjon som eureka, server, ASCI-Banner osv. En lokal installasjon skal aldri behøve å endre dette. 
- System. (-D) opsjoner satt når VMen startes opp. Sensitive opplysninger som keystore lokasjon og brukernavn/passord settes her
- integrasjonspunkt.properties som er pakket inn i installasjonen. Her ligger defaultverdier fra DIFI. 
- integrasjonspunkt-local.properties som overstyrer konfigurasjon fra overnevnte kilder.

##Integrasjonspunktets parametere 

|parameter|betydning|kategori|
|---|---|----|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore | lokal, Java VM arg|
|privatekeylocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet | lokal, Java VM arg|
|privatekeypassword | passord for privatnøkkel | lokal, Java VM arg|
|noarksystem.endpointURL|endepunkt til Sak/arkivløsning sin NOARK webtjeneste|lokal| integrasjonspunkt.properties |
|adresseregister.endPointURL | URL til endepunkt for adresseregister eks (http://10.243.200.51:9999/) |integrasjonspunkt.properties|
|altinn.streamingservice.url | URL til endepunkt for nedlasting i Altinn |integrasjonspunkt.properties|
|altinn.brokerservice.url | URL til endepunkt for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.username | teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.password | passord for teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|