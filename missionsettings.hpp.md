In *USERSCRIPTS\missionsettings.hpp* sind die allgemeinen Missionseinstellungen definiert.

## Allgemein
Allgemeine Einstellungen der Mission.

Eintrag              | Erklärung
---------------------|-------------------------------------------------------------------------------------------------------------------------------------
canTakeEnemyRadios   | Legt fest ob Spieler feindliche Funkgeräte aufnehmen können. Erlaubt sind alle Funkgeräte, die im Startloadout enthalten sind. (0/1)
canUseMarksmanScopes | Legt fest ob Spieler vergrößernde Visiere auf ihrer Waffe montieren können (siehe [[scopes.hpp]]). (0/1)

**Beispiel:**

```sqf
canTakeEnemyRadios = 0;
canUseMarksmanScopes = 1;
```

## Loadouts
Hier werden Loadouts für die drei Seiten festgelegt. Alle verfügbaren Loadouts sind [hier](https://github.com/gruppe-adler/grad-factions-tvt#grad-factions-tvt) nachzulesen.

Eintrag              | Erklärung
---------------------|-------------------------------------------------------------------------------------------------------------------------------------
loadoutFactionBlu    | Partei, dessen Standardloadout die Bluforspieler bekommen
loadoutFactionOpf    | Partei, dessen Standardloadout die Opforspieler bekommen
loadoutFactionInd    | Partei, dessen Standardloadout die Independentspieler bekommen

**Beispiel:**

```sqf
loadoutFactionBlu = "ger_heer_w";
loadoutFactionOpf = "rus_msv_w";
```

Danach folgen vier zusätzliche Einstellungen, die etwas anders zu benutzen sind.

Eintrag              | Erklärung
---------------------|-------------------------------------------------------------------------------------------------------------------------------------
NIGHTVISION          | Wenn Spieler Nightvision erhalten sollen, Kommentarzeichen (//) entfernen
GUNLIGHTS            | Wenn Spieler Waffenlampen erhalten sollen, Kommentarzeichen (//) entfernen
LASERS               | Wenn Spieler Waffenlaser erhalten sollen, Kommentarzeichen (//) entfernen
SUPPRESSORS          | Wenn Spieler Schalldämpfer erhalten sollen, Kommentarzeichen (//) entfernen

Wenn die Loadouts beispielsweise Nightvision und Schalldämpfer enthalten sollen, entfernen wir bei den beiden Einträgen die Kommentarzeichen.

**Beispiel:**

```sqf
#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
#define SUPPRESSORS
```


***

Weiter geht's mit der respawn.hpp.

[![](http://i.imgur.com/G0ZmvsF.png)](respawn.hpp)
