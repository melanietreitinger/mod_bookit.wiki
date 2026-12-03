<img width="167" height="54" alt="bookit_logo" src="https://github.com/user-attachments/assets/6a8705b1-2386-4162-b33f-128f5d431cc5" />

Dies ist die Dokumentation aus Sicht der Rollen Service-Team, Buchende & Prüfende, Support vor Ort und Beobachtenden.

# Inhaltsverzeichnis
* [Einleitung BookIt](#einleitung)
* [Übersicht zu Anwendung und Rollen](#uebersicht_anwendung)
* [BookIt-Einstellungen für Service-Team](#einstellungen_serviceteam)
* [Kurseinschreibung und Rollenzuweisung](#kurseinschreibung_rollenzuweisung)
* [Übersichten des Kalenders](#uebersicht_kalender)
  * [Kalenderansichten](#kalenderansichten)
  * ["Meine Ereignisse" für Buchungspersonen und Prüfungsverantwortliche](#my_events)
  * ["Anfragen-Arbeitsbereich" für Support vor Ort und Service Team](#request_workspace)
* [Prüfungstermine verwalten](#termine_verwalten)
  * [Termine sehen und freie Termine suchen](#termine_sehen_und_freie_termine_suchen)
  * [Termine buchen](#termine_buchen)
  * [Termine ändern](#termine_ändern)
  * [Termine stornieren](#termine_stornieren)
  * [Termine exportieren](#termine_exportieren)

---

<a name="einleitung"></a>
# Einleitung BookIt

## Hintergrund und Ziel von BookIt
Das Lermanagementsystem Moodle wird an vielen Hochschulen auch als Prüfungssystem für digitale Prüfungen eingesetzt. Prüfungskurse können für Prüfungen in Präsenz mit Aufsicht in PC-Poolräumen aber auch als digitale Fernprüfungen genutzt werden. Für dieses Setting sollen die Arbeitsabläufe für die Organisation von digitalen Prüfungen unmittelbar in Moodle effizient gestaltet werden. 

Auf dem Hochschultreffen 2024 in Leipzig wurde beschlossen, ein Moodle-Plugin für die Buchung und Vorbereitung von digitalen Prüfungen neu aufzubauen. Die in Leipzig gegründete BookIt-Unterstützungsgruppe besteht aus Mitgliedern einer Reihe verschiedener Hochschulen und bündelt die Anforderungen, strukturiert und dokumentiert sie und kümmert sich auch um die Umsetzung der konkreten Entwicklungsarbeit.

Da die Voraussetzungen für digitale Prüfungen und die damit verbundenen Prozesse an Hochschulen im Detail unterschiedlich sind, ist die lokale Anpassbarkeit und die Konfigurierbarkeit in vielen Details des Plugins von großer Bedeutung. Deshalb gibt es eine Aufteilung in Teilmodule. Im Betrieb kann auf nicht benötigte Module zur Reduzierung der Komplexität verzichtet werden. 

Hier geht es um das Haupt-Plugin **Kalender**. Später können weitere Plugin-Teile hinzugeschaltet werden: **Checkliste** und **Ressourcen** (kommen bald), **Kooperationen** (kommt später).

## Zielgruppen
Die Hauptzielgruppe, die den größten Nutzen von diesem Plugin haben wird, sind die Service-Teams, die sich um die Organisation der Termine für Prüfungen kümmern muss. Prüfende, Buchende (z.B. Prüfungsbüros) und die Personen, die den Support vor bei digitalen Präsenzprüfungen leisten, haben durch dieses Plugin ebenfalls eine eindeutige hilfreiche Übersicht über die Termine, die sie betreffen.

<a name="uebersicht_anwendung"></a>
# Übersicht zu Anwendung und Rollen
## Anwendung
Grundsätzlich wird das Plugin in der Regel vom Service-Team eingerichtet und die Prüfungstermine werden durch es verwaltet. Die Rolle "Service-Team" hat für das Plugin weitreichende Administrationsrechte. Im Haupt-Plugin **Kalender** geht es um die Zuweisung von Termine zu Räumen und Rollen.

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
# BookIt-Einstellungen für Service-Team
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
# Kurseinschreibung und Rollenzuweisung
Da die Prüfungsbuchungsverwaltung an Hochschulen in der Regel eine größere Anzahl beteiligter Personen umfasst, wird eine manuelle Einschreibung und die zugehörige Rollenzuweisung nur in Einzelfällen praktikabel umsetzbar sein. Daher ist es sinnvoll zu konfigurieren, dass sich die am Buchungsprozess beteiligten Personen selbst in den Kurs mit dem BookIt-Modul einschreiben können. Einschreibemethoden konfigurieren kann standardmäßig nur die Rolle „Trainer/in (editingteacher)“. Mindestens eine Person im Kurs benötigt dafür also die Rolle „Trainer/in (editingteacher)“!

Wir empfehlen für jede BookIt-Rolle eine Selbsteinschreibung mit Rollenzuweisung, die jeweils auf einem unterschiedlichen Einschreibeschlüssel (Enrolment key) basiert. Je nach dem, welche Rolle benötigt wird, muss der entsprechende Einschreibeschlüssel im richtigen Eingabefeld der zugehörigen Selbsteinschreibungsmethode eingegeben werden (siehe Screenshot).

Dokumentieren Sie die Einschreibeoptionen übersichtlich und teilen Sie diese den Zielgruppen mit.

> ### :bulb: Empfehlung: Erstellen Sie drei separate Selbsteinschreibemethoden:
> * je eine für die Rollen: "Buchende", "Prüfende" und "Beobachtende",
> * jeweils mit verschiedenen Einschreibeschlüsseln.

<img width="100%" height="100%" alt="DE-Selbsteinschreibung mit Rollenzuweisung und unterschiedlichen Einschreibeschlüsseln" src="https://github.com/user-attachments/assets/07132a0b-8ece-4daf-a442-a5f1de05a119" />

(siehe auch Rollendokumentation)



<a name="uebersicht_kalender"></a>
# Übersichten des Kalenders
<a name="kalenderansichten"></a>
## Kalender
* Ansichten (Woche, Monat...)
* Filter
* Request Booking

So könnte eine Wochenansicht des Kalenders aus Sicht der Rolle "Service-Team" aussehen.

Es gibt zwei "Räume": Das Prüfungszentrum und Fernprüfungen.

Die Ansicht kann gefiltert werden nach Räumen, Einrichtungen, Buchungsstatus und natürlich dem Zeitraum.

<img width="100%" height="100%" alt="DE-Service-Team Ansicht Kalender Filter" src="https://github.com/user-attachments/assets/1b4acdc9-e905-4b4a-939c-74aaa0045c3c" />
Neben dem Hauptreiter „Kalender“ steht ein weiterer Hauptreiter zur Verwaltung eigener Termine zur Verfügung. Die Bezeichnung dieses Hauptreiters ist abhängig von der jeweiligen Nutzendenrolle:
* Buchende und Prüfungsverantwortliche sehen den Reiter „Meine Ereignisse“
* Support vor Ort und Service-Team sehen den Reiter „Anfragen-Arbeitsbereich“

Der jeweilige Reiter umfasst alle Termine, an denen der Nutzende im Rahmen des Prüfungsprozesses selbst beteiligt ist.

<a name="my_events"></a>
## "Meine Ereignisse" für Buchungspersonen und Prüfungsverantwortliche

Mit Auswahl des Reiters „Meine Ereignisse“ öffnet sich der Event-Verwaltungsbereich für Buchungspersonen und Prüfungsverantwortliche. Es stehen zwei Reiter zur Auswahl:
* Für aktuelle und zukünftige Termine: „Meine Ereignisse“
* Für vergangene Termine: „Historie“

<img width="100%" height="100%" alt="DE_Buchender_Ansicht_MeineEreignisse" src="https://github.com/user-attachments/assets/1cffd3cb-1067-4763-ac77-f1752ccd8d72" />

### Meine Ereignisse
Im Reiter „Meine Ereignisse“ werden aktuelle und zukünftige Termine verwaltet. Termine können mit „Suche“ nach ihrem Titel durchsucht werden. 

Termine können außerdem nach Buchungsstatus, Fakultät, Zeitraum und der Beteiligung gefiltert werden. In der Standard-Filtereinstellung sind die Filter gesetzt auf:
* Buchungsstatus: Neu, In Bearbeitung, Angenommen
* Fakultät: Alle Fakultäten
* Semester: Kein Semester
* Zuweisung: Alle

Filteranpassungen können über „Filter anwenden“ gespeichert werden. Angepasste Filtereinstellungen werden sessionübergreifend, d.h. dauerhaft gespeichert. Die Standard-Filtereinstellungen können mit dem Button „Filter zurücksetzen“ jederzeit wiederhergestellt werden.
Die durch gesuchte bzw. gefilterte Termine werden numerisch dargestellt und tabellarisch aufgelistet.

<img width="100%" height="100%" alt="DE_Buchender_Ansicht_MeineEreignisse_Tabelle" src="https://github.com/user-attachments/assets/e0782aa9-566d-450b-a346-743ad79dae17" />

Die tabellarische Auflistung besteht aus den Spalten:
* Datum und Uhrzeit (auf- und absteigend sortierbar)
* Titl (Link zum Termin) (alphabetisch auf- und absteigend sortierbar)
* Raum (alphabetisch auf- und absteigend sortierbar)
* Verantwortliche Person (alphabetisch auf- und absteigend sortierbar)
* Meine Rolle (alphabetisch auf- und absteigend sortierbar)
* Buchungsstatus
* Aktionen (Buchung stornieren)

### Export
Für eine externe Kalenderintegration der Termine lässt sich über den Button „Export events“ eine .ics-Datei erzeugen. 

<img width="962" height="834" alt="DE-Service-Team Export Termine" src="https://github.com/user-attachments/assets/742bad52-502d-473f-b649-025be6a63349" />

***

Das Event-Export Fenster zeigt alle eigenen aktuellen, zukünftigen und vergangenen Termine. Diese können über „Suche“ durchsucht werden nach
* Titel
* Raum
* Institut
* Status 

Die Termine können außerdem nach einem definierten Zeitraum gefiltert werden. Die Filter werden hier nicht sessionübergreifend gespeichert.  In der Standardeinstellung ist die aktuelle Woche eingestellt. Über „Zurücksetzen“ kann die Standardeinstellung jederzeit wiederhergestellt werden.

Select/Deselect All ??

Mit dem Button „Export“ wird die .ics-Datei erzeugt und automatisch heruntergeladen. Die .ics-Datei bildet den aktuellen Terminstatus zum Zeitpunkt des Exports ab. Eine automatische Synchronisierung bei Änderung, Löschung etc. findet nicht statt.
Da auch vergangene Termine zum Export gezeigt, durchsucht und gefiltert werden können, ist die Export-Funktion im Reiter "Historie" obsolet und wird nicht angeboten.


### Historie
Im Reiter „Historie“ werden vergangene Termine verwaltet. Termine können nach ihrem Titel durchsucht werden. Termine können außerdem nach Buchungsstatus, Fakultät, Zeitraum und der Beteiligung gefiltert werden. In der Standard-Filtereinstellung sind die Filter gesetzt auf:
* Buchungsstatus: Kein Status ausgewählt
* Fakultät: Alle Fakultäten
* Zuweisung: Alle

Filteranpassungen können über „Filter anwenden“ gespeichert werden. Angepasste Filtereinstellungen werden sessionübergreifend, d.h. dauerhaft gespeichert. Die Standard-Filtereinstellungen können mit dem Button „Filter zurücksetzen“ jederzeit wiederhergestellt werden.
Analog zum Reiter „Meine Ereignisse“ werden gesuchte bzw. gefilterte Termine numerisch dargestellt und tabellarisch aufgelistet.



<a name="request_workspace"></a>
## "Anfragen-Arbeitsbereich" für Support vor Ort und Service Team

<img width="100%" height="100%" alt="DE_ServiceTeam_Ansicht_Anfragenbereich" src="https://github.com/user-attachments/assets/b6b0f762-12a2-41e4-afe1-9867154fc00a" />

Im Reiter „Buchungen verwalten“ werden aktuelle, zukünftige und vergangene Termine verwaltet. Um dem Service-Team und Supportpersonen Handlungsbedarf für Termine zu signalisieren, zeigt der Reiter „Buchungen verwalten“ bereits in der Übersicht die Anzahl in Bearbeitung befindlicher Termine numerisch in gelb und die Anzahl neuer Termine numerisch in grau an.

Mit Auswahl des Reiters „Buchungen verwalten“ öffnet sich der Verwaltungsbereich für Prüfungsbuchungen für Supportpersonen und das Service-Team.  Es stehen fünf Reiter zur Auswahl, je nach Buchungsstatus bzw. Aktualität:
* Für alle Anfragen: „**Alle Anfragen**“
* Für offene Anfrage: „**Offene Anfragen**“
* Für bestätigte Termine: „**Bestätigte Buchungen**“
* Für abgelehnte Termine (durch Service/Support) Termine und gelöschte Termine (durch Buchende/Prüfende): „**Abgelehnt oder storniert**“
* Für vergangene Termine: „**Historie**“

<img width="100%" height="100%" alt="DE_ServiceTeam_Ansicht_Anfragenbereich_Filter" src="https://github.com/user-attachments/assets/97a3c4ee-223d-4950-ae1a-b3f6ae78de0b" />

Die Reiter „Offene Anfragen“ und „Bestätigte Buchungen“ können identisch gefiltert werden: Termine können nach Datum, Buchungsstatus, Fakultät, Semester und Beteiligung gefiltert werden. In der Standard-Filtereinstellung sind die Filter gesetzt auf:
* Buchungsstatus: Kein Status ausgewählt
* Fakultät: Alle Fakultäten
* Semester: Kein Semester
* Zuweisung: Alle

Die Reiter „**Alle Anfragen**“, „**Abgelehnt oder storniert**“ und „**Historie**“ haben zusätzlich Filtermöglichkeiten für den genauen Buchungsstatus. 

![Screenshot: Filterbereich inkl. Buchungs-Status-Filter](#)

Filteranpassungen können über „Filter anwenden“ gespeichert werden. Angepasste Filtereinstellungen werden sessionübergreifend, d.h. dauerhaft gespeichert. Die Standard-Filtereinstellungen können mit dem Button „Filter zurücksetzen“ jederzeit wiederhergestellt werden.

Termine in den Reitern „Offene Anfragen“, „Bestätigte Buchungen“ und „Abgelehnt oder storniert“ können mit „Suche“ nach ihrem Titel, dem Raum, der verantwortlichen Person durchsucht werden. 

Die durch gesuchte bzw. gefilterte Termine werden numerisch dargestellt und tabellarisch aufgelistet.

![Screenshot "Alle Buchungsanfragen": Numerische Anzeige gefundener Termine, Suchfeld und tabellarische Terminübersicht](#)

Die tabellarische Auflistung besteht aus den Spalten:
* ID (auf- und absteigend sortierbar)
* Datum und Uhrzeit (auf- und absteigend sortierbar)
* Titel (alphabetisch auf-und absteigend sortierbar) kann über Link in den Termin geändert werden. Es kann jeder Status ausgewählt werden.
* Raum (alphabetisch auf- und absteigend sortierbar)
* Verantwortliche Person (alphabetisch auf-und absteigend sortierbar)
* Meine Rolle
* Buchungsstatus (nach Dringlichkeit/Handlungsbedarf im jeweiligen Reiter sortiert, inkl. Workflow-Historie) kann über Pfeil zum nächsten Prozessschritt geändert werden. Bei "Bestätigt" kann daher nur noch gecancelt werden.
* Reaktivieren (nur im Reiter "Abgelehnt oder storniert")


## Export
Für eine externe Kalenderintegration der Termine  lässt sich über den Button „Export events“ eine .ics-Datei erzeugen. 
[Screenshot: Export-Events Fenster]
Das Event-Export Fenster zeigt alle aktuellen, zukünftigen und vergangenen Termine, die nicht rejceted (durch Buchende, Prüfende) oder canceled sind (durch Service-Team oder Support). Die Termine können über „Search“ durchsucht werden nach
    • Titel
    • Raum
    • Institut
    • Status 

Die Termine können außerdem nach einem definierten Zeitraum gefiltert werden. Die Filter werden hier nicht sessionübergreifend gespeichert. In der Standardeinstellung ist das aktuelle Jahr eingestellt. Über „Reset range“ kann die Standardeinstellung jederzeit wiederhergestellt werden.

Mit dem Button „Export“ wird die .ics-Datei erzeugt und automatisch heruntergeladen. Die .ics-Datei bildet den aktuellen Terminstatus zum Zeitpunkt des Exports ab. Eine automatische Synchronisierung bei Änderung, Löschung etc. findet nicht statt.





<a name="termine_verwalten"></a>
# Prüfungstermine verwalten
 Grafik Workflow
<img width="1150" height="1512" alt="Workflow_Prüfungsbuchung" src="https://github.com/user-attachments/assets/70e335ce-fd93-4b4a-8a77-6f2c4b2fe895" />



<a name="termine_suchen"></a>
## Termine sehen und freie Termine suchen
_Rollen: Buchende, Prüfende, Service-Team, Support, Beobachtende_

Der Terminkalender zeigt die Raumbelegung je nach Auswahl in einer Monats-, Wochen-, Tages- oder Listenansicht. 

Je nach Rolle werden Termine unterschiedlich dargestellt:

| Rolle | Buchungsstatus: Neu | Buchungsstatus: In Bearbeitung | Buchungsstatus: Bestätigt |
| :--- | :--- | :--- | :--- |
| Buchende | Sieht Termine ausgegraut, eigene Termine mit Details | Sieht Termine ausgegraut,  eigene Termine mit Details | Sieht Termine vollfarbig, eigene mit Details |
| Prüfende | Sieht Termine ausgegraut, eigene Termine mit Details | Sieht Termine ausgegraut,  eigene Termine mit Details | Sieht Termine vollfarbig, eigene mit Details |
| Beobachtende | Sieht Termine ausgegraut | Sieht Termine ausgegraut | Sieht Termine vollfarbig |
| Support vor Ort | Sieht Termine ausgegraut | Sieht Termine ausgegraut, eigene Termine mit Details | Sieht Termine vollfarbig mit Details |
| Service-Team | Sieht Termine ausgegraut mit Details | Sieht Termine ausgegraut mit Details | Sieht Termine vollfarbig  mit Details |




<a name="termine_buchen"></a>
## Termine buchen
Für die Terminbuchung muss das Buchungsformular über den Button „Buchungsanfrage“ oder via Klick in den Kalender geöffnet werden. 

_Buchende_
Die Person, die den Termin in das Buchungsformular einträgt, wird automatisch zur/zum Buchenden.

Zunächst muss eine Raumauswahl getroffen werden. Falls mehr als ein Raum zur Verfügung steht, können die im Raumtitel enthaltenen Details bei der Auswahl unterstützen.

Zusätzlich zur Termindauer wird (wenn konfiguriert) Zusatzzeit als technische Rüstzeit für elektronische Klausuren hinterlegt. 

Übersteigt die  Zahl der Teilnehmenden die Raumkapazität, erscheint eine Fehlermeldung.

Nach dem Absenden des Buchungsformulars wird die Buchungsperson per Email über den Eingang der neuen Buchungsanfrage benachrichtigt.

<img width="761" height="991" alt="Buchungsformular_Bob Booker" src="https://github.com/user-attachments/assets/5a950c10-c5fa-49c4-a87e-62f9a1f3b4a9" />


_Prüfungsverantwortliche_
Die Person, die im Termin als Prüfungsverantwortliche/r hinterlegt wird, erhält automatisch die Rolle "Prüfende" und wird per E-Mail über die neue Buchungsanfrage benachrichtigt.

_Support vor Ort_
Die Person, die im Termin als „Support vor Ort“ hinterlegt wird, erhält ebenfalls eine Benachrichtigung darüber. Sie kann dann Details zum Termin sehen, interne Felder bearbeiten und alternative Support Personen zuweisen.

_Service Team_
Die Rolle Service Team erhält eine E-Mail-Benachrichtigung bei Eingang einer neuen Raumanfrage. Sie kann die internen Felder ergänzen und den Buchungsstatus aktualisieren.



<a name="termine_ändern"></a>
## Termine ändern
Solange einem Termin der Status „Neu“ zugeordnet ist, können Buchende und Prüfende Änderungen an ihren Buchungsanfragen vornehmen. Buchende, Prüfende, Service Team und ggf. Support (wenn bereits eingetragen) werden per E-Mail über Änderungen informiert. Auch wenn der Status des Termins durch das Service Team geändert wird, erhalten die genannten Rollen eine E-Mail-Benachrichtigung.


<a name="termine_stornieren"></a>
## Termine stornieren
Solange einem Termin der Status „Neu“ zugeordnet ist, können Buchende und Prüfende eine Buchungsanfragen stornieren, in dem sie den Status auf „Storniert“ setzen. Buchende, Prüfende, Service Team und ggf. Support vor Ort (wenn bereits eingetragen) werden per E-Mail über Änderungen informiert. Eine spätere Stornierung ist nur dem Service Team möglich, in dem der Status auf „Storniert“ oder „Abgelehnt“ gesetzt wird.


<a name="termine_exportieren"></a>
## Termine exportieren
Die Rollen Buchende, Prüfende, Support und Service Team können in der Kalenderansicht über den Button „Ereignisse exportieren“ eine Filtermaske aufrufen, um eine Exportdatei aus einer Auswahl an Events zu erzeugen. Diese kann als ical-Datei in eigene Kalender importiert werden.

Siehe "[Export](https://github.com/melanietreitinger/mod_bookit/wiki/DE%E2%80%90Anwendung-(Deutsch)#export)"
