Fügt einem [[Linear-Sectordefense]] Sektor Fahrzeuge oder statische Waffen (z.B. MG auf Tripod) hinzu. Funktion wird über 3den Editor in das Init-Feld einer GameLogic geschrieben, die mit dem Trigger des Sektors synchronisiert ist. GameLogic wird mit den Objekten synchronisiert.

Die hier hinterlegten Fahrzeuge werden bei Missionsstart gespeichert und entfernt. Bei Rundenbeginn spawnen die Fahrzeuge in den Sektoren des Angreifers. Fahrzeuginhalt und Texturen werden ebenfalls gespeichert. Health und Hiddenselections werden nicht übernommen.

Diese Funktion ist optional.

GameLogic:  
Systems (F5) >> Logic Entities >> Objects >> Game Logic

## Syntax
```sqf
[gameLogic,side,mode] call grad_linearsd_fnc_addVehicles;
```

## Parameter

Parameter | Erklärung
----------|------------------------------------------------------------------------------------------------------------------------
gameLogic | object - Die oben genannte Gamelogic.
side      | side - Seite, zu der diese Objekte gehören. `WEST` für Blufor, `EAST` für Opfor.
mode      | string -  Modus in dem diese Objekte gespawnt werden. Kann einen der folgenden Werte haben: "ATTACK", "DEFEND", "BOTH".


## Beispiel
In diesem Beispiel werden Objekte gespeichert, die gespawnt werden, wenn Blufor von diesem Sektor aus angreift.

```sqf
[this,WEST,"ATTACK"] call grad_linearsd_fnc_addVehicles;
```

[![](https://i.imgur.com/FGYYDXL.png)](https://i.imgur.com/FGYYDXL.png)
