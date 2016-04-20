There are several typical needs in the field. The tutorials below use CMAQ data, but can be easily modified for other data inputs (see modifications).

* [Tileplot](Tile Plotting Tutorial) (optionally with obs on top)
* [timeseries plots](Timeseries Plotting Tutorial)
* [scatter plots](Scatter Plot Tutorial)
* [quantile-quantile plots](Scatter Plot Tutorial)
* [Statistical Evaluation](Statistical Evaluation)

# Modifications

## Tutorials work with CAMx

To use make the same plots with CAMx input, add the "-f uamiv" option to method two or "-f", "uamiv" to the args in the pncparse statement in method 1. For CAMx < v6, you'll need to add the P_ALP, P_BET, P_GAM, GDTYP options to "uamiv". For example, "uamiv,P_ALP=33,P_BET=45,P_GAM=-40,GDTYP=2".

## Tutorials work with GEOS-Chem

To make the same plots with geos-chem, add the "-f bpch" option to method two or "-f", "bpch" to the args in pncparse. For geos-chem, you must also either change the variable name (e.g. "IJ-AVG-$_O3") or use "bpch,nogroup=True" instead of "bpch".

