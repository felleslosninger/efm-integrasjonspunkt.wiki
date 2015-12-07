Vi evaluerer ELK stack til overvåking av integrasjonspunkt.

På testserveren har vi klonet prosjektet [docker-elk på mhoel](https://github.com/mhoel/docker-elk) i mappen `/home/miif/docker-elk`

Docker ELK stack startes med `docker-compose` kommandoen:
* `docker-compose -f docker-logstash-forwarder.yml up -d`

Tilsvarende for å stoppe ELK stack:
* `docker-compose -f docker-logstash-forwarder.yml down`

Hvis du ønsker å endre porter kan du gjøre det i docker-logstash-forwarder.yml.

Hvis du ønsker å endre på logstash konfigurasjon er det bare å endre på `~/docker-elk/logstash.conf`

### Oppgradere docker-compose
Dersom du skal oppgradere Docker versjonen må du også oppgradere docker-compose:
Gå inn i `/home/miif/docker-elk.`slett docker-compose i mappa /home/miif/bin/. 

Finn en versjon du ønsker å installere: [Docker compose releases](https://github.com/docker/compose/releases). Bytt ut _{versjon}_ med versjon du ønsker kjør kommandoen: 
    
    `curl -L https://github.com/docker/compose/releases/download/{versjon}/docker-compose-`uname -s`-`uname -m` > /home/miif/bin/docker-compose`
og `chmod a+x /home/miif/bin/docker-compose`.

### Kibana
For å få glede av overvåking bør man sette seg inn i Kibana. Kibana er konfigurert til å kjøre på port 5601.

### Elastic search
Elastic search er databasen hvor alle logger lagres. Denne er tilgjengelig på port 9200.

### Logstash
Logstash er tjenesten som tar i mot logger og "masserer" de før de lagres i Elastic search. Logstash tcp plugin kjører på TCP port 8300. Man peker typisk da en Logback tcp appender mot serveren på denne porten.