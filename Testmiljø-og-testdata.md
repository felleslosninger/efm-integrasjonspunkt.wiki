Testdata



+ [Hvordan starter jeg tjenestene på Test-serveren](#drift)
+ [Hva er URL'ene til tjenestene](#applikasjoner)
+ [Dokumentasjon av Deploy Manager](https://github.com/difi/difi-deploy-manager/wiki)

## Testdata
 
|organisasjon|orgnr|altinn brukernavn|altinn passord|
|----|---|---|---|
|Biristrand|910075918|2411|BAKKER2|
|Lote|910077473|2422|ROBSTAD1|

(in progress)

<a name="applikasjoner">
### Applikasjoner

##### Test-server IP-adresse: Integrasjonstest-miif.difi.local

| Applikasjon               | Port | URL            | Annet |Virksomhet|
|---------------------------|------|----------------|-------|----------|
|Nexus (open source)        |8081  |                |See nexus documentation ||
|Difi Integrasjonspunkt DM  |8097  |/noarkExchange  |Org.nr: 974720760 ||
|                           |      |/receive        | ||
|Difi Integrasjonspunkt 1   |8098  |/noarkExchange  |Org.nr: 910075918 | Biristrand|
|                           |      |/receive        | ||
|Difi Integrasjonspunkt 2   |8099  |/noarkExchange  |Org.nr: 910077473 | Lote|
|                           |      |/receive        | ||
|Monitoring                 |8090  |                |Spring Admin UI ||
|Eureka                     |8761  |                | | |
|Deploy Manager             |9000  |/api/running    |Info om apps som kjøres av DM ||
|                           |      |/api/remotelist |Info om apps som skal administreres av DM ||
|Virksomhetssertifikatserver|9998  |                |Virksomhetssertifikatvalidator server||
|Adresseregister            |9999  |/certificates   | ||

<a name="drift">
### Drift av Adresseregister og Integrasjonspunkt på test-serveren

**Adresseregister**

```shell
$ cd /home/miif/github_source/meldingsutveksling-mellom-offentlige-virksomheter/adresseregister-web
$ ./start-adresseregister.sh
```

Start-scriptet bygger Adresseregisteret (kun dersom jar-filen mangler), bygger et Docker-image og starter den og til slutt legger scriptet inn automatisk to standard sertifikater (de samme som er forklart i installasjonsguiden).


**Staging server**

ip: https://beta-meldingsutveksling.difi.no


**Nexus**
Nexus Open Source er installert på Deploy Manager. Formålet med serveren er å teste nedlasting og restart som foretas av Deploy Manager.

Nexus er installert i et Docker-image som hentes fra https://hub.docker.com/r/sonatype/nexus/ 

Repository må opprettes med følgende innstillinger:
- Repository ID: difi.meldingsutveksler
- Repository Name: Difi Meldingsutveksler
- Repository Type: hosted
- Provider: Maven 2
- Repository Policy: Snapshot
- Deployment Policy: Allow Redeploy

**Integrasjonspunkt 1 og 2**

Integrasjonspunktene bygges av og startes av Jenkins. Ved normal drift av test-serveren skal det derfor kun være nødvendig å kjøre et vanlig bygg. Dersom du likevel har behov for å enten starte dem manuelt eller å debugge, kan du trigge start-scriptet til Jenkins:

```shell
$ cd && ./deploy-integrasjonspunkt.sh
```

Deployment-scriptet utfører flere steg:

1. Stopp Integrasjonspunkt-endepunktene (dvs Docker-containerne) dersom de kjører
2. Oppretter filen integrasjonspunkt-local.properties og legger inn et organisasjonsnummer (en for hvert endepunkt som scriptet bygger).
3. Sletter gamle foreldede Docker-imager og de gamle containerene.
4. Bygger nye image og starter dem i nye containere.

**Monitorering**

```shell
$ cd /home/miif/github_source/meldingsutveksling-mellom-offentlige-virksomheter/monitorering
$ ./start-monitor-linux.sh
```

Start-scriptet håndterer to tilhørende moduler: "eureka" og "monitorering". Først bygges begge modulene (kun dersom jar-filene mangler), deretter bygges to lenkede Docker-image og til slutt starter dem. Deretter kan du aksessere tjenesten via linken i oversikten under.

###Drift av Deployment Manager på test-server
Deploy av Deployment Manager (DM) går automatisk når kode pushes til Github.
Jenkins detekterer at det er ny kode på master-branchen og bygger. Ved vellykket bygg kopierer Jenkins filen over til test-serveren med kommandoen
```
scp $WORKSPACE/deploy-manager/target/deploy-manager-${POM_VERSION}.jar maintainer@[IP til test-serveren]:/home/miif/builds/deploymanager
```
Deretter kjøres scriptet /home/miif/deploy-manager-test.sh med tilgang til root. Dette skriptet stanser kjørende versjon av DM og starter den nye.

Når DM starter, vil den sjekke versjon på siste produksjonssatte Integrasjonspunkt, og eventuelt laste ned før det startes opp. For å sjekke at Integrasjonspunktet har startet, kan man åpne adressen
```
[IP til testserver]:8097/receive
```

Dokumentasjon av [Deploy Manager](https://github.com/difi/difi-deploy-manager/wiki)