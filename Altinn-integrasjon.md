Altinn hovedsaklig to kanaler for å overføre filer til deres formidlingstjeneste: Den ene er via SOAP og den andre er via SFTP. I følge dokumentasjonen til Altinn skal ikke SOAP tjenesten brukes for filer over 200 MB, derfor har vi valgt å kunne benytte SFTP kanalen.

# Krav
For at SFTP kanalen skal fungere må sender og mottaker bruke SSH nøkler. SSH nøkler består av en public key og en private key. Public key lastes opp via Altinns portal og private key brukes av SFTP klienten når man logger seg på. Mer spesifikt så logger man seg inn, går til Profil, velger avanserte innstillinger, laster opp sertifikat og angir brukernavn og passord.

# Beskrivelse av Altinn formidlingstjeneste
Avsender lager en Zip fil med manifest.xml, recipients.xml og selve filene som skal formidles. I integrasjonspunktets tilfelle er det et Standard business dokument som skal formidles. 

## Manifest.xml
Manifest.xml inneholder informasjon som identifiserer avvsender (organisasjonsnummer eller personnummer) samt hvilke filnavn på filer som skal formidles.

## Recipients.xml
Recipients.xml inneholder identifikasjon (organisasjonsnummer eller personnummer) på de som skal motta filene som skal formidles. I integrasjonspunktets tilfelle vil det i denne fasen kun være en mottaker.

## Standard business document
Dette er formatet integrasjonspunktene videreformidler BEST/EDU meldingene på.

# Designvalg
Det er noen designvalg som må tas stilling til og implementeres. 
* SSH nøkkelhåndtering
* Kvitteringer på om melding er levert
* Mottakelse av meldinger

## SSH nøkkelhåndtering
For øyeblikket har vi valgt å la private key ligge på classpath. Filen må hete "test_key". Nøklene genereres ved hjelp av ssh-keygen.

## Kvitteringer
Etter Altinns flyt så skal avsender hente en kvittering med status på meldingen. Dette er da en async process i forhold til selve meldingen. Det kan være nødvendig å hente ut kvittering når Altinn har validert innholdet i pakken i tillegg til en kvittering på at mottaker har lastet ned meldingen. Så en eller annen polling mekanisme er nødvendig med håndtering av ulike statuser.

## Mottakelse av meldinger
Eneste måten for en mottaker å oppdage at det er kommet nye meldinger er å logge seg på SFTP serveren og sjekke om det er noen nye meldinger. Man må ta stilling til hvordan man skal skille på nye og gamle meldinger, med mindre SFTP serveren er "smart" nok til å skjule filer som allerede er lastet ned. I tillegg må man ha en slags polling mekanisme ettersom tjenesten er passiv.

# Aktuelle problemstillinger
* Klarer integrasjonspunktet å håndtere store dokumenter
* Hvordan skal integrasjonspunktet håndtere feilsituasjoner