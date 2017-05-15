Fügt einer Seite Punkte hinzu. Gibt neuen Punktestand zurück (Zahl).

## Syntax
```sqf
[side,points,category] call grad_common_fnc_addPoints;
```

## Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, der Punkte hinzugefügt werden soll.
points    | number - Anzahl an Punkten. Negativwert um Punkte zu entfernen.
category  | string (optional) - Die Kategorie, der diese Punkte zugeordnet werden sollen. (Default: "Other").

## Beispiel
```sqf
_newPoints = [EAST,20,"Vehicles destroyed"] call grad_common_fnc_addPoints;
```
