# How do I evaluate my model?

# Preparation - Extract model results at observational sites.

pncgen --extract="lon1,lat1/lon2,lat2/.../lonN,latN" inpath modatobspath

# Method 1

    # input must exist on your machine
    inpath = '/path/to/inputfile'

    from matplotlib import pyplot as plt

    # import NetCDF Processing loading functions
    from PseudoNetCDF.pncparse import pncparse

    # Read in all inputs with the following options
    # returns all files and an archive of arguments (including defaults)
    # implicit option '-f', 'netcdf' opens the file as netcdf (other -f options "bpch", "uamiv")
    # option '--from-conv', 'ioapi' uses the ioapi meta-data to derive latitudes, longitudes, and time variables
    # option '--slice', 'LAY,0' takes the first layer
