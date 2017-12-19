# Overview

Lateral Boundary Conditions from any global model can be connected to a regional model by interpolating horizontally, vertically, and translating chemical speciation. This page describes mappings.json files that achieve this goal in the context of GEOS-Chem.

## Mappings Sections
* Comments - notes to help subsequent users understand goals
* Vertical state - definitions of meteorological state coordinates for interpolation and unit translation
* CMAQSPECIES - definitions of output concentrations

```
{
    "<commentkey1>": "<comment details>",
    "<commentkey2>": "<comment details>",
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
  - `<CMAQSPCNAME>` should be a CMAQ species
  - `<defn>` is a dictionary of with at least the following keys "expression" and "outunit". These can optionally include `"manual_unit": true` and comments

A very short example file is shown below with definitions for PRESS, AIRMOLDEN, AIRMASSDEN. The CMAQSPECIES defined include AIRDEN, O3, NTR2, and AISO1J.
* The first comments and unit notes are documenting the format.
* PRESS, AIRMOLDEN and AIRMASSDEN are calculated based on GEOS-Chem variables
* CMAQ SPECIES
    * O3 is extremely simple and is automatically converted from GEOS-Chem units to CMAQ
    * NTR2 simply adds analogous nitrates from GEOS-Chem
    * AISO1J shows a fraction splitting of aerosols from GEOS-Chem to analogous CMAQ species.
    * AIRDEN uses the manual unit to create a meta-variable.

```
{
    "comment1": "comments are added like this",
    "comment2": "Each line has the form \"Species\": {\"expression\": \"some expression\", \"unit\": \"some unit\"},",
    "unit_note1": "Variables with the output unit (micrograms/m**3) will be multiplied by air density (moles/m**3) and molar mass in the script. It should not be done in the expression.",
    "unit_note2": "Set \"manual_unit\": true to bypass script unit corrections",
    "PRESS": {
            "expression": "(hyam[:].reshape(1, -1).T + hybm[:].reshape(1, -1).T * PSURF[:][:, [0]].T).T * 100.",
            "outunit": "Pa"
        },
    "AIRMOLDEN": {
            "expression": "(hyam[:].reshape(1, -1).T + hybm[:].reshape(1, -1).T * PSURF[:][:, [0]].T).T * 100. / 8.3144621 / TMPU[:]",
            "outunit": "moles/m**3"
        }, 
    "AIRMASSDEN": {
            "expression": "0.0289645 * (hyam[:].reshape(1, -1).T + hybm[:].reshape(1, -1).T * PSURF[:][:, [0]].T).T * 100 / 8.3144621 / TMPU[:]",
            "outunit": "kg/m**3"
        }, 
    "CMAQSPECIES": {
        "AIRDEN": {
            "expression": "(hyam[:].reshape(1, -1).T + hybm[:].reshape(1, -1).T * PSURF[:][:, [0]].T).T * 100 / 8.3144621 / TMPU[:] * 6.022e23 / 1e6",
            "outunit": "molec/cm3",
            "manual_unit": true,
            "comment": "Full calculated unit"
        },
        "O3": {
            "expression": "O3",
            "outunit": "ppmV"
        },
        "NTR2": {
            "expression": "MVKN + MACRN + PROPNN",
            "outunit": "ppmV",
            "comment1": "NTR2 is multifunctional organonitrates and MVKN and MACRN are from functionalized species"
        },
        "AISO1J": {
            "expression": "0.75 * (ISOA1 + ISOA2 + ISOA3)",
            "outunit": "micrograms/m**3",
            "comment": "0.75 of isoprene soa goes to AISO1"
        }
    }
}
```
## Comments
## Vertical State

## Chemical Translation