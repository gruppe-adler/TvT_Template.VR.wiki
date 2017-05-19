In *USERSCRIPTS\points.hpp* wird definiert, wer wie viele Punkte für welches Ereignis erhalten soll.

Jedes Ereignis kann dabei zusätzlich noch einmal in den BLUFOR, OPFOR und INDEPENDENT Klassen definiert werden, um den Standardwert zu überschreiben.

Ereignis     | Erklärung
-------------|--------------------------------------------------------------
playerKilled | Löst aus, wenn ein Spieler von einem Gegner getötet wird.
aiKilled     | Löst aus, wenn eine KI Einheit von einem Gegner getötet wird.
civKilled    | Löst aus, wenn ein Zivilist von einer Einheit getötet wird.

## Beispiel
Alle drei Seiten erhalten 3 Punkte pro eliminiertem Spieler und 2 Punkte pro eliminierter KI Einheit. OPFOR und Independent bekommen keine Minuspunkte, wenn sie Zivilisten töten, BLUFOR bekommt 10 Minuspunkte.


```sqf
playerKilled = 3;
aiKilled = 2;
civKilled = 0;

class BLUFOR {
    civKilled = -10;
};

class OPFOR {

};

class INDEPENDENT {

};
```

***

Weiter geht's mit der scopeWeapons.hpp.

[![](http://i.imgur.com/G0ZmvsF.png)](scopeWeapons.hpp)
