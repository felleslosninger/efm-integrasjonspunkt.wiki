##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

Konfigurasjon leses fra fire kilder;

- application.properties - teknisk applikasjonsbasert konfigurasjon.
- integrasjonspunkt.properties - defaultverdier og oppsett for integrasjonspunktet.
- integrasjonspunkt-local.properties - filen er lokal, så sensitive opplysninger som keystore, brukernavn/passord settes her
- System. (-D) opsjoner satt når VMen startes opp. Mindre sensitive opplysninger som organisasjonsnummer settes her.

application.properties og integrasjonspunkt properties kan kun endres programatisk. 

##Integrasjonspunktets parametere 

|parameter|betydning|kategori|
|---|---|----|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore | Java VM arg|
|keystorelocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet | Java VM arg|
|privatekeypassword | passord for privatnøkkel | Java VM arg|
|server.port| porten integrasjonspunktet skal startes opp på | Java VM arg|
|spring.profiles.active|Miljø/server. Kan settes til dev, itest, systest, staging og prod| Java VM arg|
|orgnumber|Organisasjonsnummer| Java VM arg|
|noarksystem.endpointURL|endepunkt til Sak/arkivløsning sin NOARK webtjeneste| integrasjonspunkt.properties |
|noarksystem.type|Type noark-tjeneste, for eksempel ePhorte| integrasjonspunkt.properties|
|altinn.username | teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|
|altinn.password | passord for teknisk bruker for medlingsutveksling i Altinn |integrasjonspunkt.properties|

##Setting av miljø
Det finnes flere properties som settes vha miljø. Disse ligger i ```application-{miljø}.properties``` og ```integrasjonspunkt-{miljø}.properties``` hvor {miljø} er navnet på miljøet.

Miljøet settes ved hjelp av ```spring.profiles.active={miljø}```. Gyldige verdier for {miljø} er:
- dev : developer's machine
- itest : integrasjonstest
- systest : systemtest
- staging : staging-server, ment for piloter og release candidates
- production : nedlastinger fra Maven Central, produksjonsmiljø