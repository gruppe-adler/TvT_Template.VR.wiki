In *USERSCRIPTS\userInit.sqf* können wir eigene Skripte zum Missionsstart ausführen.

## userInit
Die userInit ist zu behandeln wie jedes andere Skript - es ist also etwas Vorwissen nötig, um hier keine Fehler einzubauen.
Es wird von der *init.sqf* auf Server und allen Clients ausgeführt. Siehe dazu auch [Initialization Order](https://community.bistudio.com/wiki/Initialization_Order).

### Skripte nur auf Server ausführen
```
if (isServer) then {
  execVM "USERSCRIPTS\meinSkript.sqf";
};
```

### Skripte nur auf Spielern ausführen
```
if (hasInterface) then {
  execVM "USERSCRIPTS\meinSkript.sqf";
};
```

***

Als letztes schauen wir uns noch die übrigen Konfigdateien an.

[![](http://i.imgur.com/G0ZmvsF.png)](weitere-Konfigdateien)
