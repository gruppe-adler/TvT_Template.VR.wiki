In *USERSCRIPTS\userCivs.hpp* wird das [grad-civs](https://github.com/gruppe-adler/grad-civs) Modul konfiguriert. grad-civs spawnt automatisch Zivilisten in der Nähe der Spieler.

## Einstellungen
Zunächst werden einige grundsätzliche Einstellungen festgelegt.

Eintrag             | Erklärung
--------------------|-----------------------------------------------------------------------------------
autoInit            | Soll grad-civs verwendet werden? (0/1)
maxCivs             | Maximale Anzahl an Zivilisten, die gleichzeitig existieren können.
spawnDistances      | Minimal- und Maximalabstand zu allen Spielern, in denen Zivilisten spawnen können.
backpackProbability | Wahrscheinlichkeit, dass ein Zivilist einen Rucksack trägt. Zwischen 0 und 1.

# Kleidung
Danach folgen Listen an Kleidungsstücken, mit denen die Zivilisten spawnen können. Es sind bereits drei verschiedene Settings vorkonfiguriert. Um das Setting zu wechseln müssen wir alles in der Kategorie *Mediteran* auskommentieren und dafür die Kommentarzeichen bei dem gewünschten Setting entfernen.

Eintrag   | Erklärung
----------|-------------------------------------------------
clothes   | Alle Uniformen, die die Zivilisten tragen können
headgear  | Helme / Mützen
faces     | Gesichter
goggles   | Brillen / Masken
backpacks | Rucksäcke


***

Als letztes schauen wir uns noch die übrigen Konfigdateien an.

[![](http://i.imgur.com/G0ZmvsF.png)](weitere-Konfigdateien)
