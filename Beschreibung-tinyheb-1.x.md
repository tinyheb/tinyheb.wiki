In diesem Kapitel werden die wesentlichen Funktionalitäten sowie deren technische Umsetzung beschrieben.

# Historie

Es sollte an dieser Stelle ein kurzer historischer Abriss nicht fehlen. 

Aus der Motivation heraus, die erforderlichen Abrechnungen von freiberuflichen Hebammen nicht mehr ausschließlich in Papierform durchzuführen, sondern diese Aufgaben über ein entsprechendes Software Programm abzuwickeln, ist das heutige Software Produkt tinyheb von Thomas Baum entstanden. Als dann auch noch der elektronische Datenaustausch mit den Krankenkassen über entsprechende Datenannahmestellen im Jahre 2006 eingeführt wurde, erhielt die damalige Entwicklung von tinyheb einen weiteren Schub bis zu der heutigen Produktionsreife. Tinyheb sollte eine kostenfreie Alternative zum Verwalten und Übertragen von Abrechnungsleistungen einer Hebamme gegenüber den auf dem Markt befindlichen, kostenpflichtigen Produkten sein. Dabei sind die in tinyheb implementierten Funktionalitäten ausschließlich auf die notwendigen Anforderungen zur Durchführung einer Abrechnung beschränkt (tiny = winzig). Dabei wurde auch ein gewisser Abzug in puncto Installations- und Bedienkomfort bewusst in Kauf genommen, um zumindest die erforderlichen Anforderungen an §302 SGB V mit tinyheb abzudecken.

Für die Umsetzung von tinyheb wurden folgende Technologien verwendet:

* MySQL 5 als Datenbank
* ActiveState PERL 5.xx zur portablen Umsetzung der Verarbeitungslogik und zum Datenaustausch mittels eines WebServers über das Common Gateway Interface (CGI)
* Apache 2.2 WebServer zur Anbindung des graphischen Bedienüberfläche unter Nutzung von HTML und eines WebBrowsers
* OpenSSL als frei erhältliche Verschlüsslungssoftware für die Umsetzung der erforderlichen SSL-Funktionalitäten
* Ghostview zum Darstellen von PostScript- und PDF-Dateien (z.B. generierte Rechnungsvorschau)

# Anforderungen

An dieser Stelle erfolgt eine Auflistung der allgemeinen Anforderungen an eine Abrechnungssoftware für Hebammen, die von tinyheb derzeit erfüllt werden.

## Fachliche Anforderungen

Für die Umsetzung der eletronischen Erfassung und Abwicklung von Abrechnungsleistungen einer Hebamme sind folgende fachlichen Anforderungen zu erfüllen:

* Erfassung von allgemeinen Daten der Hebamme (Angaben der Hebamme)
* Erfassung und Verwaltung von Krankenkassendaten
* Einspielen von öffentlich zur Verfügung gestellten Kostenträgerdateien
* Einspielen von öffentlich zur Verfügung gestellten Schlüssel der Datenannahmestellen
* Administration von einem eigenen Zertifikat (von der Request-Erstellung bis zur Response-Verarbeitung vom Trust Center)
* Erstellen und Einspielen von Datensicherungen
* Erfassung und Verwaltung von Leistungsarten gemäß der Hebammengebührenordnung (Vertrag über die Versorgung mit Hebammenhilfe nach § 134a SGB V) inklusive der Berücksichtigung der zeitlichen Gültigkeit
* Erfassung von Stammdaten einer betreuten Frau (Kundin)
* Erfassung und Verwaltung von Rechnungsposten
* Generieren von Abrechnungen im geforderten EDIFACT Format für den elektronischen Versand
* parametergesteuerte Datensignierung und Datenverschlüsselung von Abrechnungsdaten für die sichere Datenübertragung
* parametergesteuert, automatische Datenannahmestellenermittlung
* Datenübertragung an die Datenannahmestellen per E-Mail
* elektronische Ablage von versendeten Rechnungen
* einfache Verwaltung von Zahlungseingängen, Stornierungen und Mahnungen
* Administration von zusätzlichen Parametern
* Unterstützung der Datenintegrität durch diverse Validierungen und Eingabeprüfungen
* Kostenfreiheit der eingesezten Software Komponenten und Produkte

