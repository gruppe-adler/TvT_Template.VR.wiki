## grad_common_fnc_addPoints
Fügt einer Seite Punkte hinzu. Gibt neuen Punktestand zurück.

### Syntax
```sqf
[side,points] call grad_common_fnc_addPoints;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, der Punkte hinzugefügt werden soll.
points    | number - Anzahl an Punkten. Negativwert um Punkte zu entfernen.

### Beispiel
```sqf
_newPoints = [EAST,20] call grad_common_fnc_addPoints;
```

## grad_common_fnc_setPoints
Setzt die Punkte einer Seite. Gibt zurück ob der Vorgang erfolgreich war.

### Syntax
```sqf
[side,points] call grad_common_fnc_setPoints;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand gesetzt werden soll.
points    | number - Punktestand.

### Beispiel
```sqf
_successful = [WEST,40] call grad_common_fnc_setPoints;
```

## grad_common_fnc_getPoints
Fragt die Punkte einer Seite ab.

### Syntax
```sqf
[side] call grad_common_fnc_getPoints;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand abgefragt werden soll.

### Beispiel
```sqf
_points = [WEST] call grad_common_fnc_getPoints;
```
