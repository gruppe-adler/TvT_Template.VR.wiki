Fragt alle Punkte einer Seite aufgeteilt nach Kategorien ab. Funktioniert nur auf dem Server. Rückgabe: Array

## Syntax
```sqf
_westPointsCategorized = [side] call grad_points_fnc_getPointsCategorized;
diag_log _westPointsCategorized;    
/* Log: [["Kills",19],["Vehicles destroyed",10],["Other",5]] */
```

## Parameter

Parameter | Erklärung
----------|-------------------------------------------------------------------------------------
side      | side - Die Seite, deren Punktestand abgefragt werden soll.

## Beispiel
```sqf
_points = [WEST] call grad_points_fnc_getPointsCategorized;
```
    
