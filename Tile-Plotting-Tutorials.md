# How to make a typical tileplot

Below is a method to make tile plots using PseudoNetCDF with CMAQ. 

## Tutorials can be modified to work with CAMx or GEOS-Chem

To use make the same plots with CAMx input, add the "-f uamiv" option to method two or "-f", "uamiv" to the args in the pncparse statement in method 1. To make the same plots with geos-chem, add the "-f bpch" option to method two or "-f", "bpch" to the args in pncparse. For geos-chem, you must also either change the variable name (e.g. "IJ-AVG-$_O3") or use "bpch,nogroup=True" instead of "bpch".

# Method 1 - Python with PseudoNetCDF

    # import numeric array library
    import numpy as np

    # import plotting library to save figures
    from matplotlib import pyplot as plt

    # import NetCDF Processing loading functions
    from PseudoNetCDF.pncparse import pncparse

    # import coordinate processing functions
    from PseudoNetCDF.coordutil import getmap, getxbnds, getybnds

    infiles, args = pncparse(args = [inpath, '--from-conv', 'ioapi', '--variables', 'O3', '--slice', 'LAY,0', '--reduce', 'TSTEP,mean'])
    infile = infiles[0]

    map = getmap(infile)
    map.drawcoastlines()
    map.drawstates()
    map.drawcounties()
    xbnds, xunit = getxbnds(infile)
    ybnds, yunit = getybnds(infile)
    X, Y = np.meshgrid(xbnds, ybnds)
    O3 = infile.variables['O3'][0, 0] # remove the singlet dimensions for time and layer
    map.pcolor(X, Y, O3)
    # you can add observations simply too!
    # map.scatter(obsx, obsy, c = obsvalues, marker = 'o', size = 40)
    plt.savefig('O3_lay1_tavg_pypnc.png')

# Method 2 - Python with pncmap.py

    !pncmap.py -v O3 -s LAY,0 -r TSTEP,mean --norm="Normalize()" /Users/barronh/Development/CMAQ/CMAQv5.0.1/data/cctm/CCTM_V5g_Darwin14_x86_64gfortran.ACONC.CMAQ-BENCHMARK_20060801 O3_lay1_tavg_pnc