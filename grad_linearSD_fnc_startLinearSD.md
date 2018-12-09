Aktiviert den [[Linear-Sectordefense]] Spielmodus. Funktion muss sowohl auf Clients als auch auf Server ausgeführt werden.

## Syntax
```sqf
[firstActiveSectorID,roundLength,opforDirection,datesAndTimes] call grad_linearSD_fnc_startLinearSD;
```

## Parameter

Parameter                | Erklärung
-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
firstActiveSectorID      | number - Die ID der Sektoren, die zuerst angegriffen werden sollen.
roundLength              | number - Dauer in Sekunden einer Runde.
opforDirection           | number (-1/1) - Angriffsrichtung von Opfor. Beispiel: Blufor besitzt bei Spielstart die Sektoren mit den IDs 0,1 und 2. Opfor besitzt die Sektoren 3,4 und 5. Opfors Angriffsrichtung ist also -1.
datesAndTimes (optional) | array - Daten und Uhrzeiten der Runden. Erster Eintrag entspricht Datum und Uhrzeit der *zweiten* Runde (erste Runde wird über 3den eingestellt). Format [date](https://community.bistudio.com/wiki/date) ([year, month, day, hour, minute]). Wird nur die Uhrzeit angegeben, so wird das aktuelle Datum angenommen.

## Beispiel
Sinnvoll ist diese Funktion in der [[userInit.sqf]].

Um den restlichen Systemen etwas Zeit zur Initialisierung zu geben, führen wir sie zeitverzögert aus ([CBA_fnc_waitAndExecute](https://cbateam.github.io/CBA_A3/docs/files/common/fnc_waitAndExecute-sqf.html)), allerdings nur, wenn der ausführende Spieler nicht JIP ist.  
(`[10,0] select didJIP`)

Die Sektoren mit der ID 2 gehören Opfor. DIe Sektoren mit der ID 3 gehören Blufor. Die ID der ersten Agriffssektoren, und damit die Seite die zuerst angreift, soll zufällig ausgewählt werden.  
(`selectRandom [2,3]`)

Die Rundenlänge beträgt eine halbe Stunde.  
(`1800`)

Im Editor setzen wir das Datum auf den 27.04.2018.  
Runde 2 wird am 28.04.2018 um 03:00 Uhr stattfinden.  
Runde 3 beginnt am 30.04.2018 um 07:20 Uhr.  
Die vierte Runde beginnt am 02.05.2018 um 12:10 Uhr.  
(`_dateAndTimeArray`).

```sqf
[{
    _firstActiveSectorID = selectRandom [2,3];
    _roundLength = 1800;
    _opforDirection = 1;

    _dateAndTimeArray = [
        [28,3,0],
        [30,7,20],
        [5,2,12,10]
    ];

    [_firstActiveSectorID, _roundLength, _opforDirection, _dateAndTimeArray] call grad_linearSD_fnc_startLinearSD;

},[],[10,0] select didJIP] call CBA_fnc_waitAndExecute;
```
