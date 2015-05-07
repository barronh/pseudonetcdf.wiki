# Overview

Quick intro to:

1. converting to CF compliant NetCDF
2. viewing file as CDL (like ncdump)
3. Creating tileplot/map figures

## Generate a CF compliant NetCDF file (readable in Panoply/IDV)

pncgen -f bpch /path/to/ctm.bpch /path/for/output/ctm.nc

## View CDL

pncdump -f bpch /path/to/ctm.bpch /path/for/output/ctm.nc

## Make Map/Tileplot

pncview -f bpch -r time,mean -s layer47,0 /path/to/ctm.bpch /path/for/output/ctm.nc

## Make profile

pncview -f bpch -r time,mean -r latitude,mean -r longitude,mean /path/to/ctm.bpch /path/for/output/ctm.nc

## Extract Data from Coordinates (example groundlayer, Ox)

pncdump -f bpch --extract=-74,24/-90,30 -s layer47,0 -v Ox /path/to/ctm.bpch /path/for/output/ctm.nc

pncgen -f bpch --extract=-74,24/-90,30 -s layer47,0 -v Ox /path/to/ctm.bpch /path/for/output/ctm.nc