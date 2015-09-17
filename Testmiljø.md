+ [Hvordan starter jeg tjenestene på Test-serveren](#drift)
+ [Hva er URL'ene til tjenestene](#applikasjoner)
***

(in progress)

<a name="drift">
### Drift av tjenestene på Test-serveren

Adresseregister

```shell
$ cd /home/miif/github_source/meldingsutveksling-mellom-offentlige-virksomheter/adresseregister-web
$ ./start-adresseregister.sh
```

<a name="applikasjoner">
### Applikasjoner

##### Test-server IP-adresse: 10.243.200.51

Adresseregister

http://10.243.200.51:9999/certificates

Difi_Integrasjonspunkt 1

http://10.243.200.51:8098/noarkExchange  
http://10.243.200.51:8098/receive

Difi_Integrasjonspunkt 2

http://10.243.200.51:8099/noarkExchange  
http://10.243.200.51:8099/receive

Monitorering (Spring Admin UI)

http://10.243.200.51:8090