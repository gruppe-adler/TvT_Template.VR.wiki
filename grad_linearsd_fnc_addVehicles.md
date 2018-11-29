Fügt einem [[Linear-Sectordefense]] Sektor Fahrzeuge hinzu. Funktion wird über 3den Editor in das Init-Feld einer GameLogic geschrieben, die mit dem Trigger des Sektors synchronisiert ist. GameLogic wird mit den Fahrzeugen synchronisiert.

Die hier hinterlegten Fahrzeuge werden bei Missionsstart gespeichert und entfernt. Bei Rundenbeginn spawnen die Fahrzeuge in den Sektoren des Angreifers. Fahrzeuginhalt und Texturen werden ebenfalls gespeichert. Ammo, Health und Hiddenselections werden nicht übernommen.

Diese Funktion ist optional.

GameLogic:  
Systems (F5) >> Logic Entities >> Objects >> Game Logic

## Syntax
```sqf
[gameLogic,side] call grad_linearsd_fnc_addVehicles;
```

## Parameter

Parameter | Erklärung
----------|-----------------------------------------------------------------------------------------------------------------------------------------------
gameLogic | object - Die oben genannte Gamelogic.
side      | side - Seite, zu der diese Fahrzeuge gehören. Wenn Blufor angreift, werden z.b. nur die Fahrzeuge gespawnt, die hier mit WEST angelegt wurden.


## Beispiel

```sqf
[this,WEST] call grad_linearsd_fnc_addVehicles;
```

[![](https://i.imgur.com/FGYYDXL.png)](https://i.imgur.com/FGYYDXL.png)
