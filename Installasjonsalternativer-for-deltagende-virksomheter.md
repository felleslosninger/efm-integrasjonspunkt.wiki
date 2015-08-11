Virksomheter som skal delta i meldingsutveksling må ha installert eget integrasjonspunkt. DIFI kan tilby flere alternative modeller for drift av integrasjonspunktet, og hver virksomhet kan selv velge hva som passer best den lokale driftsorganisasjonen. 

TODO: DIFI må vurdere om alle modeller er ønskelig, eller om Virksomheter ikke skal få velge alle. 

# Kun Java 

Med denne modellen driftes integrasjonspunktet som en Javaapplikasjon som kun krever Java installert. Virksomheten laster ned og starter "Deploy Manager", som igjen laster ned og starter siste- eller en spesifikk versjon av integrasjonspunktet. 

# Docker 

Hvis virksomheten allerede benytter Docker, eller foretrekker en containermodell for drift av integrasjonspunktet kan DIFI levere et Docker Image for integrasjonspunktet via docker hub (https://hub.docker.com/) 

# Drift i Java Enterprise Edition container

Hvis virksomheten allerede har et etablert et Java Enterprise Edition basert driftsmiljø (Webshphere, Weblogic, JBoss, Tomcat osv) kan integrasjonspunktet installeres som en WAR fil i dette miljøet. Den lokale driftsorganisasjonen er da ansvarlig for å laste ned og installere oppdateringer.
