Setzt die Punkte einer Seite. Gibt zurück ob der Vorgang erfolgreich war (bool).

## Syntax
```sqf
[side,points] call grad_common_fnc_setPoints;
```

## Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand gesetzt werden soll.
points    | number - Punktestand.

## Beispiel
```sqf
_successful = [WEST,40] call grad_common_fnc_setPoints;
```
