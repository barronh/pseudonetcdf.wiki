In the sciences, file formats vary widely and it is easy to spend more effort reading/writing data than analyzing it. The goal of PseudoNetCDF is to provide a single abstract interface for many data formats that provide analysis and plotting capabilities.

The project is inspired by [NetCDF](http://www.unidata.ucar.edu/software/netcdf/) and their Common Data Model (CDM). PseudoNetCDF abstracts many file formats using the NetCDF data/object model.  The NetCDF library has a strong object model, a long history, and a long list of meta-data conventions.  

PseudoNetCDF provides this same data interface for the following data formats from [CAMx](www.camx.org), RACM2 box-model outputs, Kinetic Pre-Processor outputs, CMAQ box-model outputs, ICARTT formatted data, [GEOS-Chem](http://www.geos-chem.org), and more.

Try our:
  * [Install Instructions](Install-Instructions)
  * [Typical Needs](Tutorials-for-Typical-Needs) (CMAQ examples with optional [modifications for CAMx or GEOS-Chem](Tutorial-Modifications))
  * Some model specific tutorials
    * [CAMx Tutorials](CAMx-Tutorials)
    * [GEOS-Chem Tutorials](GC-Tutorials)
    * [Downscaling Global Models](LBC-Tutorials) aka boundary conditions


Quick tour:
 * [Install](Install-Instructions): `pip install git+git://github.com/barronh/pseudonetcdf.git`
 * Download example icartt file: e.g., [HOx from INTEX-NA](ftp://ftp-air.larc.nasa.gov/pub/INTEXA/DC8_AIRCRAFT/BRUNE.WILLIAM/HOX_DC8_20040626_R0.ict)
 * Dump an icartt file in CDL: `pncdump -f ffi1001 HOX_DC8_20040626_R0.ict`
 * Create a netcdf from an icartt file: `pncgen -f ffi1001 HOX_DC8_20040626_R0.ict HOX_DC8_20040626_R0.nc`