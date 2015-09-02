I piloten har vi testet ut Netflix sit bibliotek Archaius (https://github.com/Netflix/archaius) som er basert på Apache sitt commons configuration bibliotek (http://commons.apache.org/proper/commons-configuration/) Dette gjør integrasjonspunktet i stand til å lese både lokal og delt konfigurasjon under kjøring uten omstart a prosesser.

##Bakgrunn 

Integrasjonspunktet må konfigureres for hver installasjon. Noen parametere vil være lokale som for eksempel fillokasjon for virksomhetssertifikat og endepunkt for NOARK webtjeneste. Andre parametere vil være felles for alle integrasjonspunkt, for eksempel URL til Altinn sin webtjeneste. 

Endepunkter til webtjenester som er en del av DIFI sin infrastruktur (Adresseregister, Adminserver) skal ikke være en del av konfigurasjonen. Disse tjenestene vil registrere seg selv med DIFI sin Eureka server ved oppstart. 

Vi har evaluert Eureka til konfigurasjon av tjenester integrasjonspunktet benytter og kommet til konklusjon av at den ikke passer vårt bruk. Se [Eureka evaluering](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Eureka-evaluering) for mer informasjon.

Endepunkter til eksterne tjenester, utenfor DIFI sin infrastruktur skal være en del av felles konfigurasjon.  

Integrasjonspunktet startes slik

> java -jar -Dprivatekeyalias=987464291 -Dkeystorelocation=test-certificates.jks -Dprivatekeypassword=changeit target/integrasjonspunkt-1.0-SNAPSHOT.jar no.difi.meldingsutveksling.IntegrasjonspunktApplication --spring.profiles.active=dev

|parameter|betydning|
|---|---|
|privatekeyalias | alias for privatnøkkelen i oppgitt keystore |
|privatekeylocation | lokasjon på filsystemet der keystore med virksomhetssertifikat finnes. Absolutt path, eller relativ til der Java VM er startet |
|privatekeypassword | passord for privatnøkkel |
