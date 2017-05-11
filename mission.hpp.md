In *USERSCRIPTS\mission.hpp* sind die allgemeinen Missionsinfos definiert. Diese Datei ist direkt in der `description.ext` inkludiert - fortgeschrittene Nutzer können hier also eigene Configs einbinden.

Eintrag       | Erklärung
--------------|-------------------------------------------------------------------------------
author        | Der Author der Mission (du und deine Kollaborateure)
onLoadName    | Der Name der Mission. Wird im Ladebildschirm und bei Missionsstart angezeigt.
onLoadMission | Beschreibung der Mission. Wird im Ladebildschirm unter dem Ladebild angezeigt.
loadScreen    | Dateipfad zum Ladebild, das im Ladebildschirm angezeigt wird.

**Beispiel:**

```sqf
author = "Max Mustermann für Gruppe Adler";
onLoadName = "Max TvT Mission";
onLoadMission = "Das hier ist meine erste TvT Mission";
loadScreen = "data\loadpic.paa";
```

***

Weiter geht's mit der missionsettings.hpp.

[![](http://i.imgur.com/G0ZmvsF.png)](missionsettings.hpp)
