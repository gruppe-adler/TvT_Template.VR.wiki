Entfernt einen Player-Killed Eventhandler, der mit [[grad_common_fnc_addPlayerKilledEH]] erstellt wurde.

### Syntax

```sqf
[handle] call grad_common_fnc_removePlayerKilledEH;
```

### Parameter

Parameter | Erklärung
----------|-------------------------------------------------------
handle    | string - Name mit dem der Eventhandler erstellt wurde.

### Beispiel

```sqf
["logPlayerDeath"] call grad_common_fnc_removePlayerKilledEH;
```
