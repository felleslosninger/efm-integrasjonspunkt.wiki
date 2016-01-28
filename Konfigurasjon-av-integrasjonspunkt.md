##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

Konfigurasjon leses fra fire kilder;

- application.properties - teknisk applikasjonsbasert konfigurasjon.
- integrasjonspunkt.properties - defaultverdier og oppsett for integrasjonspunktet.
- integrasjonspunkt-local.properties - filen er lokal, så sensitive opplysninger som keystore, brukernavn/passord settes her
- System. (-D) opsjoner satt når VMen startes opp. Mindre sensitive opplysninger som organisasjonsnummer settes her.

application.properties og integrasjonspunkt properties kan kun endres programatisk. 

##Integrasjonspunktets parametere 

|parameter|betydning|kategori|verdi|
|---|---|----|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore | Java VM arg|
|keystorelocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet | Java VM arg|
|privatekeypassword | passord for privatnøkkel | Java VM arg|
|server.port| porten integrasjonspunktet skal startes opp på |
|noarksystem.endpointURL|endepunkt til Sak/arkivløsning sin NOARK webtjeneste| integrasjonspunkt.properties |
|adresseregister.endPointURL | URL til endepunkt for adresseregister eks (http://integrasjonstest-miif.difi.local:9999/) |integrasjonspunkt.properties|
|altinn.streamingservice.url | URL til endepunkt for nedlasting i Altinn |integrasjonspunkt.properties|
|altinn.brokerservice.url | URL til endepunkt for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.username | teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.password | passord for teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|