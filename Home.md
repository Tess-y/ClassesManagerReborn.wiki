Welcome to the ClassesManagerReborn wiki!

This will serve as a [quick-start guide](https://github.com/Tess-y/ClassesManagerReborn/wiki/Getting-Started) and documentation for the CMR.

Full reference documentation detailing the breakdown of the functionality of the manager can be found [here](https://github.com/Tess-y/ClassesManagerReborn/wiki/Reference-doc).

The following is an graph of [RS-Mind's Astronomer class](https://github.com/RS-Mind/rsclasses/blob/main/Classes/AstronomerClass.cs) to give you an idea of what a complex class might look like.

```mermaid
---
config:
  layout: elk
  elk:
    mergeEdges: true
    nodePlacementStrategy: SIMPLE
---

graph LR
A[Asterommer]
A-->_1([Domain Extension])
A-->_2([Faster Barriers])
A-->_3([Gravity Well])
A-->_4([Sharper Scythes])
A-->BB[\Bigger Barriers/]
A-->TS[\Twin Scythes/]
ST{StarGazer}
G{Guardian}
H{Harvester}
sub@{ shape: sm-circ}
BB-->sub
TS-->sub
ST x--x H
sub-->ST
sub-->G
sub-->H
ST x--x G
H x--x G
ST-->_5([Coupled Comets])
ST-->_6([Icemelt])
ST-->_7([Stardust])
ST-->_8([Stellar Impact])
G-->GSP[\Shield Spikes/]
GSP-->_9([Perfect Guard])
H-->HHS[\Harvest Sickle/]
HHS-->_10([Dark Harvest])
```