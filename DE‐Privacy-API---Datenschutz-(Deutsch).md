## Kontext
Die BookIt Privacy API ordnet die BookIt-Buchungsdaten dem Systemkontext zu, da Buchungen und Konfigurationen nicht Instanz-spezifisch gespeichert werden.

## Gespeicherte Daten
Erfasst und beschrieben werden Buchungsdaten mit den zugewiesenen Personen und Notizen, Checklistenstatus, Änderungsverlauf, Ressourcenzuordnungen sowie Verwaltungsdatensätze, bei denen die Person diese Datensätze geändert hat. Auch die persönliche Sortierpräferenz der Buchungsübersicht wird berücksichtigt. 

## Export
Beim Export werden die mit der Person verknüpften Buchungen und zugehörigen Checklisten-, Verlaufs- und Ressourcendaten sowie von ihr geänderte Buchungsdatensätze ausgegeben. 

## Löschung
Bei einer personenbezogenen Löschung werden von der Person erstellte Buchungen samt abhängigen Daten entfernt; in geteilten Datensätzen werden ihre Nutzerreferenzen anonymisiert. Die Löschung aller Daten im Systemkontext entfernt die Buchungsdaten und anonymisiert Nutzerreferenzen in Verwaltungsdaten. Die Sortierpräferenz wird exportiert und gelöscht; Moodle-Nachrichten sind als genutztes Subsystem angegeben.

Freitext kann allerdings Namen oder andere Angaben enthalten, die nicht über Nutzer-IDs zugeordnet werden können. Solche Erwähnungen lassen sich daher nicht zuverlässig personengenau finden. 
