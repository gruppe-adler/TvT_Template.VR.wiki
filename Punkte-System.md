## grad_common_fnc_addPoints
Fügt einer Seite Punkte hinzu. Gibt neuen Punktestand zurück.

### Syntax
```sqf
[side,points,category] call grad_common_fnc_addPoints;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, der Punkte hinzugefügt werden soll.
points    | number - Anzahl an Punkten. Negativwert um Punkte zu entfernen.
category  | string (optional) - Die Kategorie, der diese Punkte zugeordnet werden sollen. (Default: "Other").


### Beispiel
```sqf
_newPoints = [EAST,20,"Vehicles destroyed"] call grad_common_fnc_addPoints;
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

## grad_common_fnc_getPointsCategorized
Fragt alle Punkte einer Seite aufgeteilt nach Kategorien ab. Funktioniert nur auf dem Server.

### Syntax
```sqf
_westPointsCategorized = [side] call grad_common_fnc_getPointsCategorized;
diag_log _westPointsCategorized;    
/* Log: [["Kills",19],["Vehicles destroyed",10],["Other",5]] */
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand abgefragt werden soll.

### Beispiel
```sqf
_points = [WEST] call grad_common_fnc_getPointsCategorized;
```

## grad_common_fnc_getPointsCategory
Fragt die Punkte einer Seite aus einer Kategorie ab. Funktioniert nur auf dem Server.

### Syntax
```sqf
[side,category] call grad_common_fnc_getPointsCategory;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand aus einer Kategorie abgefragt werden soll.
category  | string - Kategorie, deren Punktestand abgefragt werden soll.

### Beispiel
```sqf
_pointsOther = [WEST,"Other"] call grad_common_fnc_getPointsCategory;
```
