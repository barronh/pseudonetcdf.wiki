# How to make a time plot?

    # import plotting library to save figures
    from matplotlib import pyplot as plt

    # import NetCDF Processing loading functions
    from PseudoNetCDF.pncparse import pncparse

    # import coordinate processing functions
    from PseudoNetCDF.coordutil import gettimes
    
    infiles, args = pncparse(args = [inpath, '--from-conv', 'ioapi', '--variables', 'O3', '--slice', 'LAY,0', '--reduce', 'TSTEP,mean'])
