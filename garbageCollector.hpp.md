In *USER\garbageCollector.hpp* werden die Einstellungen für den automatische Müllsammeldienst festgelegt, der Leichen und Wracks vom Spielfeld löscht.


## Corpse Manager
Räumt Leichen auf. Alle Zeitwerte in Sekunden.

Einstellung          | Effekt
---------------------|----------------------------------------------------------------------------------
corpseManagerMode    | 0/1 - Schaltet Leichenlöscher ein/aus
corpseLimit          | Number - Schwellenwert an Leichen, ab dem die corpseRemovalMinTime benutzt wird
corpseRemovalMinTime | Number - Mindestdauer bevor eine Leiche automatisch gelöscht werden kann
corpseRemovalMaxTime | Number - Maximaldauer nach der eine Leiche automatisch gelöscht wird


## Wreck Manager
Räumt Wracks auf. Alle Zeitwerte in Sekunden.

Einstellung         | Effekt
--------------------|------------------------------------------------------------------------------
wreckManagerMode    | 0/1 - Schaltet Wracklöscher ein/aus
wreckLimit          | Number - Schwellenwert an Wracks, ab dem die wreckRemovalMinTime benutzt wird
wreckRemovalMinTime | Number - Mindestdauer bevor ein Wrack automatisch gelöscht werden kann
wreckRemovalMaxTime | Number - Maximaldauer nach der ein Wrack automatisch gelöscht wird
