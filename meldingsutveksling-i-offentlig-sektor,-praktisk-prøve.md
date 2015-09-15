Dette dokumentet beskriver det tekniske utviklingsmiljøet til prosjektet, og hvordan kan kommer i gang med utvikling. Tegningen under viser hvilke komponenter som er i bruk i en ende-til ende overføring av dokument. Alle prosessene kjøres typisk på lokal utviklingsmaskin, med unntak  NOARK-system "simulator". 

![](https://raw.githubusercontent.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/master/documetation/models/Images/utviklingsmiljo.png?token=AAhiUAh6_P-KH-Swjxweij0esMDFMgatks5U2ebjwA%3D%3D)

##known issues 

* Koden bruker DIFI sitt bibliotek for validering av virksomhetssertifkater - og testsertifikater laget av modulen. Det er verdt å legge merke til at integrasjonspunktet gjør kjedevalidering, utløpsdato-og oid -validering, men ikke revokasjon (CLR eller OSCP)   

* For å bygge løsningen må du selv konfigurere lokal settings.xml i maven og legge til et "repository" for difi-interne prosjekter. Integrasjonspunktet avhenger av modulene oxalis-outbound og virksomhetssertifikatvalidator. Som en workaround er det mulig å klone modulene fra github - og bygge de selv. 

* All kode som håndterer kvitteringer er å anse som lite prod-klart, og vil ikke fungere bra under last. Årsaken er avhengighet til underliggende filsystem ved generering av kvittering. 

* Prosjektet har ikke prioritert å strømlinjeforme Maven konfigurasjonen og pomer. Det er for eksempel mange avhengigheter til versjon 1.0-SNAPSHOT - istedet for å bruke en maven variabel fra parent. 


## Oxalis og virksomhetssertifikatvalidator

Det er nødvendig å klone + bygge følgende moduler før man bygger prosjektet. Alternativt kan man som nevnt i "known issues" konfigurere et difi-internt repository i parent-pom.

> git clone https://github.com/difi/oxalis.git  
> git clone https://github.com/difi/Virksomhetsserifikatvalidator.git  

## Ubegrenset krypering

Installer følgende i den kjørende JVMen man skal bruke
http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html
(%JAVA_HOME%\jre\lib\security)

# moduler
Her følger en oversikt over modulene som inngår i et lokalt utviklingsmiljø.  

##Integrasjonspunkt
Denne modulen implementerer en webtjeneste som implementerer BEST/EDU grensesnittet. Komponenten har to funksjoner. og eksponerer en web-tjeneste med to endepunkter. 

- Motta meldinger, på standardisert format, for videre arkivering i saksbehandlingsystem (`{host}/receive`)
- Ta imot meldinger fra saksbehandlingsystem og videreformidle til transportlaget (`{host}/noarkExchange` )

Implementasjonen er basert på JAX-WS versjon 2.2 som er en del av Java EE7. Prosjektet bygger en app-server agnostisk WAR fil som står på egne ben. I prosjektet har vi kjørt en instans av integrasjonspunktet på skytjenesten Heroku. 

I et typisk utviklingsmiljø vil man sette opp to integrasjonspunkt (se tegning) - ett for avsender og etter for mottaker. Disse må konfigureres med korrekt Virksomhetssertifikat, og må kjøre på ulike porter. 

> Start to av disse 



> java -jar -Dprivatekeyalias=987464291 -Dprivatekeyloacation=src/main/resources/test-certificates.jks -Dprivatekeypassword=changeit target/integrasjonspunkt-1.0-SNAPSHOT.jar no.difi.meldingsutveksling.IntegrasjonspunktApplication --spring.profiles.active=dev

> java -jar -Dprivatekeyalias=974720760 -Dprivatekeyloacation=src/main/resources/test-certificates.jks -Dprivatekeypassword=changeit target/integrasjonspunkt-1.0-SNAPSHOT.jar no.difi.meldingsutveksling.IntegrasjonspunktApplication --spring.profiles.active=dev

Tjenestene til integrasjonspunktet blir  gjort tilgjengelig på følgende URLer 

* http://localhost:9090/noarkExchange
* http://localhost:9090/receive
* http://localhost:9091/noarkExchange
* http://localhost:9091/receive

integrasjonspunktet loggfører viktige hendelser, og disse gjøres tilgjengelig via et REST grensesnitt.
http://localhost:9090/integrasjonspunkt/api/eventLog/event

## Hvordan pushe integrasjonspunkt til Heroku?

Fordi applikasjonen ikke ligger på rotnivå i repository må man gjøre et lite triks for å pushe til Heroku. Man må stå i repositpory rot, og kjøre denne git kommandoen. 

 `git push heroku `git subtree split --prefix praktiskprove master`:master --force`

## Konfigurasjon
Integrasjonspunktet har en konfigurasjonsfil som brukes til å angi hvor saksbehandlingsystemet sin web-tjeneste for å motta dokumenter finnes. Dette er nødvendig for "mottaker", men siden integrasjonspunkt er symetriske skal alltid denne property filen være med.  

`integrasjonspunkt.proeprties`
noarksystem.endpointURL=http://muv-saksbehandling.herokuapp.com/noarkExchange

Integrasjonspunktet leser også adresseregister.properties for å angi adressen til adresseregister.

## Adresseregister

Adresseregisteret brukes til å slå opp virksomhetssertifikat basert på organisasjonsnummer. For at integrasjonspunktet skal fungere må sertifikat til både mottaker og avsender være i adresseregisteret. 
 
>Start adresseregisteret. Working directory skal være satt til modulen adresseregister-web
>java -jar target/adresseregister-web-1.0-SNAPSHOT.jar

### Eksempelsertifikater

Vi anbefaler på det sterkeste å bruke en REST plugin til nettleser. For eksempel Postman når man jobber mot adresseregisteret.  Her følger her to request-bodyer som kan brukes for å registrere virksomhetssertifikater; Requestene skal postes til "certificates" ressursen, eksempelvis på URL http://localhost:9999/certificates/ - disse sertifikatene er med i vedlagte keystore.

Verktøy for å scape JSON strenger kan være kjekt å ha om man skal laste opp andre sertifikater
> http://bernhardhaeussner.de/odd/json-escape/

>Last opp følgende to sertifikater til adresseregisteret. POST metode til http://localhost:9999/certificates/ 

`{`
`"organizationNumber" : "987464291", `
`"orgName" : "DIFI",`
  `"pem" : "-----BEGIN CERTIFICATE-----\nMIID/DCCAuSgAwIBAgIENA0fKzANBgkqhkiG9w0BAQsFADBeMRIwEAYDVQQKEwlEaWZpIHRlc3Qx\nEjAQBgNVBAUTCTk5MTgyNTgyNzE0MDIGA1UEAxMrRElGSSB0ZXN0IHZpcmtzb21oZXRzc2VydGlm\naWF0IGludGVybWVkaWF0ZTAeFw0xNTAxMDEyMzQ2MzNaFw0xNzAyMDEyMzQ2MzNaMD0xEjAQBgNV\nBAUTCTk4NzQ2NDI5MTEnMCUGA1UEAxMeRElGSSB0ZXN0IHZpcmtzb21oZXRzc2VydGlmaWF0MIIB\nIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzsS7f45nBO8bL+nQ/oxUHEaSRg+zhwWZ8HVt\nFucoXi+hLt89IFM/OiC9YYaidjGo8P+C4FfDzeUJolsApeQ3c0I94Uhz+MICi0GgPYKbyw9EPMTD\nmuCkjbaMk3e+EbuzDiE2usYNWtIpzdRgqPTxOXToBydD4qFx8rLOfTzRqufTOD85xLTfKm0tlibM\n25z4pf9FMgPnZ8c735EN/Pe7ok2uVpnWDj9YlESGJyhUeQJKZotNsGILAm6o5hNWBUh7bY18rDiG\nZjPjZ36JH0sQRsITRy3Nhc/KpxkDMqXY2LcotMM8XoilI/YKkhJvg/e0qYT6fnFcDaU46hzYVSn9\nwwIDAQABo4HiMIHfMIGLBgNVHSMEgYMwgYCAFBwaROx+jMV17T8nbBo+6Vf0hn38oWKkYDBeMRIw\nEAYDVQQKEwlEaWZpIHRlc3QxEjAQBgNVBAUTCTk5MTgyNTgyNzE0MDIGA1UEAxMrRElGSSB0ZXN0\nIHZpcmtzb21oZXRzc2VydGlmaWF0IGludGVybWVkaWF0ZYIEIbToeDAdBgNVHQ4EFgQU1Nh6rWdb\n8KkNiKfOcQjiAfuGJCEwCQYDVR0TBAIwADAVBgNVHSAEDjAMMAoGCGCEQgEBAQFkMA4GA1UdDwEB\n/wQEAwIEsDANBgkqhkiG9w0BAQsFAAOCAQEAAcMiUkXq1IO3M/wU1YbdGr6+2dhsgxKaGeDt7bl1\nefjyENXI6dM2dspfyVI+/deIqX7VW/ay8AqiNJyFlvA9CMxW51+FivdjGENzRAKGF3pFsvdwNBEw\nFQSZCYoo8/gm59SidmnPNFeziUsE3fbQ22BPxW3l8ScSbYhgLlK9Tkr/ul3h7ByVtUdolP99eyCp\n1/TgC8EBZHZRC1v221+0AQ09A/SI/gyomgCeXVfH1Ll08v7BCTE1nE1aUqMDpDjOeWc73+f2X6vb\nUQdK4QwRU+pl5Oz6QgAFZ2mOD6DmqRfVoibM9sWgCkO5t6lpW86E/wixZBfS9TW/RJgH7461gg==\n-----END CERTIFICATE-----\n"`
`}`

{
"organizationNumber" : "974720760", 
"orgName" : "DIFI",
  `"pem" : "-----BEGIN CERTIFICATE-----\nMIID/DCCAuSgAwIBAgIEAs0dWzANBgkqhkiG9w0BAQsFADBeMRIwEAYDVQQKEwlEaWZpIHRlc3Qx\nEjAQBgNVBAUTCTk5MTgyNTgyNzE0MDIGA1UEAxMrRElG`SSB0ZXN0IHZpcmtzb21oZXRzc2VydGlm\naWF0IGludGVybWVkaWF0ZTAeFw0xNTAxMDEyMzQ2MzNaFw0xNzAyMDEyMzQ2MzNaMD0xEjAQBgNV\nBAUTCTk3NDcyMDc2MDEnMCUGA1UEAxMeRElGSSB0ZXN0IHZpcmtzb21oZXRzc2VydGlmaWF0MIIB\nIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAs5x8oBOdp/8UhixN20lSNl8z9WyrgUSGNtKC\nvuArrIgMw8AcdozlrzJ2sp1Lg94czA1iURtAsky/F3DJ8VGCjvk04jcj/dKuOsMvwGK2TJPn4JPn\nBIeJls/8yvBT1VJnQ0+0xxuenL7vAH5sbP1B2qC6Pnf3WN9l8iQrUTsAzR7nzrwlDI1BWJsmI0PD\ngsoQ5ErEfgw7cDSGi/4S0NiPZUYfeWjha1LTeObDNP6+gfxzI/smT4e/JxcwgYMS/SJLFnPxb7zj\nQNoXuakilYZ3TyPxk8ZwHzJztV5UcykElVGuyhswAOTs/xrJHCnUfF1bLNlffTUVr+zWSfHugQTo\nhQIDAQABo4HiMIHfMIGLBgNVHSMEgYMwgYCAFBwaROx+jMV17T8nbBo+6Vf0hn38oWKkYDBeMRIw\nEAYDVQQKEwlEaWZpIHRlc3QxEjAQBgNVBAUTCTk5MTgyNTgyNzE0MDIGA1UEAxMrRElGSSB0ZXN0\nIHZpcmtzb21oZXRzc2VydGlmaWF0IGludGVybWVkaWF0ZYIEIbToeDAdBgNVHQ4EFgQUg1V9fWXp\n17AzpIFKLRg+w+lCnA0wCQYDVR0TBAIwADAVBgNVHSAEDjAMMAoGCGCEQgEBAQFkMA4GA1UdDwEB\n/wQEAwIEsDANBgkqhkiG9w0BAQsFAAOCAQEARBc7eqN4p0a9Qifsm1IblS9F5HC06VYQRA6MjihV\nzZILeN3nf1w4TShzrWCKPJBjPBycfXoKzxsIaQpSIKVw/hBmZ/l/xyTGZinAG2YgpDEdS+FbEh24\ndXhMNRKO07YhArVcUacrmV9UqZwCwulrvF34Y2kKpLUBZs1Sp9b29heLOR+Z1Xefl3k496HViZs9\n6EJuAak/ydgonwcxxLRhgP70E/IFEygTOLiOxNR9Hec4snWK2nRpMLZq/oQlpxC3SbbkOVAx2ufl\nd+SaMaGEVI32ySdbRSuEsskIDx0zy5rZuzaudcNdwLKWaHtB8pk1KJtpEFu2LCo4kK1I4TWx1Q==\n-----END CERTIFICATE-----\n"}

##SBD-Reader

Denne modulen brukes til å flytte SBD filer fra enten Oxalis inbound eller filsystemet til mottakende integrasjonspunkt. Modulen er kommandolinjebasert 

>java -jar target/sbd-reader-1.0-SNAPSHOT-jar-with-dependencies.jar  
>usage: sbdreader  
>
> -d,--inputdirectiory    The folder from which to read XMLs  
> -f,--inputfile <arg>    URI for a Standard Business document  
> -h,--help               print this message  
> -k,--knutepunkt <arg>   URL for the knutepunkt to call  
> -r                      Recursively go trough sub-folders  

For å flytte en fil fra lokalt filsystem til mottakende integrasjonspunkt kan man for eksmpel kjøre kommandlinjen 

> java -jar target/sbd-reader-1.0-SNAPSHOT-jar-with-dependencies.jar -f 987464291-1422945602331.xml -k http://localhost:9090/integrasjonspunkt/receive
 
## NOARK "simulator"

Noark-systemene eksponerer samme grensesnitt som integrasjonspunktet (putMessage). Man kan derfor bruke en ekstra installasjon av et integrajonspunkt som en et Mock-noarksystem. Prosjektet har et kjørende integrasjonspunkt som er konfigurert til utelukkende logge inkommende meldinger i hendelsesloggen på skytjenesten Heroku.

Man kan også bruke et "vanlig" integrasojonspunkt, startet med jetty:run, til dette, men da må man sette Spring profilen til "heroku" (burde strengt tatt vært døpt om til "noarksim", "logonly" eller noe i den retningen)

Så lenge instansen kjører står DIFI eller andre fritt til å bruke følgende heroku web dyno http://muv-saksbehandling.herokuapp.com/

EventLog leses på  

>http://muv-saksbehandling.herokuapp.com/api/eventLog/event