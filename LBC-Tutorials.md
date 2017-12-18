# Boundary Conditions from GEOS-Chem Benchmark

Making boundary conditions from GEOS-Chem Benchmark simulations is easy and accessible, though not ideal.

In [Issue #7](https://github.com/barronh/pseudonetcdf/issues/7), I was asked to create functionality to produce lateral boundary conditions from GEOS-Chem Benchmarks. These benchmarks are run for a single year (w/ 1-year spinup) and so are only year-specific for the benchmark year, and only output monthly averages. Ideally, boundary conditions would come from day-specific ND49 results. That being said, representative month-specific inputs would be better than a constant and easy to obtain.

This requires one change to the typical mapping JSON file. Replace `PSURF` in `AIRMASSDEN` and `AIRDEN` definitions with `(hyam[:].reshape(1, -1).T + hybm[:].reshape(1, -1).T * PSURF[:][:, [0]].T).T` as in `AIRMOLDEN`.

Then the command below will work. METCRO3D and METBDY3D need the VGLVLS property, which is a standard output in IOAPI. No variables are required.

```
pncglobal2cmaq.py --sigma --stack=time -f benchmark ctm.bpch.v11-01-public-Run0.2013*00 --mapping=mapping.json --METCRO3D /path/to/cmaq/data/mcip/METCRO3D_Benchmark --METBDY3D /path/to/cmaq/data/mcip/METBDY3D_Benchmark
```