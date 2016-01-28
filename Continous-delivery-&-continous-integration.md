### Continous integration for integrasjonspunkt
####Prosessen for release av ny versjon er tilsvarende på iTest og sysTest.
- Jenkins sjekker GitHub for endringer ved jevne mellomrom. Ny versjon av integrasjonspunktet bygges og legges ut på Nexus på serveren.
- Deploy Manager henter ny versjon fra Nexus, laster ned og restarter integrasjonspunktet med den nye versjonen.

