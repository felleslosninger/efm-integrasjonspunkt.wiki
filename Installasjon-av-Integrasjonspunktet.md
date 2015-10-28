# Dette må du gjøre før du kan bruke Integrasjonspunktet
1. Opprette en bruker til Altinn formidlingstjeneste. _Brukeren må være knyttet opp mot organisasjonsnummeret til virksomheten_
2. Installere Java runtime environment (JRE). Minimum versjon 7. Helst versjon 8.
3. Installere Java Cryptography Extension (JCE) for JRE versjonen fra punkt 2.
4. Opprette en Java Key Store (JKS) som inneholder virksomhetssertifikatet
5. Laste opp virksomhetssertifikatet til _adresseregisteret_

## Dette trenger du å finne ut av
Driftsalternativer. Kan din driftsorganisasjon forvalte integrasjonspunktet?

1. Url til arkivsystemet
2. Arkivsystem type
3. Organisasjonsnummeret til virksomheten
4. Brukernavn til Altinn formidlingstjeneste
5. Passord til Altinn formidlingstjeneste
6. Java Keystore lokasjon (filen hvor sertifikatene ligger. _F. eks. crt/mykeystore.jks_)
7. Java Keystore passord (passordet for å lese sertifikatene)
8. Java Keystore nøkkelord (brukes for å finne riktig sertifikat i keystore)
9. Hvilken port integrasjonspunktet kan bruke

I tilfelle mottaker ikke kan motta meldinger over integrasjonspunktet må følgende konfigureres:

* A1. URL til MSH
* A2. Passord til MSH
* A3. Passord til MSH

## Kan din organisasjon forvalte et integrasjonspunkt?
Integrasjonspunktet er designet slik at den krever minimalt med forvaltning fra virksomheten. Likevel må man ta stilling til om driftsorganisasjonen klarer eller ønsker å forvalte integrasjonspunktet.

# Installere integrasjonspunktet
Last ned deployment manager og start den. Deployment manager vil finne siste versjon av integrasjonspunktet, laste den ned og starte den.

Konfigurer ditt arkivsystem til å sende meldinger til integrasjonspunktet.

## Slik konfigurerer du integrasjonspunktet
Åpne _integrasjonspunkt-local.properties_. Hvis filen ikke finnes må du opprette den. Den skal ligge i mappen man starter Integrasjonspunktet fra.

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

* A1. **msh.endpointURL**= = _det du fant ut på punkt A1_
* A2. **msh.userName**= _det du fant ut på punkt A2_
* A3. **msh.password**= _det du fant ut på punkt A3_

## Dersom du ønsker overvåking
For at integrasjonspunktet skal kunne overvåkes må følgende parametre også settes i _integrasjonspunkt-local.properties_

1. spring.boot.admin.url = _url til monitoreringsappen_
2. spring.boot.admin.client.name = _navn i monitoreringsappen_
3. spring.boot.admin.autoDeregistration = _angir om appen skal kunne melde seg ut automatisk_
4. spring.boot.admin.client.serviceUrl = _må være samme som **server.port**_