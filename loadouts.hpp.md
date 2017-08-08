In *USER\loadouts.hpp* werden die Loadouts für die Vanilla Faktionen (NATO,CSAT,AAF) festgelegt. Die Loadouts werden sowohl auf Spieler, als auch auf KI angewandt, die Einheiten dieser Faktionen benutzen. Alle verfügbaren Loadouts sind [hier](https://github.com/gruppe-adler/grad-factions-tvt#available-loadouts) nachzulesen.

## Einstellungen

Einstellung       | Effekt
------------------|-----------------------------------------------
loadoutFactionBlu | String - Legt Loadouts für NATO Einheiten fest
loadoutFactionOpf | String - Legt Loadouts für CSAT Einheiten fest
loadoutFactionInd | String - Legt Loadouts für AAF Einheiten fest

### Beispiel
NATO Einheiten erhalten US OCP Loadouts, CSAT Einheiten sind irrelevant/unverändert, AAF Einheiten bekommen Bundeswehr Flecktarn Loadouts.

```sqf
loadoutFactionBlu = "us_army";
loadoutFactionOpf = "";
loadoutFactionInd = "ger_heer_w";
```

## Zusatzoptionen
Die darauf folgenden Einträge legen für die oben ausgewählte Partei zusätzliche Loadoutoptionen fest. Sie sind standardmäßig auskommentiert und damit ausgeschaltet. Um eine Option zu benutzen, müssen wir also die beiden Rückstriche entfernen.

### Beispiel
Ich möchte in meiner Mission Nightvision und Schalldämpfer benutzen. Ich ändere also

```sqf
//#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
//#define SUPPRESSORS
```

zu

```sqf
#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
#define SUPPRESSORS
```
