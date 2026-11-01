Im BookIt-Installationspaket sind mehrere Rollen enthalten, die zusätzlich zu den Moodle-Standard-Rollen mit installiert werden sollten. Diese zusätzlichen Rollen haben wesentliche Funktionen innerhalb der Plugin-Nutzung.

# Warum zusätzliche Rollen?
Da BookIt speziell für die Organisation von digitalen Prüfungen konzipiert wurde, entsprechen die zusätzlichen Rollen einem typischen Workflow an Hochschulen und diese lassen sich nicht nur mit den Standardrollen in Moodle abbilden.
Ist BookIt installiert, wird es in einem Moodle-Kurs als Aktivität hinzugefügt. Die zusätzlichen Rollen haben nur in diesem Moodle-Kurs für die Aktivität BookIt sinnvolle Berechtigungen, nicht für andere Kontexte (Ausnahme: „Service-Team“ – s.u.).
Alternativ können die für BookIt benötigten Berechtigungen auch zu anderen (Standard-)Rollen hinzugefügt werden.

# Kurzbeschreibung der BookIt-Rollen
**Service-Team (Service Team)** sind Mitarbeitende im E-Assessment-Bereich einer Hochschule, die Prüfungsbuchungen verwalten. Sie verfügen zudem über weitreichende Administrationsrechte für das Plugin BookIt.
**Buchende (Booking Person)** stellen Buchungsanfragen für E-Prüfungen (beispielsweise Prüfende, Prüfungsämter, studentische Mitarbeitende oder wissenschaftliches Personal).
**Prüfende (Examiner)** sind Hochschulangehörige oder mit der Hochschule verbundene Personen, die Studierende prüfen und die fachliche Verantwortung für die Prüfung tragen.
**Support vor Ort (Support on Site)** übernimmt die Betreuung und Unterstützung einer Prüfung direkt am Veranstaltungsort.
**Beobachtende (Observer)** verfügen ausschließlich über Sichtrechte für Prüfungstermine (beispielsweise Raumverwaltung, Prüfungsämter, Dekanate oder Service-Teams anderer Hochschulen).

# Installation der BookIt-Rollen
Die Rollen werden bei der Installation nicht automatisch angelegt. Sie können aber im Administrationsbereich unter „BookIt / Allgemein / Rollen-Presets“ installiert werden.

<img width="100%" height="100%" alt="DE-Rolleninstallation" src="https://github.com/user-attachments/assets/d2fe3313-af49-4451-9d98-53a5ca0c63eb" />

***

Nach der Installation befinden sich die Rollen in der Rollenübersicht von Moodle.

<img width="100%" height="100%" alt="DE-Installierte Rollen" src="https://github.com/user-attachments/assets/c03d69a8-19c4-4cf3-ad7d-1421fd237d03" />

***

Die Rollen können nun in den Moodle-Kurs mit der Aktivität „BookIt“ einzelnen Personen zugewiesen werden.

<img width="100%" height="100%" alt="DE-Rollen im Kurs" src="https://github.com/user-attachments/assets/55773b6d-3126-45c0-afea-cfd293b12808" />


