# Betriebsanleitung MDE (Metadateneditor)

## 1. Zweck und Geltungsbereich

Dieses Dokument beschreibt Installation, Betrieb, Pflege, Sicherung,
Wiederherstellung und Deinstallation des Metadateneditors (MDE) auf Basis der
Projektteile `mde-backend`, `mde-client` und `mde-deployment`.

Der Geltungsbereich umfasst:

- die Testumgebung auf Basis von `docker-compose-test.yml` (inklusive
  bereitgestelltem GeoNetwork Open Source (GNOS) als Container
  `mde-gnos` und Elasticsearch als Container `mde-elasticsearch`)
- die Produktivumgebung auf Basis von `docker-compose-prod.yml` (mit extern
  bereitgestellter GNOS-Instanz und externer PostgreSQL-Instanz)

## 2. Zielgruppe

Die Zielgruppe besteht aus technischem Betriebspersonal mit Kenntnissen in:

- Serveradministration (Linux)
- Podman und Compose-Betrieb
- Keycloak-Administration
- Continuous Integration/Continuous Delivery (CI/CD) und
  Versionsmanagement

## 3. Systembeschreibung

Die detaillierte Systembeschreibung ist separat dokumentiert:

- [Systembeschreibung](https://github.com/gdi-be/mde-deployment/wiki/Systembeschreibung)

### 3.1 Komponenten

Das System besteht aus folgenden Laufzeitkomponenten:

- `mde-nginx`: TLS (Transport Layer Security)-Terminierung und Reverse-Proxy
- `mde-client`: Web-Frontend
- `mde-backend`: REST-API (Application Programming Interface),
  Geschäftslogik, Suchindex-Anbindung,
  Keycloak-Integration
- `mde-keycloak`: Authentifizierung und Rollenverwaltung
- `mde-postgres` (Test): Datenhaltung für `mde` und `keycloak`
- `mde-gnos` und `mde-elasticsearch` (Test): Katalog- und Suchdienste

### 3.2 Kommunikationsbeziehungen

- `https://<HOST>/` leitet auf `mde-client`
- `https://<HOST>/api/` leitet auf `mde-backend`
- `https://<HOST>/auth/` leitet auf `mde-keycloak`
- `https://<HOST>/geonetwork/` ist in der Testumgebung über NGINX auf `mde-gnos`
  geroutet

### 3.3 Konfigurationsquellen

- `mde-deployment/.env` für serverseitige Container-Parameter
- `mde-deployment/.client-env` für Client- und Auth-Parameter
- `mde-deployment/mde-backend/variables.json` für Variablenersetzungen
- `mde-deployment/mde-backend/log4j2.properties` für Backend-Logging
- `mde-deployment/codelists/` für Kodelisten und Hilfeinhalte

## 4. Systemvoraussetzungen

### 4.1 Infrastruktur und Betriebssystem

- Linux-Server mit aktuellem Sicherheitsstand
- x86_64-kompatible Laufzeitumgebung für die verwendeten Container-Images
- Root- oder gleichwertige Administrationsrechte für Netz- und
  Dateisystemkonfiguration
- persistenter Speicher für Daten- und Konfigurationsverzeichnisse
- funktionierende DNS-Auflösung für interne und externe Zielsysteme
- gültige Systemzeit (NTP-Synchronisation)

### 4.2 Software und Werkzeuge

- `git`
- `podman`
- `podman compose`
- `curl` (Betriebsprüfung und Healthchecks)
- `keytool` (bei Zertifikatsimport in Java-Keystores)
- PostgreSQL-Werkzeuge (`pg_dump`, `pg_restore` bzw. `psql`) für Backup/Restore

### 4.3 Netzwerk und Ports

- Eingehend: TCP 80/443 für NGINX
- Intern im Compose-Verbund: 3000 (Client), 8080 (Backend/Keycloak/GNOS), 5432
  (PostgreSQL), 9200 (Elasticsearch, Test)
- In der Produktivumgebung: Erreichbarkeit der externen PostgreSQL- und
  GNOS-Endpunkte

### 4.4 Dateien und Verzeichnisse

Vor dem Start liegen folgende Dateien vollständig vor:

- `.env` (abgeleitet aus `.env.example`)
- `.client-env` (abgeleitet aus `.client-env.example`)
- `mde-backend/variables.json` (abgeleitet aus `variables-example.json`)
- NGINX-Zertifikat und privater Schlüssel gemäß ausgewählter Compose-Datei

Persistente Verzeichnisse sind vorhanden und beschreibbar:

- `mde-backend/lucene`
- `mde-backend/keystore`
- `mde-postgres/postgresql_data` (Test)
- optionale GNOS-/Elasticsearch-Datenverzeichnisse (Test)
- `codelists`

## 5. Installation und Inbetriebnahme

### 5.1 Installationsablauf

1. Das Repository `mde-deployment` liegt auf dem Zielserver im gewünschten Stand
   vor.
2. Die Umgebungsdateien werden aus den Beispielvorlagen abgeleitet und mit
   standortspezifischen Werten gepflegt.
3. Für privilegierte Ports wird auf Hostebene die Konfiguration
   `net.ipv4.ip_unprivileged_port_start=80` gesetzt.
4. Die Inbetriebnahme erfolgt mit der passenden Compose-Datei:
   - Test: `docker-compose-test.yml`
   - Produktion: `docker-compose-prod.yml`
5. Nach dem ersten Start erfolgt ein zweiter Startzyklus, falls
   Initialisierungsabhängigkeiten beim Erstlauf zu verzögerter
   Containerbereitschaft führen.

Beispielkommandos:

```bash
cp .env.example .env
cp .client-env.example .client-env
cp mde-backend/variables-example.json mde-backend/variables.json

podman compose -f docker-compose-test.yml up -d
# optionaler zweiter Startzyklus
podman compose -f docker-compose-test.yml down
podman compose -f docker-compose-test.yml up -d
```

Weiterführende Installationshinweise sind in der Projekt-README dokumentiert:

- [README](https://github.com/gdi-be/mde-deployment/blob/main/README.md)

### 5.2 Keycloak-Basiskonfiguration

Die Betriebsfähigkeit setzt folgende Keycloak-Konfiguration voraus:

- Realm: `metadata-editor`
- Realm-Rollen:
  - `MdeAdministrator`
  - `MdeDataOwner`
  - `MdeEditor`
  - `MdeQualityAssurance`
- Client: `mde`
- Redirect-URI passend zur Zieldomäne (z. B. `https://metadata.de/*`)
- aktivierte Optionen für Client Authentication, Direct Access Grants und
  Service Account Roles
- falls unter Service Account Roles die Rollen `realm-management` bzw.
  `realm-admin` fehlt, erfolgt deren zusätzliche Zuweisung
- Übernahme des Client-Secret in `.env` und `.client-env`

Für AD-Föderation gelten die in `mde-deployment/README.md` beschriebenen
LDAP-/LDAPS-Parameter.

### 5.3 Installationsprüfung

Die Installation gilt als abgeschlossen, wenn:

- alle erwarteten Container im Status `running` sind
- `https://<HOST>/` den Client ausliefert
- `https://${KEYCLOAK_HOST}/api/actuator/health` per `curl` mit gültigem
  Bearer-Token erreichbar ist
- `https://<HOST>/auth/` erreichbar ist
- Anmelde- und Rollenprüfung im Client erfolgreich ist

## 6. Betrieb und Pflege

### 6.1 Regelbetrieb

- Start, Stopp und Neustart erfolgen über die eingesetzte Compose-Datei.
- Konfigurationsänderungen an `.env`, `.client-env`, `variables.json`,
  `log4j2.properties` oder NGINX-Konfiguration werden durch Containerneustart
  wirksam.
- Pflege der Kodelisten erfolgt in `codelists/`; Änderungen sind unmittelbar
  Bestandteil des laufenden Systems nach Neustart der betroffenen Container.

### 6.2 Updates

Updates erfolgen durch `git pull` mit anschließendem Neustart der betroffenen
Container.

Der Updateablauf besteht aus:

1. Aktualisierung des Repository-Standes (`git pull`).
2. Plausibilitätsprüfung geänderter Konfigurationsdateien.
3. Neustart der betroffenen Container.
4. Wiederholung der Installationsprüfung gemäß Abschnitt 5.3.

### 6.3 Importer-Betrieb

Der Importer ist Bestandteil von `mde-backend` und wird als separates JAR
betrieben. Der Lauf benötigt `VARIABLE_FILE` und `CODELISTS_DIR` als gültige
Umgebungsvariablen sowie Zugriff auf die Ziel-Datenbank.

Die Verwendung des Importers ist in der README des Backends beschrieben:

- [README](https://github.com/gdi-be/mde-backend/blob/main/README.md)

### 6.4 Fehlerbehebung

Typische Betriebsstörungen und zugehörige Maßnahmen:

- Bei Berechtigungsproblemen mit gemounteten Volumes erfolgt die Prüfung von
  Besitz- und Zugriffsrechten auf Hostebene. Ergänzend kann die Volume-Option
  `,U` (Komma-U) verwendet werden, um UID/GID-Anpassungen durchzuführen.
- Bei Einsatz selbstsignierter Zertifikate erfolgt der Import des Zertifikats in
  den `cacerts`-Keystore des jeweils betroffenen Containers. Beispiel:

```bash
keytool -import -file /tmp/localhost.crt -alias DEV \
  -keystore /usr/lib/jvm/temurin-21-jdk-amd64/lib/security/cacerts \
  -noprompt -storepass changeit
```

- Fehlt ein gültiges Zertifikat für die Systemdomäne, erfolgt der Import im
  Container `mde-backend`.
- Fehlt ein gültiges Zertifikat für Active Directory, erfolgt der Import im
  Container `mde-keycloak`.
- Fehlt ein gültiges Zertifikat für GNOS, erfolgt der Import im Container
  `mde-backend`.

## 7. Sicherung und Wiederherstellung (Backup & Restore)

### 7.1 Sicherungsumfang

Sicherungsobjekte:

- PostgreSQL-Datenbanken `mde` und `keycloak` (zusätzlich `gnos` in Testsetups
  mit interner GNOS-Datenhaltung)
- `mde-backend/lucene`
- `mde-backend/variables.json`
- `mde-backend/keystore/cacerts`
- `.env`, `.client-env`
- NGINX-Zertifikat, Schlüssel und Konfigurationsdateien
- `codelists/`

### 7.2 Backup-Ablauf

1. Es liegt ein definierter Sicherungszeitpunkt vor (vorzugsweise in einem
   wartungsarmen Zeitfenster).
2. Für PostgreSQL erfolgt ein konsistenter Dump je Datenbank.
3. Konfigurations- und Laufzeitverzeichnisse werden versioniert oder
   dateibasiert gesichert.
4. Das Backup wird mit Zeitstempel abgelegt und auf Lesbarkeit geprüft.

Beispiel (Testumgebung mit lokalem PostgreSQL-Container):

```bash
podman exec -i mde-postgres sh -lc \
  'pg_dump -U "$POSTGRES_USER" -d mde' > backup_mde.sql
podman exec -i mde-postgres sh -lc \
  'pg_dump -U "$POSTGRES_USER" -d keycloak' > backup_keycloak.sql
tar -czf backup_files_$(date +%F).tar.gz \
  backup_mde.sql backup_keycloak.sql \
  mde-backend/lucene mde-backend/variables.json mde-backend/keystore \
  codelists .env .client-env mde-nginx
```

### 7.3 Restore-Ablauf

1. Zielsystem und Zielversion werden festgelegt.
2. Betroffene Container sind gestoppt.
3. Datenbank-Backups werden in die Ziel-Datenbanken eingespielt.
   Die Datenbanken müssen vor dem Restore bereits vorhanden sein;
   der Restore legt keine Datenbanken automatisch an.
4. Dateibasierte Sicherungen werden in die Ursprungsverzeichnisse zurückgeführt.
5. Containerstart erfolgt mit anschließender Funktionsprüfung gemäß Abschnitt
   5.3.

Beispiel (Testumgebung):

```bash
podman compose -f docker-compose-test.yml down
tar -xzf backup_files_YYYY-MM-DD.tar.gz
podman compose -f docker-compose-test.yml up -d mde-postgres
podman exec -i mde-postgres sh -lc \
  'psql -U "$POSTGRES_USER" -d mde' < backup_mde.sql
podman exec -i mde-postgres sh -lc \
  'psql -U "$POSTGRES_USER" -d keycloak' < backup_keycloak.sql
podman compose -f docker-compose-test.yml up -d
```

## 8. Monitoring und Logging

### 8.1 Monitoring-Ablauf

Die Betriebsüberwachung umfasst:

- Containerstatus (`podman ps`)
- Containergesundheit, insbesondere NGINX-Healthcheck
- API-Verfügbarkeit über `https://<HOST>/api/actuator/health`
- Erreichbarkeit von Client, Keycloak und optional GNOS-Endpunkt

Bei Suchproblemen steht ein Reindex über `/search/index/initialize` zur
Verfügung.

### 8.2 Logging-Ablauf

- Primärquelle ist der Container-Logstrom (`podman logs <container>`).
- Backend-Logging wird über `mde-backend/log4j2.properties` gesteuert.
- Das Backend stellt über Actuator eine Laufzeitanpassung von Logleveln bereit.
- Bei Trace-Logging im Backend können CSW-T-Ausgaben im Verzeichnis `/tmp/` des
  Backend-Containers anfallen.

Beispiel für temporäre Loglevel-Anhebung:

```bash
curl -k https://<HOST>/api/actuator/loggers/de.terrestris \
  -X POST \
  --data-raw '{"configuredLevel":"TRACE"}' \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json"
```

## 9. Sicherheitskonzept

### 9.1 Sicherheitsprinzipien

- Zugriff auf das System erfolgt ausschließlich über TLS-gesicherte Endpunkte.
- Authentifizierung und Autorisierung erfolgen zentral über Keycloak und
  Realm-Rollen.
- Secrets und Zugangsdaten liegen ausschließlich in Betriebsdateien, nicht im
  Quelltext.
- Das Rollenmodell folgt dem Minimalprinzip.
- Container werden nach Möglichkeit ohne Root-Rechte betrieben.

### 9.2 Konkrete Handlungsanweisungen und Verbote

- Unzulässig ist die Ablage von `.env`, `.client-env`, Zertifikaten, privaten
  Schlüsseln oder Client-Secrets in öffentlichen Repositories.
- Unzulässig ist der dauerhafte Betrieb mit selbstsignierten Zertifikaten in
  Produktivumgebungen ohne organisatorische Freigabe.
- Unzulässig ist die Freischaltung interner Dienstports (z. B. Datenbankports)
  in öffentliche Netze ohne Netzsegmentierung und Zugriffsschutz.
- Erforderlich ist eine regelmäßige Rotation von Administrationspasswörtern und
  Client-Secrets.
- Erforderlich ist die zeitnahe Einspielung sicherheitsrelevanter Image-Updates.

## 10. Betriebliche Rollen und Verantwortlichkeiten

Die Rollenbeschreibung erfolgt bewusst auf grober Ebene:

- Betriebsverantwortung Infrastruktur: Hostbetrieb, Containerlaufzeit, Netz,
  TLS, Backup-Infrastruktur
- Betriebsverantwortung Identity and Access Management (IAM):
  Keycloak-Realm, Rollenmodell, Föderation, Benutzerlebenszyklus
- Fachadministration MDE: Kodelisten, Variablenmapping, Freigabeprozesse im
  Anwendungskontext
- Anwenderrollen im System: `MdeAdministrator`, `MdeDataOwner`, `MdeEditor`,
  `MdeQualityAssurance`

## 11. Deinstallation

### 11.1 Deinstallationsablauf

1. Es liegt eine bestätigte Stilllegungsentscheidung vor.
2. Finale Datensicherung ist erstellt und geprüft.
3. Die Compose-Umgebung ist gestoppt und Container sind entfernt.
4. Optional erfolgt die Entfernung persistenter Verzeichnisse und lokaler
   Images.
5. Zugangsdaten, Secrets und Zertifikate werden aus dem Zielsystem entfernt oder
   archiviert.

Beispielkommandos:

```bash
podman compose -f docker-compose-prod.yml down --volumes --remove-orphans
podman image rm ghcr.io/gdi-be/mde-backend ghcr.io/gdi-be/mde-client
# optional bei vollständiger Bereinigung:
podman image prune -a
```

Hinweis: `podman image prune -a` kann auch andere ungenutzte Images
außerhalb des MDE-Projekts entfernen.

Die Entfernung persistenter Verzeichnisse erfolgt nur nach bestätigter
Aufbewahrungs- und Löschfreigabe.

## 12. Build- und Releaseprozess (CI/CD)

Für `mde-backend` und `mde-client` gelten:

- Semantic Versioning für Versionsstände
- Semantic Commit Convention für automatisierte Release-Auswertung
- manuell ausgelöste GitHub-Release-Workflows
  - `mde-backend`:
    [Workflow](https://github.com/gdi-be/mde-backend/actions)
  - `mde-client`:
    [Workflow](https://github.com/gdi-be/mde-client/actions)

Der Releaseprozess beinhaltet automatisiert:

- Analyse der Commits zur Versionsbestimmung
- Generierung von Release Notes und Changelog-Aktualisierung
- Veröffentlichung von Releases
  - `mde-backend`:
    [Releases](https://github.com/gdi-be/mde-backend/releases)
  - `mde-client`:
    [Releases](https://github.com/gdi-be/mde-client/releases)
- Erstellung und Veröffentlichung versionierter Container-Images in der
  GitHub Container Registry (GHCR)
  - `mde-client`:
    [GHCR](https://github.com/gdi-be/mde-client/pkgs/container/mde-client)
  - `mde-backend`:
    [GHCR](https://github.com/gdi-be/mde-client/pkgs/container/mde-backend)

Referenzen:

- [Backend](https://github.com/gdi-be/mde-backend/actions)
- [Client](https://github.com/gdi-be/mde-client/actions)
- [semantic-release](https://semantic-release.gitbook.io/)
