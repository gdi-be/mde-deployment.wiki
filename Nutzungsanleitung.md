- [Allgemeines](#allgemeines)
  - [Technische Voraussetzungen für Nutzende](#technische-voraussetzungen-für-nutzende)
  - [Barrierearmut](#barrierearmut)
  - [Rollen](#rollen)
  - [Hilfe & Support](#hilfe--support)
- [Workflow](#workflow)
- [Die Oberfläche und ihre Funktionen](#die-oberfläche-und-ihre-funktionen)
  - [Anmeldung](#anmeldung)
  - [Breadcrumb-Navigation](#breadcrumb-navigation)
  - [Mein Account](#mein-account)
  - [Metadaten Übersicht](#metadaten-übersicht)
    - [Neuerfassung](#neuerfassung)
    - [Filter Eingabe](#filter-eingabe)
    - [Statusfilter](#statusfilter)
  - [Übersicht der Metadatensätze](#übersicht-der-metadatensätze)
- [Das Editier-Formular](#das-editier-formular)
- [Zuweisen](#zuweisen)
- [Glossar](#glossar)

## Allgemeines

## Technische Voraussetzungen für Nutzende

Um den Metadateneditor (MDE) nutzen zu können wird ein moderner Browser benötigt:

- Google Chrome (Version 146 oder höher)
- Mozilla Firefox (Version 148 oder höher)
- Microsoft Edge (Version 145 oder höher)

JavaScript muss aktiviert sein, um die volle Funktionalität des MDE zu gewährleisten. Es wird empfohlen, die neueste Version eines der genannten Browser zu verwenden, um eine optimale Leistung und Sicherheit zu gewährleisten.

### Barrierearmut

Der Metadateneditor wurde mit dem Ziel entwickelt, eine möglichst barrierefreie Nutzung zu ermöglichen. Die Benutzeroberfläche basiert auf den Richtlinien des Material Design Accessibility Frameworks und berücksichtigt dabei zentrale Anforderungen an eine zugängliche Gestaltung.

Folgende Funktionen unterstützen die barrierefreie Nutzung:

**Tastaturnavigation**

- Alle interaktiven Elemente sind über die Tastatur erreichbar und bedienbar
- Die TAB-Reihenfolge der Seite ist logisch aufgebaut
- Der Tastaturfokus wird bei neuen Inhalten automatisch auf diese gelenkt
- Interaktive Steuerelemente wie Drop-down-Menüs sind über die Tastatur fokussierbar
- Der Fokus wird niemals auf einem Element fixiert oder eingefroren

**Unterstützung für Screenreader**

- Alle Schaltflächen und interaktive Elemente verfügen über zugängliche Namen
- Das Fokusmanagement erleichtert die Orientierung für Screenreader-Nutzer
- Semantisch korrekte HTML-Strukturen unterstützen assistive Technologien
- Überschriften werden in fortlaufender Reihenfolge angezeigt und geben der Seite eine logische Struktur
- Formularelemente sind mit beschreibenden Labels verknüpft
- Die Sprachangabe ermöglicht eine korrekte Textausgabe durch Screenreader

**Visuelle Gestaltung**

- Kontrastreiche Gestaltung sorgt für bessere Lesbarkeit
- Bildelemente verfügen über beschreibende alternative Texte
- Die Zoomfunktion ist aktiviert und ermöglicht Nutzern mit eingeschränktem Sehvermögen eine Bildschirmvergrößerung
- Berührungszielbereiche haben eine ausreichende Größe und ausreichend Abstand

Der Metadateneditor wurde sowohl mit automatisierten Tools als auch manuell auf Barrierearmut geprüft. Als Ergebnis kann festgehalten werden, dass der MDE mit der BITV 2.0 (Barrierefreie-Informationstechnik-Verordnung) weitestgehend vereinbar ist. Bei der Weiterentwicklung des Systems findet die BITV 2.0 weiterhin Beachtung.

### Rollen

Folgende Rollen sind im Metadateneditor (MDE) implementiert:

- Datenhaltende Stelle - DHS
- Redakteur
- Qualitätssicherung – QS
- Administrator

Bei der Anmeldung am MDE wird die Rolle automatisch über die Software KeyCloak ermittelt. Der angemeldete Benutzer wird mit den Rechten seiner Rolle ausgestattet und hat somit die auf diese Rolle zugeschnittenen Rechte und Funktionen.

### Hilfe & Support

TODO: Ansprechpartner für Fragen und Support angeben

## Workflow

Grundsätzlich ist der Workflow so konzipiert, dass ein Benutzer mit der Rolle DHS einen Metadatensatz anlegt und die notwendigen Angaben vornimmt. Anschließend übergibt er den Metadatensatz der Rolle Redakteur. Der Redakteur vervollständigt die Angaben und übergibt den Metadatensatz an die Rolle QS, die die Angaben überprüft und mit einer Freigabe zurück an die Rolle Redakteur übergibt. Der Redakteur veröffentlicht abschließend den Metadatensatz.

Folgende Besonderheiten sind implementiert:

- Metadatensätze können auch von der Rolle Redakteur angelegt werden
- Der Rolle Administrator stehen alle Funktionen zur Verfügung

Die folgende Skizze zeigt den gesamten Workflow:

![Workflow](https://github.com/gdi-be/mde-deployment/raw/main/docs/workflow.png "Workflow")

## Die Oberfläche und ihre Funktionen

### Anmeldung

Der Benutzer meldet sich mit seinem Benutzernamen und Passwort am System an.

Nach der Anmeldung wird dem Benutzer eine Begrüßungsseite angezeigt. Über den Link „Zur Metadaten Übersicht “ gelangt der Benutzer zur Übersicht aller Metadaten.

### Die Kopfzeile

Die Kopfzeile ist im MDE immer sichtbar. Sie besteht aus der Breadcrumb-Navigation, dem Titel und dem persönlichen Bereich.

![](https://github.com/gdi-be/mde-deployment/raw/main/docs/header.png)

### Breadcrumb-Navigation

Die Breadcrumb-Navigation ermöglicht dem Benutzer eine direkte Navigation während der Bearbeitung von Metadaten. An erster Stelle wird das Symbol für die Begrüßungsseite angezeigt. An zweiter Stelle folgt der Link zur Übersicht der Metadaten ohne aktive Filter. Hat der Benutzer einen Metadatensatz geöffnet, wird die ID des Datensatzes als Link angezeigt. Aus der Leseansicht eines Datensatzes kann der Benutzer über diesen Link die Editieransicht des Datensatzes öffnen, sofern er über die notwendigen Berechtigungen verfügt.
Am Ende der Breadcrumb-Navigation wird dem Benutzer durch „readonly" signalisiert, wenn er sich in der Leseansicht befindet.

### Mein Account

Oben rechts in der Kopfzeile der Oberfläche wird dem Benutzer über die Schaltfläche „Mein Account“ sein Benutzername, seine Rolle sowie die verbleibende Dauer seiner Sitzung angezeigt. Zudem hat er dort die Möglichkeit, sich vom System abzumelden.

Bei jedem Speichern bzw. bei jeder Änderung der Angaben zu einem Metadatensatz wird seine Session erneuert. Dieser Mechanismus greift nach fünf Minuten Tätigkeit im MDE. Erfolgt keine aktive Tätigkeit durch eine Eingabe innerhalb der gültigen Session von 30 Minuten, wird der Benutzer vom System abgemeldet.

### Metadaten Übersicht

Die obere Zeile der Übersicht der Metadatensätze stellt die folgenden Funktionen zur Verfügung:

### Neuerfassung

Über diesen Button öffnet sich der Dialog zum Erfassen eines neuen Datensatzes.

![](https://github.com/gdi-be/mde-deployment/raw/main/docs/neuerfassung.png)

Zunächst muss der Titel des neu zu erfassenden Metadatensatzes eingegeben werden. Der Benutzer kann einen bereits bestehenden Metadatensatz als Vorlage auswählen. Dafür steht ihm eine Suche nach Metadatensätzen zur Verfügung. Die Suche sucht über bestehende Metadatensätze, und zwar als Teil des Titels, wobei das Vorkommen der Eingabe ohne Berücksichtigung nach Groß- und Kleinschreibung gesucht wird.

Wird ein bestehender Metadatensatz übernommen, so werden ausgewählte Felder bereits aus der Vorlage übernommen. Andere ausgewählte Felder sind zwar nicht direkt in die entsprechenden Felder übernommen worden, können aber über einen entsprechenden Button am rechten Rand der Eingabe aus der Vorlage übernommen werden.

Mit einem Klick auf den Button „Metadaten Anlegen“ öffnet sich das Formular zur Eingabe der Metadaten.

### Filter Eingabe

Über ein Eingabefeld kann die Anzeige der Metadatensätze eingeschränkt werden. Es wird das Vorkommen der Zeichenkette ohne Berücksichtigung von Groß- und Kleinschreibung für den Filter verwendet.

### Statusfilter

Je nach Rolle stehen dem Benutzer vordefinierte Filter zur Verfügung. Aktive Filter werden durch ein Häkchen markiert sowie farblich hervorgehoben. Die vordefinierten Filter variieren je nach Rolle des Benutzers.

Diese sind:

- **zu bearbeiten** – der Filter zeigt lediglich die Metadatensätze an, die dem Benutzer zugewiesen sind.
- **Meine Metadaten** – es werden nur Metadatensätze angezeigt, bei denen der Benutzer im Team ist, d.h. er war bereits bei der Bearbeitung dieser Metadatensätze beteiligt
- **Geprüft** – der Filter zeigt nur Datensätze an, die von der Rolle QS als geprüft markiert wurden
- **jeweilige Rolle** – der Benutzer kann die Datensätze filtern, die seiner Rolle zugewiesen wurden. Dieser Filter steht der Rolle DHS nicht zur Verfügung, da die Zuweisung sich immer auf einen Benutzer bezieht.

Hinweis: Will der Benutzer aus der Einzelansicht eines Metadatensatzes zurück auf die Übersicht der Metadatensätze mit bereits festgelegten Filtern navigieren, kann er dies über den Zurück-Button des Browsers vornehmen. Alle Filter sind zudem in der URL als Parameter vorhanden, so dass er über die Bookmark-Funktion des Browsers Filterkombinationen als Lesezeichen ablegen kann.

### Übersicht der Metadatensätze

Zunächst werden dem Benutzer alle Metadatensätze des Systems angezeigt.

Die Sortierung hängt hierbei von der Rolle und vom Status des Metadatensatzes ab.

- alle Metadatensätze, die der Benutzer in Bearbeitung hat. Hierbei werden die Datensätze mit dem aktuellsten Bearbeitungsdatum priorisiert
- alle Metadatensätze, die der Rolle des Benutzers zugeordnet sind in einer alphabetischen Sortierung über den Titel des Metadatensatzes
- alle weiteren Metadatensätze, alphabetisch sortiert

Die Metadatensätze werden als Kacheln dargestellt, und zeigen die folgenden Angaben und Funktionsbuttons, wobei letztere von der Rolle und dem Status des Datensatzes abhängig sind:

- den Titel
- das Vorschaubild als Link zur Leseansicht
- ein Banner mit dem Datum der letzten Veröffentlichung
- Angaben zum Status des Datensatzes
- Funktionsbuttons

![](https://github.com/gdi-be/mde-deployment/raw/main/docs/kachel.png)

Die Status sind:

| Icon                                                                                                                                              | Funktion                      | Beschreibung                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/zu_bearbeiten.png)                                                                     | zu bearbeiten                 | der Datensatz ist bereits von dem angemeldeten Benutzer in Bearbeitung genommen worden und ist damit für andere Benutzer für eine Bearbeitung gesperrt                               |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/meine_metadaten.png)                                                                   | Meine Metadaten               | der Benutzer hat bereits an diesem Datensatz gearbeitet und ist damit im Team der Bearbeiter. Damit kann der Datensatz ihm direkt zugewiesen werden (siehe Zuweisen von Datensätzen) |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/redaktion.png) <br> ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/qs.png) | Angabe zur zugewiesenen Rolle | die dem Datensatz zur Bearbeitung zugewiesene Rolle wird für die Rollen Redaktion und QS angezeigt                                                                                   |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/geprueft.png)                                                                          | Geprüft                       | der Datensatz wurde durch die Qualitätssicherung geprüft und für die Veröffentlichung freigegeben                                                                                    |

Folgende Funktionen sind über entsprechende Buttons an der Kachel implementiert. Diese variieren je nach Rolle und Berechtigungen des jeweiligen Benutzers.

| Icon                                                                    | Funktion                                           | Beschreibung                                                                                                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/delete.png)  | Löschen                                            | je nach Berechtigung kann der Benutzer einen Datensatz löschen. Es erfolgt zunächst eine Sicherheitsabfrage, die bestätigt werden muss, um den Datensatz endgültig zu löschen.                                                                                                                                                |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/comment.png) | Kommentieren                                       | es öffnet sich der Dialog zum Kommentieren von Datensätzen                                                                                                                                                                                                                                                                    |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/print.png)   | Drucken                                            | öffnet die Leseansicht mit aktivierter Druckfunktion des Browsers                                                                                                                                                                                                                                                             |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/edit.png)    | Bearbeiten                                         | öffnet das Formular zum Editieren des Datensatzes                                                                                                                                                                                                                                                                             |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/takeup.png)  | In Bearbeitung nehmen                              | der Benutzer kann sich je nach Berechtigung den Datensatz zur Bearbeitung zuweisen oder seine Zuweisung entfernen, so dass ein anderer Benutzer den Datensatz in Bearbeitung nehmen kann. Ein Datensatz, den sich ein Benutzer zugewiesen hat (in Bearbeitung genommen hat) ist für andere Benutzer zur Bearbeitung gesperrt. |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/remove.png)  | Die Bearbeitung beenden und die Zuordnung aufheben | Der Benutzer entfernt seine Zuweisung als Bearbeiter. Damit ist der Datensatz der Rolle weiterhin zugewiesen und der Datensatz für andere Benutzer der Rolle bearbeitbar.                                                                                                                                                     |

### Das Editier-Formular

Das Formular zum Editieren der Metadaten besteht aus einer Vielzahl verschiedener Formularelement-Typen. Je nach Art der Eingabe variiert der Typ und ist auf die Eingabe optimiert. Begrenzungen von Texteingaben hinsichtlich ihrer Länge werden am Formularfeld signalisiert.

Pflichtangaben werden mit einem roten Hinweis hervorgehoben.

Rechts neben den Eingabefeldern oder auch links oben an Eingabebereichen werden ggf. weitere Funktionen angeboten:

| Icon                                                                   | Funktion                              | Beschreibung                                                                                                                   |
| ---------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/help.png)   | Hilfe                                 | am rechten Rand des Formulars wird eine ausführliche Hilfe zu den Angaben des Formularfeldes angezeigt                         |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/copy.png)   | Kopieren                              | die Werte können in die Zwischenablage kopiert werden, um sie ggf. in andere Formulare einzufügen                              |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/adopt1.png) | Wert aus Vorlage übernehmen           | als Eingabehilfe können ggf. Werte übernommen werden, z.B. die Kontaktdaten des Benutzers aus den Angaben des AD bzw. KeyCloak |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/adopt2.png) | Werte aus Vorlagedatensatz übernehmen | Es werden Werte aus dem Datensatz, der als Vorlage diente, übernommen                                                          |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/delete.png) | Löschen                               | es können Eingabebereiche entfernt werden, nachdem eine Sicherheitsabfrage bestätigt wurde                                     |

Das Eingabeformular ist in vier Bereiche unterteilt:

1. Basisangaben
2. Einordnung
3. Zeitliche und Räumliche Angaben
4. Weitere Angaben
5. Dienste

Diese werden als „Karteireiter“ unterhalb des Titels angezeigt und können dort direkt angesteuert werden. Unterhalb der Beschriftung des jeweiligen Reiters signalisiert ein blauer Balken, inwieweit die Vollständigkeit der Angaben erreicht ist. Hat der Balken 100 Prozent der notwendigen Angaben erreicht, färbt er sich grün. Ein Überfähren des Balkens mit der Maus zeigt den prozentualen Erfüllungsstand der Pflichtangaben.

Pflichtangaben sind abhängig von zuvor getätigten Angaben. So können je nach INSPIRE Relevanz oder auch Angaben zu Diensten weitere Angaben notwendig sein.

Unterhalb des Formulars werden in einer Fußzeile die folgenden Funktionen angeboten:

| Icon                                                                           | Beschreibung                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/kommentare.png)     | es können Kommentare zum jeweiligen Metadatensatz hinterlegt werden. Der jeweils letzte Datensatz kann wieder gelöscht werden                                                                                      |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/zurueck_weiter.png) | wechselt in den jeweils nächsten oder vorhergehenden Karteireiter                                                                                                                                                  |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/download.png)       | erzeugt einen Export aller ISO-Metadatendokumente und bietet diese in einem Zip-Archiv zum Download an                                                                                                             |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/validieren.png)     | prüft die Eingaben gegen die Testklassen der GDI-Testsuite und gibt die Ergebnisse aus                                                                                                                             |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/zuweisen.png)       | Ermöglicht das Zuweisen des Metadatensatzes einer Rolle oder auch einem bestimmten Benutzer. Im Falle der QS kann hier auch der Metadatensatz als geprüft markiert werden.                                         |
| ![](https://github.com/gdi-be/mde-deployment/raw/main/docs/freigabe.png)       | Ein von der QS als geprüft markierter, vollständig ausgefüllter Metadatensatz kann veröffentlicht werden. Dies bedeutet, dass der Metadatensatz im GeoNetwork opensource als Metadatenkatalog veröffentlicht wird. |

### Zuweisen

Über die entsprechende Schaltfläche kann ein Metadatensatz einer Rolle oder auch einem bestimmten Benutzer der jeweiligen Rolle zugewiesen werden. Die Optionen der Zuweisung sind je nach Rolle unterschiedlich.

- DHS – kann nur einen Metadatensatz allgemein an die Rolle Redakteur übergeben
- Redakteur
  - kann seine Zuordnung entfernen
  - kann nur an einen speziellen Benutzer der Rolle DHS den Metadatensatz übergeben.
  - kann den Metadatensatz an einen speziellen Benutzer der Rolle QS übergeben, falls es bereits Teammitglieder der Rolle QS gibt
  - kann an die Rolle QS übergeben
- QS
  - kann den Metadatensatz an die Rolle Redakteur übergeben
  - kann den Metadatensatz an einen Team-Member der Rolle Redakteur übergeben
  - kann den Status Geprüft setzen
- Administrator – dem Administrator stehen alle Möglichkeiten inklusive der Markierung als geprüft zur Verfügung

## Glossar

- **Actuator** – Spring Boot Monitoring-Tool für Systemüberwachung
- **AD** – Active Directory
- **API** – Application Programming Interface
- **ATOM** – Atomfeed-Protokoll für Daten-Downloads
- **Attribut** – Datenfeldbezeichnung in Geodaten
- **Backend** – Serverseitige Geschäftslogik und Datenverarbeitung
- **BE** – Berlin
- **BITV** – Barrierefreie-Informationstechnik-Verordnung
- **CI/CD** – Continuous Integration/Continuous Delivery (automatisierte Build- und Releaseprozesse)
- **Client** – Webbasierte Benutzeroberfläche (Frontend)
- **Compose** – Werkzeug zur Orchestrierung von Container-Anwendungen
- **CRS** – Coordinate Reference System
- **CSW** – Catalogue Service Web
- **CSW-T** – Catalogue Service Web - Transactional
- **DB** – Datenbank
- **DE** – Deutschland
- **DHS** – Datenhaltende Stelle
- **DNS** – Domain Name System
- **Docker** – Container-Plattform
- **Elasticsearch** – Such- und Analysedienst
- **EN** – English
- **EPSG** – European Petroleum Survey Group Geodesy
- **ETF** – European Testing Framework (Validierungswerkzeug für INSPIRE)
- **FeatureType** – Feature-Typ (Objektklasse in Geodatendiensten)
- **Frontend** – siehe Client
- **GDI** – Geodateninfrastruktur
- **GDI-DE** – Geodateninfrastruktur Deutschland
- **GEMET** – General Multilingual Environmental Thesaurus
- **GHCR** – GitHub Container Registry
- **GIS** – Geographisches Informationssystem
- **GNOS** – GeoNetwork Open Source
- **GUI** – Graphical User Interface (Grafische Benutzeroberfläche)
- **Healthcheck** – Automatisierte Systemüberwachung
- **HTTP** – Hypertext Transfer Protocol
- **HTTPS** – Hypertext Transfer Protocol Secure
- **HVD** – High Value Dataset (Hochwertige Datensätze nach EU-Verordnung)
- **IAM** – Identity and Access Management (Identitäts- und Zugriffsverwaltung)
- **INSPIRE** – Infrastructure for Spatial Information in the European Community
- **ISO** – International Organization for Standardization
- **JSON** – JavaScript Object Notation
- **JSONB** – JSON Binary (binäres JSON-Format in PostgreSQL)
- **Keycloak** – Identity und Access Management Software
- **Keystore** – Speicher für Zertifikate und Schlüssel
- **Layer** – Kartenebene in Geodatendiensten
- **LDAP** – Lightweight Directory Access Protocol
- **LDAPS** – LDAP über SSL/TLS
- **Log4j2** – Java-Logging-Framework
- **Lucene** – Suchindex-Technologie
- **MDE** – Metadateneditor
- **METEOR** – Metadaten- und Themeneditor
- **NGINX** – Web-Server und Reverse Proxy
- **NTP** – Network Time Protocol (Zeitsynchronisation)
- **OGC** – Open Geospatial Consortium
- **Podman** – Container-Plattform
- **PostgreSQL** – Relationale Datenbank
- **QS** – Qualitätssicherung
- **Realm** – Keycloak-Bereich für Benutzerverwaltung
- **REST** – Representational State Transfer
- **Reverse Proxy** – Vermittlungsserver für eingehende Anfragen
- **SLD** – Styled Layer Descriptor
- **Spring Boot** – Java-Framework für Backend-Anwendungen
- **SSL** – Secure Sockets Layer
- **Style** – Darstellungsvorschrift für Kartenebenen
- **SvelteKit** – Framework für Frontend-Anwendungen
- **TLS** – Transport Layer Security
- **UML** – Unified Modeling Language
- **UMTHES** – Umweltthesaurus (Schlagwortkatalog für Umweltthemen)
- **URL** – Uniform Resource Locator
- **UUID** – Universally Unique Identifier
- **WFS** – Web Feature Service
- **WMS** – Web Map Service
- **WMTS** – Web Map Tile Service
- **XML** – Extensible Markup Language
- **XSD** – XML Schema Definition
