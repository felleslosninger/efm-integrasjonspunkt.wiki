**(Work in progress!) **

Virksomheter som skal delta i meldingsutveksling må ha installert eget integrasjonspunkt. DIFI kan tilby flere alternative modeller for drift av integrasjonspunktet, og hver virksomhet kan selv velge hva som passer best den lokale driftsorganisasjonen. 

DIFI må vurdere om alle modeller skal tilbys deltagende virksomheter.  

# Kun Java 

Med denne modellen driftes integrasjonspunktet som en Javaapplikasjon som kun krever Java installert. Virksomheten laster ned og starter "Deploy Manager", en komponent skrevet av DIFI. Denne vil igjen sørge for å laste ned og kjøre siste, eller manuelt satt versjon av integrasjonspunktet.

Fordeler

* Minimal jobb for organisasjonen sin driftsavdeling under installasjon
* Færre komponenter gir færre feilkilder
 
Ulemper

* DIFI har ikke kontroll over miljøet rundt integrasjonspunktet. Egenskaper som Javaversjon, versjon og type av operativsystem, hvor mye minne Javaprosessen får tildelt og strategi andre Java VM parametere blir overlatt til organisasjonens driftsavdeling. Dette kan føre til ikke optimal drift.    
* Det er en manuell prosess å oppdatere deployment manager 

# Docker 

Hvis virksomheten allerede benytter Docker, eller foretrekker en containermodell for drift av integrasjonspunktet kan DIFI levere et Docker Image for integrasjonspunktet via docker hub (https://hub.docker.com/) 

Fordeler

* Deployment manager kan oppgraderes ved å installere nytt docker image
* DIFI har kontroll på miljøet rundt integrasjonspunktet. Egenskaper som Javaversjon, versjon og type av operativsystem, hvor mye minne Javaprosessen får tildelt og andre Java VM parametere blir bestemmes av DIFI.  

Ulemper

* Per 11. August 2015 er ikke Docker like godt støttet i Windows som på Javaplattform. 
* Organisasjonen må ha kunnskap om drift av Docker

# Drift i Java Enterprise Edition container

Hvis virksomheten allerede har et etablert et Java Enterprise Edition basert driftsmiljø (Webshphere, Weblogic, JBoss, Tomcat osv) kan integrasjonspunktet installeres som en WAR fil i dette miljøet. Den lokale driftsorganisasjonen er da ansvarlig for å oppgradere integrasjonspunktet.

Fordeler

* Store organisasjoner som har programvare og rutiner for overvåking og varsling vil kunne drifte integrasjonspunkt i eksisterende infrastruktur. Slike organisasjoner kan være negative til å drifte en applikasjon utenfor.  

Ulemper

* I et slik scenario har man ingen deployment manager installert. Man mister konseptet "evergreen" og continous delivery