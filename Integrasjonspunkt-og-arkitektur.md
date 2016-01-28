## Oversikt

Diagrammet under viser alle deltagende komponenter 

![](https://github.com/difi/meldingsutveksling-mellom-offentlige-virksomheter/blob/master/documetation/models/Images/overview.png?raw=true)
* _ELK-stack er ikke med i grafen_
* _Er monitorering med?_

## Bakgrunn

Vi antar at nødvendig datakraft for integrasjonspunktet vil variere mye fra virksomhet til virksomhet. 
Integrasjonspunktet skal også håndtere dokumenter av ulik størrelse. Vi antar at dokumenter på flere hundre megabyte ikke er uvanlig i meldingsutvekslingen. Operasjonene som integrasjonspunktet gjør på disse dokumentene er IO og CPU krevende. Det er derfor utfordrende å garantere stabil drift i et driftsmiljø som ikke er kjent for DIFI. 

Siden IT Kompetansen er varierende i de deltagende virksomhetene er det også en forutsetning at integrasjonspunktet skal driftes med minimal innsats og kompetanse virksomheten. 
   
Disse faktorene stiller spesielle krav til integrasjonspunktet sin arkitektur, påvirker tekniske valg og vil påvirke hvordan programkoden utformes. 

Integrasjonspunktet har to hovedfunksjoner

* Overlevering fra sak/arkivløsning til transport
* Mottak fra transport og overlevering til sak/arkivløsning

Overlevering fra sak/arkivløsning til skjer synkront i forbindelse med en brukerinteraksjon. Det er derfor viktig at denne operasjonen returnerer med en statuskode så raskt som mulig. Mottak fra transport og overlevering til importmodul i sak/arkivløsning skjer typisk satsvis, og det er derfor ikke kritisk med rask responstid.    

## Overlevering fra sak/arkivløsning til transport

For å oppnå forutsigbar ytelse er det behov for å innføre en kømekanisme i integrasjonspunktet. På den måten vil  Integrasjonspunktet kun legge en melding på kø før den returnerer en statuskode tilbake til sak/arkivløsningen. Forutsigbar ytelse i integrasjonspunktet kan garanteres fordi selve transporten av dokumenter i køen kan serialiseres. Hvis man innfører et persistent dokumentlager får man også feiltoleranse, og integrasjonspunktet kan forsøke å sende en melding helt til den er akseptert av transportmekanismen. 

Implikasjonene av dette arkitekturvalget er at avsender, når statuskode leveres fra integrasjonspunktet kun vet med sikkerhet at at meldingen er korrekt levert til integrasjonspunktet og er lagret på kø. Avsender har ikke kontroll på når meldingen faktisk avleveres til transportmekanismen.        

## Skalerbarhet og kapasitetsplanlegging
 
Siden integrasjonspunktet installeres via Deployment Manager og er en isolert komponent virksomhetens driftsorganisasjons skal behøve å vite minimalt om er det mest naturlig å se på vertikal skalering av integrasjonspunktet. 

Dersom det skulle bli behov for enkelte virksomheter å skalere vertikalt, over flere noder, regner vi med at de selv vil ha kompetanse til å konfigurere lastbalansering, proxyserver osv.

Vi anbefaler å ytelsesteste integrasjonspunktet isolert for å identifisere hva slags maskinvare som er nødvendig for å oppnå tilfredsstillende responstider og ytelse for typisk last. DIFI kan deretter utarbeide en veileder for deltagende virksomheter som gjør det enkelt å velge maskinvare basert på behov. Dokumentstørrelse og frekvens på meldingssendig vil være avgjørende parametre. DIFI kan for eksempel forenkle prosessen for virksomheten ved å definere et ferdig sett konfigurasjoner slik;

|Installasjon|Enget for|CPU|Diskplass|VM Size |
|----|---|---|---|----|
|SMALL|gjennomsnittlig dokumentstørrelse: 20mb, frekvens: opp til 60 meldinger/time|2 kjerner|500mb|512mb|
|MEDIUM|gjennomsnittlig dokumentstørrelse: 40mb, frekvens: opp til 120 meldinger/time|4 kjerner|1000mb|1024mb|
|LARGE| gjennomsnittlig dokumentstørrelse: 900,b, frekvens: opp til 360 meldinger/time|8 kjerner|5000mb|1024mb|
 

 
 
 

 