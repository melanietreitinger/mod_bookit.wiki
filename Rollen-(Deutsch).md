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

![Screenshot (TODO)]

Nach der Installation befinden sich die Rollen in der Rollenübersicht von Moodle.

![Screenshot (TODO)]

Die Rollen können nun in den Moodle-Kurs mit der Aktivität „BookIt“ einzelnen Personen zugewiesen werden.

![Screenshot (TODO)]

# Standard-Rechtekonfiguration der BookIt-Rollen
[Übersicht über die Rechte und die Zuweisung dieser zu den Rollen](https://github.com/melanietreitinger/mod_bookit/wiki/Roles-and-capabilities)

In der Regel wird das Modul „BookIt“ nur einmal in einem einzigen Moodle-Kurs genutzt.

> #### :bulb: Empfehlung: 
> Das Recht, eine BookIt-Instanz in einen Kurs hinzuzufügen zu können (_**mod/bookit:addinstance**_) sollte auf (eine) einzelne Personen beschränkt werden.
* Das Recht, eine BookIt-Aktivität zu einem Kurs hinzuzufügen ('mod/bookit:addinstance'), ist per default **keiner** Rolle zugewiesen.
* Für die BookIt-Rolle „Service Team“ sollte das Recht, eine BookIt-Instanz hinzufügen zu können, **auf Kursebene** vergeben werden (“erlauben“).

> #### :white_check_mark: Hinweis: 
> Damit die BookIt-Rollen „Service-Team“, „Buchende (Booking Person)“, „Prüfende (Examiner)“ und „Support vor Ort (Support on Site)“ die jeweiligen Aufgaben der Rolle durchführen können, haben Sie bei der (automatischen) Installation neben den jeweiligen BookIt-Rechten auch folgende Standard-Rechte erhalten. 

Sie können:
* im Buchungsformular Personen, die im Kurs eingeschrieben sind, als Prüfende bzw. als Betreuungsperson zuweisen (moodle/course:enrolreview | moodle/user:viewdetails),
* die E-Mailadressen der im Kurs eingeschriebenen Personen sehen (notwendig für die korrekte Auswahl von Personen) (moodle/site:viewuseridentity) und
* die im Kurs vergebenen Rollen aller eingeschriebenen Personen sehen (moodle/role:assign).

# Wie kommen die Personen mit den BookIt-Rollen in den Buchungskurs?
Da die Prüfungsbuchungsverwaltung an Hochschulen in der Regel eine größere Anzahl beteiligter Personen umfasst, wird eine manuelle Einschreibung und die zugehörige Rollenzuweisung nur in Einzelfällen praktikabel umsetzbar sein. Daher ist es sinnvoll, zu konfigurieren, dass sich die am Buchungsprozess beteiligten Personen selbst in den Kurs mit dem BookIt-Modul einschreiben können. Einschreibemethoden konfigurieren kann standardmäßig nur die Rolle „Trainer/in (editingteacher)“.

Mindestens eine Person im Kurs benötigt dafür also die Rolle „Trainer/in (editingtecher)“!

Dokumentieren Sie die Einschreibeoptionen übersichtlich und teilen Sie diese den Zielgruppen mit.

> #### :bulb: Empfehlung: Erstellen Sie drei separate Selbsteinschreibemethoden:
* je eine für die Rollen: "Buchende", "Prüfende" und "Beobachtende",
* je mit verschiedenen Einschreibeschlüsseln.

# Detaillierte Beschreibung der Rollen
## Service-Team
Die Rolle „Service-Team“ kann (und sollte) im Kontextlevel „System“ zugewiesen werden. Damit erhält sie weitreichende Berechtigungen für die Konfiguration von BookIt im Admin-Bereich.

Sie kann damit die alltagspraktischen administrativen Einstellungen auf Systemebene für das BookIt-Plugin konfigurieren, wie z.B.
* Event-Details, wie optionale Felder, Standard-Rüstzeiten, Anzeigezeiträume für Prüfungstermine etc.,
* Räume und Wochenpläne erstellen und konfigurieren,
* Institutionen anlegen und bearbeiten,
* Mailbenachrichtigungen aktivieren/deaktivieren und anpassen.

