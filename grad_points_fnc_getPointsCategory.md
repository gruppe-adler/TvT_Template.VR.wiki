Fragt die Punkte einer Seite aus einer Kategorie ab. Funktioniert nur auf dem Server. Rückgabe: Zahl.

## Syntax
```sqf
[side,category] call grad_points_fnc_getPointsCategory;
```

## Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand aus einer Kategorie abgefragt werden soll.
category  | string - Kategorie, deren Punktestand abgefragt werden soll.

## Beispiel
```sqf
_pointsOther = [WEST,"Other"] call grad_points_fnc_getPointsCategory;
```
