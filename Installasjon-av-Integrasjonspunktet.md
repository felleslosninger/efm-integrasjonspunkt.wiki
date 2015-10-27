# Dette må du gjøre før du kan bruke Integrasjonspunktet
1. Opprette en bruker til Altinn formidlingstjeneste

## Dette trenger du å finne ut av
1. Url til arkivsystemet
2. Arkivsystem type
3. Organisasjonsnummeret til virksomheten
4. Brukernavn til Altinn formidlingstjeneste
5. Passord til Altinn formidlingstjeneste
6. Java Keystore lokasjon (filen hvor sertifikatene ligger. _F. eks. crt/mykeystore.jks_)
7. Java Keystore passord (passordet for å lese sertifikatene)
8. Java Keystore nøkkelord (brukes for å finne riktig sertifikat i keystore)

## Slik konfigurerer du integrasjonspunktet
Åpne integrasjonspunkt-local.properties. Hvis filen ikke finnes må du opprette den.

Legg inn det du fant ut ovenfor på følgende sett

1. **noarksystem.endpointURL** = _det du fant ut på punkt 1 ovenfor_
2. **noarksystem.type** = _enten **P360** eller **ePhorte**_
3. **orgnumber** = _det du fant ut på punkt 3_
4. **altinn.username** = _det du fant ut på punkt 4_
5. **altinn.password** = _det du fant ut på punkt 5_
6. **keystorelocation** = _det du fant ut på punkt 6_
7. **privatekeypassword** = _det du fant ut på punkt 7_
8. **privatekeyalias** = _det du fant ut på punkt 8_

### Optional
1. server.port = _port til integrasjonspunktet_

## Parametre for sentral monitorering av Integrasjonspunktet
1. spring.boot.admin.url = _url til monitoreringsappen_
2. spring.boot.admin.client.name = _navn i monitoreringsappen_
3. spring.boot.admin.autoDeregistration = _angir om appen skal kunne melde seg ut automatisk_
4. spring.boot.admin.client.serviceUrl = _må være samme som **server.port**_