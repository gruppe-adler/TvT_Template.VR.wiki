Die Lineare Sectordefense ist ein Spielmodus, der sich in das TvT_Template integriert.  

Das Spielfeld besteht aus mehreren miteinander verketteten Sektoren, die nacheinander eingenommen werden müssen. Das Spiel teilt sich in mehrere Runden auf. Pro Runde gibt es jeweils einen Angreifer und einen Verteidiger. Der Gewinner einer Runde ist in der folgenden Runde der Angreifer. Nach einer Runde respawnen alle Spieler.

## Allgemeines Setup
Alle typischen TvT_Template Einstellungen greifen weiterhin, mit den folgenden Ausnahmen:
* Punkte-System ist nicht aktiv
* Respawn-System ist nicht aktiv
* Winconditions sind nicht aktiv

Um den Spielmodus zu aktivieren benötigen wir die Funktion [[grad_linearSD_fnc_startLinearSD]].

## Mehr Information
* [[Spielmodus aktivieren|grad_linearSD_fnc_startLinearSD]]
* [[Sektoren erstellen|grad_linearSD_fnc_createSector]]
* [[Respawn Position hinzufügen|grad_linearSD_fnc_addRespawnPosition]]
* [[Fahrzeuge/statische Waffen hinzufügen|grad_linearsd_fnc_addVehicles]]
* [[Statische Objekte hinzufügen|grad_linearSD_fnc_addFortifications]]
* [[Spielzone einschränken|Spielzone-einschraenken]]
* [[Beispielmission|LinearSD-Beispielmission]]
* [Slotliste](https://raw.githubusercontent.com/gruppe-adler/TvT_Template.VR/master/slotlist_lsd.xml)

## Chatcommands
* `#grad-linearSD lastRound` um das Spiel nach der aktuellen Runde zu beenden. Es gewinnt, wer am Ende die meisten Sektoren kontrolliert.

## Spielfeld Beispiel

In diesem Beispiel muss immer einer von zwei parallelen Sektoren erobert werden, um die Runde zu gewinnen.

![](https://i.imgur.com/VlFK7kj.jpg)