## Technische Anforderungen

Für die Umsetzung der eletronischen Erfassung und Abwicklung von Abrechnungsleistungen einer Hebamme sind folgende technischen Anforderungen zu erfüllen:

* Portabilität auf unterschiedliche Betriebssystemen
* SQL Datenbank

## Nichtfunktionale Anforderungen

* einfache Wartbarkeit
* allgemein zugänglicher Source Code 

# datentechnischer Aufbau

Die Installation von tinyheb führt derzeit zu folgender Verzeichnisstruktur im CGI-Verzeichnis des WebServers:

* Auf oberster Ebene liegt das Applikationsverzeichnis tinyheb, in dem sich neben der allgemeinen Einstiegsseite auch die eigenentwickelten PERL-Bibliotheken (Dateien mit Endung .pm), einige JavaScript Dateien (Dateien mit Endung .js), das Cascading Style Sheets (Datei mit Endung .css) für die graphische Ausgestaltung der HTML Seiten sowie weitere HTML Seiten befinden.

* Im unterliegenden Verzeichnis **apache2** befindet sich die Datei tinyheb.cnf, die die erforderlichen Parameter für die Apache WebServer Konfiguration in httpd.conf definiert und dort entsprechend manuell eingefügt werden muss, sofern man nicht das tinyheb Setup-Modul verwendet.

* Im unterliegenden Verzeichnis **certs** befinden sich die öffentlichen ITSG Zertifikate gemäß der entsprechenden Zertizierungskette.

* Im unterliegenden Verzeichnis **concept** befindet sich die tinyheb Dokumentation als PDF-Datei.

* Im unterliegenden Verzeichnis **conf** befindet sich allgemeine Konfigrationsdatei tinyheb.conf für die Festlegung der Datenbankzugangsparameter. 
**Hinweis:** Unter Windows funktioniert dies leider nicht, da die Implementierung im Modul Heb.pm nicht Windows-tauglich ist. Bei den meisten Windows Usern wird es trotzdem laufen, weil der zugehörige Datenbankuser wwwrun ohne Passwort angelegt wird. Andernfalls muss bei Windows in der Datei Heb.pm am Ende die entsprechende Parametrisierung angepasst werden, die im Default-Fall verwendet wird.

* Im unterliegenden Verzeichnis **DATA** befinden sich die bereitgestellten SQL-Skripte für die automatisierte Datenbankbefüllung.

* Im unterliegenden Verzeichnis **debian** sowie dessen Unterverzeichnisse befinden sich die Konfigurations- und Installationsdateien für das frei erhältliche Betriebssystem Debian. Ubuntu ist z.B. eine kostenlose Linux-Distribution, die auf Debian basiert. Für Windows User ist dieser Teil uninteressant.

* Im unterliegenden Verzeichnis **edifact** befindet sich die PERL Implementierung für die geforderten EDIFACT Nachrichten und der zugehörigen Verschlüsselungs- und Signierungsfunktionen. Die Datei xauftrag.pl beinhaltet den Dialog zum Versenden von bereitgestellten Rechnungen an die Datenannahmestellen.

* Im unterliegenden Verzeichnis **erfassung** befinden sich die PERL Implementierungen für die unterschiedlichen Erfassungsmasken.

* Im unterliegenden Verzeichnis **rechnung** befinden sich die PERL Implementierungen für die Rechnungsgenerierung, Rechnungsvorschau sowie der Zahlungseingangsverwaltung.

* Im unterliegenden Verzeichnis **tools** befinden sich die PERL Implementierungen für einige Zusatztools von tinyheb. Hierzu gehören z.B auch genreq.pl für die Zertifikatsanfragegenerierung, xkey.pl für die Zertifikats- und Schlüsseleinspielung, kostentraeger.pl für die Einspielung der Kostenträgerdateien, backup.pl für die Datensicherung und Einspielung, Tabellenanlagefunktionen für die unterschiedlichen Datenbanktabellen sowie einige Formulargenerierungen für die Versichertenbestätigung A und C.

* Im unterliegenden Verzeichnis **win32** befinden sich die PERL Implementierungen für die Windows-Installation sowie einige unterscheidliche Apache 2.2 WebServer HTTPD Konfigurationen.
