Dies ist die Dokumentation aus Sicht der Rollen Service-Team, Buchende & Prüfende, Support vor Ort und Beobachtenden.

# Inhaltsverzeichnis
* [Einleitung BookIt](#einleitung)
* [Übersicht zu Anwendung und Rollen](#uebersicht_anwendung)
* [BookIt-Einstellungen für Service-Team](#einstellungen_serviceteam)
* [Kurseinschreibung und Rollenzuweisung](#kurseinschreibung_rollenzuweisung)
* [Übersicht des Kalenders](#uebersicht_kalender)
  * ["Meine Termine" für Buchungsperson und Prüfungsverantwortliche](#my_events)
  * ["Buchungen verwalten" für Support und Service Team](#request_workspace)
* [Prüfungstermine verwalten](#termine_verwalten)
  * [Termine sehen und freie Termine suchen](#termine_sehen_und_freie_termine_suchen)
  * [Termine buchen](#termine_buchen)
  * [Termine ändern](#termine_ändern)
  * [Termine stornieren](#termine_stornieren)
  * [Termine exportieren](#termine_exportieren)

---

<a name="einleitung"></a>
## Einleitung BookIt
* Kurzbeschreibung
* Zielsetzung BookIt
* Zielgruppen

<a name="uebersicht_anwendung"></a>
## Übersicht zu Anwendung und Rollen
## Anwendung

## Rollen
Eine ausführliche Beschreibung der Rollen in BookIt finden Sie in der [Rollendokumentation](https://github.com/melanietreitinger/mod_bookit/wiki/DE%E2%80%90Rollen-(Deutsch)).

| Rolle | Anwendung |
| :--- | :--- |
| Buchende | Prüfungstermine suchen/buchen |
| Prüfende | Termine inhaltlich organisieren |
| Support vor Ort | Vor Ort technisch unterstützen |
| Service-Team | Prüfungen verwalten/organisieren |
| Beobachtende | Externe Einrichtungen oder Raumbuchende |


<a name="einstellungen_serviceteam"></a>
## BookIt-Einstellungen für Service-Team
Ein Administrator schreibt eine Person mit der Rolle „Teacher“ in den Kurs ein, in dem das Plugin BookIt genutzt werden soll und gibt ihr dort die Rolle „Service-Team“.

Personen mit der Rolle „Service-Team“ verfügen über folgende Berechtigungen:
* BookIt-Rollen innerhalb des Kurses zuweisen
* Kalendereinstellungen verwalten
* Veranstaltungseinstellungen verwalten
* Räume hinzufügen und pflegen
* Wochenpläne erstellen
* Institutionen anlegen
* Buchungen verwalten

Nähere Details zu den verschiedenen Einstellungen werden in der Dokumentation für Administrator*innen beschrieben und gelten auch für die Rolle „Service Team“: [BookIt Admin Einstellungen](https://github.com/melanietreitinger/mod_bookit/wiki/DE%E2%80%90Konfiguration-(Deutsch)).

<a name="kurseinschreibung_rollenzuweisung"></a>
## Kurseinschreibung und Rollenzuweisung
Da die Prüfungsbuchungsverwaltung an Hochschulen in der Regel eine größere Anzahl beteiligter Personen umfasst, wird eine manuelle Einschreibung und die zugehörige Rollenzuweisung nur in Einzelfällen praktikabel umsetzbar sein. Daher ist es sinnvoll zu konfigurieren, dass sich die am Buchungsprozess beteiligten Personen selbst in den Kurs mit dem BookIt-Modul einschreiben können. Einschreibemethoden konfigurieren kann standardmäßig nur die Rolle „Trainer/in (editingteacher)“. Mindestens eine Person im Kurs benötigt dafür also die Rolle „Trainer/in (editingtecher)“!

Wir empfehlen für jede BookIt-Rolle eine Selbsteinschreibung mit Rollenzuweisung, die jeweils auf einem unterschiedlichen Einschreibeschlüssel (Enrolment key) basiert. Je nach dem, welche Rolle benötigt wird, muss der entsprechende Einschreibeschlüssel im richtigen Eingabefeld der zugehörigen Selbsteinschreibungsmethode eingegeben werden (siehe Screenshot).

Dokumentieren Sie die Einschreibeoptionen übersichtlich und teilen Sie diese den Zielgruppen mit.

![Screenshot: Selbsteinschreibung mit Rollenzuweisung und unterschiedlichen Einschreibeschlüsseln](#)

> ### :bulb: Empfehlung: Erstellen Sie drei separate Selbsteinschreibemethoden:
> * je eine für die Rollen: "Buchende", "Prüfende" und "Beobachtende",
> * jeweils mit verschiedenen Einschreibeschlüsseln.

<a name="uebersicht_kalender"></a>
## Übersicht des Kalenders
### Kalender
* Ansichten (Woche, Monat...)
* Filter
* Request Booking

[Öffentlicher Link](#)

<a name="my_events"></a>
### "Meine Termine" für Buchungsperson und Prüfungsverantwortliche
Neben dem Hauptreiter „Kalender“ steht ein weiterer Hauptreiter zur Verwaltung eigener Termine zur Verfügung. Die Bezeichnung dieses Hauptreiters ist abhängig von der jeweiligen Nutzendenrolle:
* Buchende und Prüfungsverantwortliche sehen den Reiter„Meine Termine“
* Support vor Ort und Service-Team sehen den Reiter „Buchungen verwalten“

Der jeweilige Reiter umfasst alle Termine, an denen der Nutzende im Rahmen des Prüfungsprozesses selbst beteiligt ist.

<a name="request_workspace"></a>
### "Buchungen verwalten" für Support vor Ort und Service Team
![Screenshot: Reiter „Kalender“ und „Meine Termine“](#)

Mit Auswahl des Reiters „Meine Termine“ öffnet sich der Event-Verwaltungsbereich für Buchungspersonen und Prüfungsverantwortliche. Es stehen zwei Reiter zur Auswahl:
    • Für aktuelle und zukünftige Termine: „Meine Termine“
    • Für vergangene Termine: „History“

![Screenshot: Reiter „Meine Termine“ und „History“ inkl. Such- und Filterbereich](#)

#### Meine Termine
Im Reiter „Meine Termine“ werden aktuelle und zukünftige Termine verwaltet. Termine können mit „Suche“ nach ihrem Titel durchsucht werden. 
Termine können außerdem nach Buchungsstatus, Fakultät, Zeitraum und der Beteiligung gefiltert werden. In der Standard-Filtereinstellung sind die Filter gesetzt auf:
    • Buchungsstatus: Neu, In Bearbeitung, Angenommen
    • Einrichtung: Alle Einrichgungen
    • Semester: Kein Semester
    • Assignment: All

<a name="termine_verwalten"></a>
## Prüfungstermine verwalten
Hier steht der Text...

<a name="termine_suchen"></a>
### Termine sehen und freie Termine suchen
Hier steht der Text...

<a name="termine_buchen"></a>
### Termine buchen
Hier steht der Text...

<a name="termine_ändern"></a>
### Termine ändern
Hier steht der Text...

<a name="termine_stornieren"></a>
### Termine stornieren
Hier steht der Text...

<a name="termine_exportieren"></a>
### Termine exportieren
Hier steht der Text...
