#Installasjonsguide for Integrasjonspunktet
1. [Installere Java runtime environment (JRE)](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#1-installere-java-runtime-environment-jre)
2. [Installere Java Cryptography Extension (JCE)](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#2-installere-java-cryptography-extension-jce)
3. [Opprette en bruker til Altinn formidlingstjeneste](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#3-opprette-en-bruker-til-altinn-formidlingstjeneste)
4. [Sette opp sertifikat i Java Key Store (JKS)](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#4-sette-opp-sertifikat-i-java-key-store-jks)
5. [Laste opp public virksomhetssertifikat til virksomhetssertifikatserveren](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#5-laste-opp-public-virksomhetssertifikat-til-virksomhetssertifikatserveren)
6. [Laste ned og klargjøre Deploy Manager](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#6-laste-ned-og-klargj%C3%B8re-deploy-manager)
7. [Sette opp miljøet til Integrasjonspunktet](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#7-sette-opp-milj%C3%B8et-til-integrasjonspunktet)
8. [Starte Deploy Manager](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#8-starte-deploy-manager)
9. [Verifisere at alt er oppe og snurrer](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#9-verifisere-at-alt-er-oppe-og-snurrer)

### Dette trenger du å finne ut av
Driftsalternativer. Kan din driftsorganisasjon forvalte integrasjonspunktet?

1. Url til arkivsystemet
2. Arkivsystem type
3. Organisasjonsnummeret til virksomheten
4. Brukernavn og passord til Altinn formidlingstjeneste
5. Java Keystore lokasjon (filen hvor sertifikatene ligger. _F. eks. crt/mykeystore.jks_)
6. Java Keystore passord (passordet for å lese sertifikatene)
7. Java Keystore nøkkelord (brukes for å finne riktig sertifikat i keystore)
8. Hvilken port Integrasjonspunktet kan bruke
9. Hvilken port Deploy Manageren kan bruke (default: 8087)

I tilfelle mottaker ikke kan motta meldinger over integrasjonspunktet må følgende konfigureres:

* A. URL til MSH
* B. Brukernavn til MSH
* C. Passord til MSH

### Kan din organisasjon forvalte et integrasjonspunkt?
Integrasjonspunktet er designet slik at den krever minimalt med forvaltning fra virksomheten. Likevel må man ta stilling til om driftsorganisasjonen klarer eller ønsker å forvalte integrasjonspunktet.

###1. Installere Java runtime environment (JRE)
Verifiser at Java er installert. Må være minst versjon 1.7.0
```
java -version
```
Dersom Java ikke er installert, eller versjonen er for gammel, [må den lastes ned](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html) og installeres.

###2. Installere Java Cryptography Extension (JCE)
Dersom det er en ny versjon av Java, så my JCE installeres. Last ned JCE fra [Oracles sider](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html).

Det er ikke noen enkel måte å sjekke om Java Cryptography Extension er installert. Ofte kan det enkleste være å bare laste ned og installere JCE, men om du ønsker å sjekke, kan du gå til mappen ```$JAVA_HOME/jre/lib/security``` og sjekke om filene ```US_export_policy.jar``` og ```local_policy.jar``` har nyere dato enn øvrige filer. Hvis datoen er lik, må du installere JCE.

###3. Opprette en bruker til Altinn formidlingstjeneste
_Prosessen for oppretting av brukere til Altinn Formidlingstjeneste er under arbeid_

###4. Sette opp sertifikat i Java Key Store (JKS)
Når du har fått sertifikatet, må det legges inn på maskinen. Noter deg lokasjonen for sertifikatet, samt brukernavn og passord. Denne informasjonen er nødvendig for punkt #5 i "[Dette trenger du å finne ut av](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Installasjon-av-Integrasjonspunktet#dette-trenger-du-%C3%A5-finne-ut-av)".

###5. Laste opp public virksomhetssertifikat til virksomhetssertifikatserveren
Sertifikatet kan lastes opp til [staging-/demo-server her](http://beta-meldingsutveksling.difi.no:9998), og [test-serveren vil du finne her](http://integrasjonstest-miif.difi.local:9998).

###6. Laste ned og klargjøre Deploy Manager
Installering og oppsett av Deploy Manager er beskrevet i [installasjonsguiden](https://github.com/difi/difi-deploy-manager/wiki/Difi-Deploy-Manager).

###7. Sette opp miljøet til Integrasjonspunktet
Konfigurasjonen av integrasjonspunktet settes opp i integrasjonspunkt-local.properties og monitorApps.json. 
Hvordan man setter opp [integrasjonspunkt-local.properties finner du her](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/wiki/Konfigurasjon-av-integrasjonspunkt)
Hvordan man setter opp [monitorApps.json finner du her](https://github.com/difi/difi-deploy-manager/wiki/Struktur-p%C3%A5-monitorApps.json)

###8. Starte Deploy Manager
[Hvordan man starter Deploy Manager finner du her](https://github.com/difi/difi-deploy-manager/wiki/Difi-Deploy-Manager#installasjonstart)

###9. Verifisere at alt er oppe og snurrer
Etter at Deploy Manageren er startet, vil den hente siste versjon av Integrasjonspunktet og starte det. Dette kan ta et par minutter, så det vil være en fin anledning å hente seg en kaffekopp mens man venter.

Når Integrasjonspunktet er klart, kan du åpne en nettleser og taste ```http://localhost:9000/api/running```. Da vil du få en oversikt over applikasjoner som Deploy Manager kjører. ```http://localhost:<port-til-integrasjonspunkt>/noarkExchange?wsdl``` skal gi response i form av en wsdl når Integrasjonspunktet har startet.

#Installere integrasjonspunktet
Last ned deployment manager og start den. Deployment manager vil finne siste versjon av integrasjonspunktet, laste den ned og starte den.

Konfigurer ditt arkivsystem til å sende meldinger til integrasjonspunktet.

## Slik konfigurerer du Integrasjonspunktet
Konfigurasjonsinstillingene legges to steder. Sensitiv informasjon skal ligge i _integrasjonspunkt-local.properties_, mens innstillinger legges i _data/monitoringApps.json_.

Legg inn det du fant ut ovenfor på følgende sett

1. **noarksystem.endpointURL** = _det du fant ut på punkt 1 ovenfor_
2. **noarksystem.type** = _enten **P360** eller **ePhorte**_
3. **orgnumber** = _det du fant ut på punkt 3_
4. **altinn.username** = _det du fant ut på punkt 4_
5. **altinn.password** = _det du fant ut på punkt 5_
6. **keystorelocation** = _det du fant ut på punkt 6_
7. **privatekeypassword** = _det du fant ut på punkt 7_
8. **privatekeyalias** = _det du fant ut på punkt 8_
9. **server.port** = _port til integrasjonspunktet_

* A1. **msh.endpointURL**= = _det du fant ut på punkt A_
* A2. **msh.userName**= _det du fant ut på punkt B_
* A3. **msh.password**= _det du fant ut på punkt C_

## Dersom du ønsker at Integrasjonspunktet skal overvåkes sentralt
Sentral overvåking innebærer at status samt en del statistikk sendes sentralt. Man vil tidligere få melding om feil, og man kan i enkelte tilfeller rette feilen før den påvirker produksjonen (før en feilet melding blir savnet).

**Parametre for aktivering av sentral overvåking**
1. spring.boot.admin.url
2. spring.boot.admin.client.name
3. spring.boot.admin.autoDeregistration
4. spring.boot.admin.client.serviceUrl

## Feilsøking
Dersom du får feilmeldingen av typen
`javax.xml.ws.WebServiceException: Failed to access the WSDL at: https://at06.altinn.basefarm.net/ServiceEngineExternal/BrokerServiceExternalBasic.svc?wsdl. It failed with: 
    sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target.`

Må sertifikates installeres i JKS fila _cacerts_ som ligger i _$JAVA_HOME/jre/lib/security_. For dette formålet kan du bruke verktøyet **Portecle** etter guiden [Connecting to ssl services](https://confluence.atlassian.com/jira/connecting-to-ssl-services-117455.html). Da tar man inspect SSL certificate mot URL i feilmeldingen. I eksempelet over er det at06.altinn.basefarm.net