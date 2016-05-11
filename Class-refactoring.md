The aim is to match class definition with [PyPSA](https://github.com/FRESNA/PyPSA) to enable smooth linking with power flow analysis (PFA) and with [oemof.powerflow](https://github.com/openego/oemof.powerflow). Furthermore, the question how the whole project is related to _oemof_ has to be addressed.

## Class relations

| Component | Dingo (current) | PyPSA | TODOs/Questions |
| --- | --- | --- | --- |
| Line | Adjacency of LVStations **and** BranchDingo (holds properties) | pypsa.components.Line | (a) Adjacency representation compatible with PyPSA? (b) All necessary attributes/methods given by PyPSA class? |
| Transformer | TransformerDingo | pypsa.components.Transformer | (a) All necessary attributes/methods given by PyPSA class? (b) Differentiation between MV and LV Transformer required? |
|Station| Station | _pypsa.components.SubStation_?|| (a) Is the (Sub-)Station relevant for PFA with PyPSA? |
|...MVStation|||||
|...LVStation|||||
|Bus| ||||
|Generator| | | | |
| Load | | | |


## Other questions
* Do we need Bus objects within a Station?
 * Before or after Transformer?
* Shall all nodes be representated by Buses?


## Ressources




