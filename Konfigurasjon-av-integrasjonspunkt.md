For å gjøre integrasjonspunktet i stand til å lese både lokal og delt konfigurasjon under kjøring uten omstart a prosesser har vi evaluert Netflix sit bibliotek Archaius (https://github.com/Netflix/archaius) som er basert på Apache sitt commons configuration bibliotek (http://commons.apache.org/proper/commons-configuration/) 

##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

#Eureka vs Archaeus

Eureka er i utgangspunktet et bibliotek for discovery og klientside lastbalansering i en arkitektur basert på mikrotjenester. Eureka har også mulighet til å lagre konfigurasjon. Etter en evaluering har vi konkludert med at Eureka ikke dekke vårt konfigurasjonsbehov. Se [Eureka evaluering](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Eureka-evaluering) for mer informasjon.

Endepunkter til webtjenester som er en del av DIFI sin infrastruktur (Adresseregister, Adminserver) skal ikke være en del av konfigurasjonen. Disse tjenestene vil registrere seg selv med DIFI sin Eureka server ved oppstart. 

Endepunkter til eksterne tjenester, utenfor DIFI sin infrastruktur skal være en del av felles konfigurasjon.  

Integrasjonspunktet har følgende parametere 

|parameter|betydning|kategori|Leses fra|
|---|---|----|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore | lokal | Java VM arg|
|privatekeylocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet | lokal| Java VM arg|
|privatekeypassword | passord for privatnøkkel | lokal | Java VM arg|
|noarksystem.endpointURL|endepunkt til Sak/arkivløsning sin NOARK webtjeneste|lokal| integrasjonspunkt.properties |
|spring.boot.admin.url|URL til DIFI sin monitorieringstjeneste|felles| integrasjonspunkt.properties|


Integrasjonspunktet startes slik

> java -jar -Dprivatekeyalias=987464291 -Dkeystorelocation=test-certificates.jks -Dprivatekeypassword=changeit target/integrasjonspunkt-1.0-SNAPSHOT.jar no.difi.meldingsutveksling.IntegrasjonspunktApplication --spring.profiles.active=dev


