### Continous integration for integrasjonspunkt
####Prosessen for release av ny versjon er tilsvarende på iTest og sysTest.
- Jenkins sjekker GitHub for endringer ved jevne mellomrom. Ny versjon av integrasjonspunktet bygges og legges ut på Nexus på serveren.
- Deploy Manager henter ny versjon fra Nexus, laster ned og restarter integrasjonspunktet med den nye versjonen.

####Prosess for release på staging-server
- Aktivering av bygg av ny versjon må aktiveres manuelt, enten via token-basert lenke eller ved å logge på Jenkins og starte bygget manuelt.
- Versjonsnummeret på modulen som bygges, vil uppes automatisk. Build-nummeret økes med èn. Dersom man ønsker å øke major eller minor, må dette gjøres manuelt.
- Når bygget er ferdig, vil det pushes til Nexus på staging-serveren.

Staging-serveren har ikke en egen Deploy Manager, men brukes til eksterne pilotvirksomheter hvor Deploy Manager er installert. Disse vil finne ut at ny versjon av Integrasonspunktet er sluppet, og laste ned og restarte automatisk.

####Prosess for release til produksjon
_Produksjon skal laste ned fra Maven Central. Per skrivende stund er prosjektet i pilotfasen, og har derfor ikke satt opp release mot Maven Central._