# Standard-Rechtekonfiguration der BookIt-Rollen
[Übersicht über die Rechte und die Zuweisung dieser zu den Rollen](https://github.com/melanietreitinger/mod_bookit/wiki/Roles-and-capabilities)

In der Regel wird das Modul „BookIt“ nur einmal in einem einzigen Moodle-Kurs genutzt. Das Recht, eine BookIt-Aktivität zu einem Kurs hinzuzufügen ('mod/bookit:addinstance'), ist per default **keiner** Rolle zugewiesen.

> ### :bulb: Empfehlung: 
> * ENTWEDER: Das Recht, eine BookIt-Instanz in einen Kurs hinzuzufügen zu können (_**mod/bookit:addinstance**_) sollte auf (eine) einzelne Personen beschränkt oder von der Administration ausgeführt werden.
> * ODER: Für die BookIt-Rolle „Service Team“ sollte das Recht, eine BookIt-Instanz hinzufügen zu können, **auf Kursebene** vergeben werden (“erlauben“).

> ### :point_up: Hinweis: 
> Damit die BookIt-Rollen „Service-Team“, „Buchende (Booking Person)“, „Prüfende (Examiner)“ und „Support vor Ort (Support on Site)“ die jeweiligen Aufgaben der Rolle durchführen können, haben Sie bei der (automatischen) Installation neben den jeweiligen BookIt-Rechten auch folgende Standard-Rechte erhalten. 

Sie können:
* im Buchungsformular Personen, die im Kurs eingeschrieben sind, als Prüfende bzw. als Betreuungsperson zuweisen (moodle/course:enrolreview | moodle/user:viewdetails),
* die E-Mailadressen der im Kurs eingeschriebenen Personen sehen (notwendig für die korrekte Auswahl von Personen) (moodle/site:viewuseridentity) und
* die im Kurs vergebenen Rollen aller eingeschriebenen Personen sehen (moodle/role:assign).

# Wie kommen die Personen mit den BookIt-Rollen in den Buchungskurs?
Da die Prüfungsbuchungsverwaltung an Hochschulen in der Regel eine größere Anzahl beteiligter Personen umfasst, wird eine manuelle Einschreibung und die zugehörige Rollenzuweisung nur in Einzelfällen praktikabel umsetzbar sein. Daher ist es sinnvoll, zu konfigurieren, dass sich die am Buchungsprozess beteiligten Personen selbst in den Kurs mit dem BookIt-Modul einschreiben können. Einschreibemethoden konfigurieren kann standardmäßig nur die Rolle „Trainer/in (editingteacher)“.

Mindestens eine Person im Kurs benötigt dafür also die Rolle „Trainer/in (editingtecher)“!

Dokumentieren Sie die Einschreibeoptionen übersichtlich und teilen Sie diese den Zielgruppen mit.

> ### :bulb: Empfehlung: Erstellen Sie drei separate Selbsteinschreibemethoden - 
* je eine für die Rollen: "Buchende", "Prüfende" und "Beobachtende" und
* je mit verschiedenen Einschreibeschlüsseln.

Beispiel: Mögliche Organisation der Selbsteinschreibungsoptionen im Buchungskurs

<img width="100%" height="100%" alt="DE-Übersicht Einschreibemethoden aus Sicht eines Trainers" src="https://github.com/user-attachments/assets/0d71dc12-69b5-4f55-b1b6-52b36fb1ef7e" />

***

Die Ansicht aus Perspektive der Nutzenden

<img width="100%" height="100%" alt="DE-Einschreibung als Rolle" src="https://github.com/user-attachments/assets/757c73c8-09e6-459d-b9d9-592297ad021b" />


# Detaillierte Beschreibung der Rollen
## Service-Team
Die Rolle „Service-Team“ kann (und sollte) im Kontextlevel „System“ zugewiesen werden. Damit erhält sie weitreichende Berechtigungen für die Konfiguration von BookIt im Admin-Bereich.

### Service-Team auf Systemebene
Sie kann hier die alltagspraktischen administrativen Einstellungen für das BookIt-Plugin konfigurieren, wie z.B.
* Event-Details, wie optionale Felder, Standard-Rüstzeiten, Anzeigezeiträume für Prüfungstermine etc.,
* Räume und Wochenpläne erstellen und konfigurieren,
* Institutionen anlegen und bearbeiten,
* Mailbenachrichtigungen aktivieren/deaktivieren und anpassen.

### Auf Kursebene
Hier kann die Rolle „Service-Team“ 
* in der Teilnehmer/innen-Liste einzelnen Personen BookIt-Rollen zuweisen (jedoch keine Standard- oder andere Rollen der Moodle-Instanz).
* Sie kann nicht die "Rolle wechseln" und kann die Rechte von anderen Rollen im Kurs sehen, aber nicht verändern.
* Sie kann eine BookIt-Instanz im Kurs anlegen und einrichten.

### Auf Pluginebene
Innerhalb des Moduls BookIt hat die Rolle „Service-Team“ alle verwalterischen Rechte. Sie kann
* Events anlegen und grundsätzlich alle Details einsehen und bearbeiten, unabhängig davon, ob sie selbst oder von Buchenden angelegt wurden,
* den Status einer Buchungsanfrage (eines Events) zuweisen oder ändern und in der Event-Übersicht nach dem Status filtern,
* interne (nur dem Service-Team zugängliche) Event-Felder erstellen, einsehen und bearbeiten.

Das Service-Team hat neben der Kalenderübersicht einen weiteren Reiter „Arbeitsbereich für Buchungsanfragen“ zur Verfügung. Hier befindet sich eine Liste aller Buchungsanfragen (Events). Die Liste zeigt alle Events des Kalenders, kann aber in der Ansicht gefiltert werden nach Zeitraum, Buchungsstatus, Einrichtung und Semester. 

Das Serviceteam hat Zugriff auf alle Event-Details (s.o.) und hat Einsicht über den Bearbeitungsverlauf.

## Buchende (Booking Person) und Prüfende (Examiner)
Die beiden Rollen „Buchende (Booking Person)“ und „Prüfende (Examiner)“ sind zwei unterschiedliche Rollen, die mit identischen Rechten ausgestattet sind. Sie erhalten innerhalb eines Buchungsprozesses lediglich die **Aufgabenzuordnung** als „_Verantwortliche Person für diese Prüfung_“ oder als „`Prüfende Person`“.

Die Rollen „Buchende (Booking Person)“ und „Prüfende (Examiner)“ können Buchungsanfragen stellen.

_Im Buchungsformular_ werden „Buchende (Booking Person)“ automatisch als „Verantwortliche Person für diese Prüfung“ eingetragen. Sie können diese Funktion auch einer andere Person (im Kurs) zuweisen, wobei sie selbst von dieser Funktion entfernt werden (es kann nur eine Person als verantwortlich eingetragen werden). Sie können eine oder mehrere „Weitere Prüfende dieser Prüfung“ zuweisen sowie die Textfelder „Nachteilsausgleich“ und „Anmerkungen“ benutzen. 

„Buchende (Booking Person)“ und „Prüfende (Examiner)“ sehen ihre eigenen Buchungsanfragen in jedem Status. Sie können ihre eigene Buchungsanfrage in jedem Status stornieren sowie Änderungen im Textfeld „Anmerkungen“ vornehmen. Ist eine Buchungsanfrage noch im Status „Neu“, können alle Personen, die mit der Funktion „Verantwortliche Person für diese Prüfung“ oder „Weitere Prüfende dieser Prüfung“ alle Details des Events bearbeiten. Wird der Status vom „Service-Team“ auf „In Bearbeitung“ oder „Bestätigt“ gesetzt, können sie keine Änderungen mehr an den Buchungsdetails vornehmen (außer stornieren und Anmerkungen aktualisieren).

_Fremde Buchungsanfragen_ sehen „Buchende (Booking Person)“ erst, wenn deren Status auf „Bestätigt“ gesetzt wurde. Fremde bestätigte Buchungsanfragen sehen sie ohne Details und Funktionen als reservierten Termin.

„Buchende (Booking Person)“ und „Prüfende (Examiner)“ haben neben der Kalenderansicht einen Reiter „Meine gebuchten Events“. Sie können die Liste der dort angezeigten Events filtern nach _Buchungsstatus_, `Einrichtungen`, _Semester_ und `Eigene Termine`. Zudem haben Sie die Option, sich vergangene Termine anzeigen zu lassen.

## Support vor Ort (Support on Site)
Die Rolle „Support vor Ort (Support on Site)“ kann keine Buchungsanfragen stellen. Sie wird vom „Service-Team“ in einem gebuchten Termin für die Funktion „Betreungsperson vor Ort“ zugewiesen.

Die Rolle „Support vor Ort (Support on Site)“ kann die ihr zugewiesenen Event-Details nicht bearbeiten, aber sie kann die vergebene Zuweisung löschen (also abweisen) und weitere Personen für die Funktion „Support vor Ort“ eintragen (Auswahl aus den Teilnehmern im Kurs mit den Rollen „Service-Team“ und „Support vor Ort“). Außerdem kann sie das Anmerkungen-Feld nutzen, das für alle am Event beteiligten Personen zugänglich ist. Zudem kann die Rolle „Support vor Ort (Support on Site)“ ein zusätzliches Feld für interne Anmerkungen nutzen (sichtbar nur für die Rollen „Support vor Ort (Support on Site)“, wenn sie dem Event zugewiesen wurde, und für das „Service-Team“). Sobald man sich selbst ausgetragen hat, kann man keine Details mehr sehen und auch keine anderen Personen für die Funktion zuweisen.

## Beobachtende (Observer)
Die Rolle „Beobachtende (Observer)“ sieht alle Termine und kann die Kalenderansicht nach Einrichtungen und Räumen filtern. Sie sieht keine Termindetails und kann keine Termine exportieren.