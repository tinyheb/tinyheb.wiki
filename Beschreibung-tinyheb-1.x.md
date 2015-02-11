In diesem Kapitel werden die wesentlichen Funktionalitäten sowie deren technische Umsetzung beschrieben.

# Historie

Es sollte an dieser Stelle ein kurzer historischer Abriss nicht fehlen. 

Aus der Motivation heraus, die erforderlichen Abrechnungen von freiberuflichen Hebammen nicht mehr ausschließlich in Papierform durchzuführen, sondern diese Aufgaben über ein entsprechendes Software Programm abzuwickeln, ist das heutige Software Produkt tinyheb von Thomas Baum entstanden. Als dann auch noch der elektronische Datenaustausch mit den Krankenkassen über entsprechende Datenannahmestellen im Jahre 2006 eingeführt wurde, erhielt die damalige Entwicklung von tinyheb einen weiteren Schub bis zu der heutigen Produktionsreife. Tinyheb sollte eine kostenfreie Alternative zum Verwalten und Übertragen von Abrechnungsleistungen einer Hebamme gegenüber den auf dem Markt befindlichen, kostenpflichtigen Produkten sein. Dabei sind die in tinyheb implementierten Funktionalitäten ausschließlich auf die notwendigen Anforderungen zur Durchführung einer Abrechnung beschränkt (tiny = winzig). Dabei wurde auch ein gewisser Abzug in puncto Installation- und Bedienkomfort bewusst in Kauf genommen, um zumindest die erforderlichen Anforderungen an §302 SGB V mit tinyheb abzudecken.

Für die Umsetzung von tinyheb wurden folgende Technologien verwendet:

* MySQL 5 als Datenbank
* ActiveState PERL 5.xx zur portablen Umsetzung der Verarbeitungslogik und zum Datenaustausch mittels eines WebServers über das Common Gateway Interface (CGI)
* Apache 2.2 WebServer zur Anbindung des graphischen Bedienüberfläche unter Nutzung von HTML und eines WebBrowsers
* OpenSSL als frei erhältliche Verschlüsslungssoftware für die Umsetzung der erforderlichen SSL-Funktionalitäten
* Ghostview zum Darstellen von PostScript- und PDF-Dateien (z.B. generierte Rechnungsvorschau)

# Fachliche Anforderungen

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
* Datenübertragung an die Datenannahmestellen per E-Mail
* eletronische Ablage von versendeten Rechnungen
* einfache Verwaltung von Zahlungseingängen, Stornierungen und Mahnungen
* Administration von zusätzlichen Parametern
* Unterstützung der Datenintegrität durch diverse Validierungen und Eingabeprüfungen
* Kostenfreiheit der eingesezten Software Komponenten und Produkte

# Technische Anforderungen

Für die Umsetzung der eletronischen Erfassung und Abwicklung von Abrechnungsleistungen einer Hebamme sind folgende technischen Anforderungen zu erfüllen:

* Portabilität auf unterschiedliche Betriebssysteme 
