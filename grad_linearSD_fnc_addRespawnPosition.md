Fügt einem [[Linear-Sectordefense]] Sektor eine Respawnposition hinzu. Funktion wird über 3den Editor in das Init-Feld einer GameLogic geschrieben, die mit dem Trigger des Sektors synchronisiert ist. Die Position der GameLogic ist die Respawnposition.

Diese Funktion ist optional. Wird keine Respawnposition hinterlegt, so wird der Mittelpunkt des Sektortriggers verwendet.

GameLogic:  
Systems (F5) >> Logic Entities >> Objects >> Game Logic

## Syntax
```sqf
[gameLogic] call grad_linearSD_fnc_addRespawnPosition;
```

## Parameter

Parameter  | Erklärung
-----------|------------------------------------------------------------------
gameLogic  | object - Die oben genannte Gamelogic.


## Beispiel

```sqf
[this] call grad_linearSD_fnc_addRespawnPosition;
```

[![](https://i.imgur.com/cnrJKoP.png)](https://i.imgur.com/cnrJKoP.png)
