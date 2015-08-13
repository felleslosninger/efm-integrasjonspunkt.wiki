Altinn hovedsaklig to kanaler for å overføre filer til deres formidlingstjeneste: Den ene er via SOAP og den andre er via SFTP. I følge dokumentasjonen til Altinn skal ikke SOAP tjenesten brukes for filer over 200 MB, derfor har vi valgt å kunne benytte SFTP kanalen.

# Krav
For at SFTP kanalen skal fungere må sender og mottaker bruke SSH nøkler. SSH nøkler består av en public key og en private key. Public key lastes opp via Altinns portal og private key brukes av SFTP klienten når man logger seg på.

# Designvalg
Det er noen designvalg som må tas og implementeres. 
* SSH nøkkelhåndtering
* Kvitteringer på om melding er levert

## SSH nøkkelhåndtering
For øyeblikket har vi valgt å la private key ligge på classpath. Filen må hete "test_key". Nøklene genereres ved hjelp av ssh-keygen.

## Kvitteringer
Etter Altinns flyt så skal avsender hente en kvittering med status på meldingen. Dette er da en async process i forhold til selve meldingen. For å få bekreftet at meldingen er hentet av mottaker må man hente ut en kvittering etter at mottaker har lastet ned filen. Så en eller annen polling mekanisme er nødvendig.