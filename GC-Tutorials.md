# Overview

Quick intro to:

1. converting to CF compliant NetCDF
2. viewing file as CDL (like ncdump)
3. Plot tileplot/map figures
4. Plot vertical profiles.
5. Extract monitor locations.
6. Perturb emissions in an existing file.

Assuming:
1. /path/to/ctm.bpch is the path to a bpch file.
2. /path/for/output/ctm.nc is the path you want to output to.
3. tracerinfo.dat and diaginfo.dat are either in your working directory or colocated with the bpch input file.

## Generate a CF compliant NetCDF file

Example creates a file that is readable by Panoply or IDV for plotting.

    pncgen -f bpch /path/to/ctm.bpch /path/for/output/ctm.nc

## View CDL

Viewing CDL is often useful to know what you have (dimensions, variable, etc)

    pncdump -f bpch --header /path/to/ctm.bpch /path/for/output/ctm.nc

You can also view all the data as ascii. To avoid overload you might look just at the zonal averages at the surface.

    pncdump -f bpch -r time,mean -s layer47,0 -r longitude,mean /path/to/ctm.bpch /path/for/output/ctm.nc

## Plot Map/Tileplot

    pncview -f bpch -r time,mean -s layer47,0 /path/to/ctm.bpch /path/for/output/ctm.nc

## Plot Vertical Profile

Example averages time and space to make a vertical profile. The user then select the variable and chooses to make a profile. The mean could be replaced by max, std, var, median, etc.

    pncview -f bpch -r time,mean -r latitude,mean -r longitude,mean /path/to/ctm.bpch /path/for/output/ctm.nc

## Extract Data from Coordinates

Example extracts groundlayer Ox at two locations and displays it on the screen or makes an output file

    pncdump -f bpch --extract=-74,24/-90,30 -s layer47,0 -v Ox /path/to/ctm.bpch

    pncgen -f bpch --extract=-74,24/-90,30 -s layer47,0 -v Ox /path/to/ctm.bpch /path/for/output/ctm.nc

## Perturb Emissions

This example increases emissions from just one file by 50%

    $pncload -f bpch,noscale=True /path/to/emis.bpch
    >>> NOx_0[:] *= 1.50
    >>> ifile0.sync()
    >>> exit()