## Bakgrunn

Integrasjonspunktet skal håndtere dokumenter av ulik størrelse. Vi antar at dokumenter på flere hundre megabyte ikke er uvanlig i meldingsutvekslingen. Operasjonene som integrasjonspunktet gjør på dokumenter er IO og CPU krevende. Dette kan gjøre det utfordrende å garantere stabil drift ved høy last, kanskje også normalt last, i et driftsmiljø som ikke er kjent for DIFI.

Det er også en forutsetning at integrasjonspunktet skal driftes med minimal innsats og kompetanse fra deltagende virksomhet. 
   
Disse faktorene stiller spesielle krav til integrasjonspunktet sin arkitektur, påvirker tekniske valg og vil påvirke hvordan programkoden utformes. 

Integrasjonspunktet sin oppgave oppsummeres til følgende operasjoner 

* Mottak (fra saksbehandlingsystem)
* Mottak (fra transport)
* Dokumentpakking og kryptografiske operasjoner  
* Transport

