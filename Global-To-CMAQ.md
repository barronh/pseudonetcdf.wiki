# Overview

Lateral Boundary Conditions from any global model can be connected to a regional model by interpolating horizontally, vertically, and translating chemical speciation. This page describes mappings.json files that achieve this goal in the context of GEOS-Chem.

## Mappings Sections
* Comments - notes to help subsequent users understand goals
* Vertical state - definitions of meteorological state coordinates for interpolation and unit translation
* CMAQSPECIES - definitions of output concentrations

```
{
    [COMMENTS - "<commentkey>": "<comment details>"]
    "PRESS": <defn>,
    "AIRMOLDEN": <defn>,
    "AIRMASSDEN": <defn>,
    "CMAQSPECIES": {
        "<CMAQSPCNAME1>": <defn>,
        ...
        "<CMAQSPCNAMEN>": <defn>,
    }
}
```

where:
  - `<>` indicate user defined values
  - `<defn>` is a dictionary of with at least the following keys "expression" and "outunit". These can optionally include `"manual_unit": true` and comments
  - `<CMAQSPCNAME>` should be a CMAQ species

## Comments
## Vertical State

## Chemical Translation