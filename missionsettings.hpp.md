In *USER\missionsettings.hpp* sind die allgemeinen Missionseinstellungen definiert.

## Einstellunge

Eintrag            | Erklärung
-------------------|-------------------------------------------------------------------------------------------------------------------------------------
canTakeEnemyRadios | Legt fest ob Spieler feindliche Funkgeräte aufnehmen können. Erlaubt sind alle Funkgeräte, die im Startloadout enthalten sind. (0/1)
canUseScopes       | Legt fest ob Spieler vergrößernde Visiere auf ihrer Waffe montieren können (siehe [[scopeWeapons.hpp]]). (0/1)

**Beispiel:**

```sqf
canTakeEnemyRadios = 0;
canUseMarksmanScopes = 1;
```
