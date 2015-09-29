+ [Hvordan starter jeg tjenestene på Test-serveren](#drift)
+ [Hva er URL'ene til tjenestene](#applikasjoner)

---

(in progress)

<a name="applikasjoner">
### Applikasjoner

##### Test-server IP-adresse: 10.243.200.51


| Applikasjon            | Port | URL          | Annet           |
|------------------------|------|--------------|-----------------|
|Adresseregister         |9999  |/certificates |                 |
|Difi Integrasjonspunkt 1|8098  |/noarkExchange|Org.nr: 910075918|
|                        |      |/receive      |                 |
|Difi Integrasjonspunkt 2|8099  |/noarkExchange|Org.nr: 911077473|
|                        |      |/receive      |                 |
|Monitoring              |8090  |              |Spring Admin UI  |
|Deploy Manager           |9000  |              |                 |
|Difi Integrasjonspunkt DM|8097  |/noarkExchange|Org.nr: 974720760|
|                         |      |/receive      |                 |

<a name="drift">
### Drift av tjenestene på Test-serveren

**Adresseregister**

```shell
$ cd /home/miif/github_source/meldingsutveksling-mellom-offentlige-virksomheter/adresseregister-web
$ ./start-adresseregister.sh
```

Start-scriptet bygger Adresseregisteret (kun dersom jar-filen mangler), bygger et Docker-image og starter den og til slutt legger scriptet inn automatisk to standard sertifikater (de samme som er forklart i installasjonsguiden).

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