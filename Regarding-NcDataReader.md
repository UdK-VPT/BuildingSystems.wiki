This page contains work in progress, so if we miss anything or you have a better way, please let us know. 

***

The `BuildingSystems` library includes the netCDF reader NcDataReader from Jörg Rädler. This page does not consider the usage of this plugin, but a detail in its implementation, which in our experience comes along with some problems. These problems have been reproduced with different versions of `Dymola`.

The directory `\BuildingSystems\Utilities\LibrariesNcDataReader2` contains files, which are used by the NcDataReader (11 elements). The reader itself is integrated in the `BuildingSystems` library as a subpackage in `BuildingSystems\Utilities\NcDataReader2`. 

The package contains following files: 
```
ncEasyGet1D
ncEasyGetAttributeDouble
ncEasyGetAttributeLong
ncEasyGetAttributeString
NcDataReader
ExampleNcDataReader
```
Except `NcDataReader`, all files calls *external* libraries or header files from the above mentioned directory. 

There are three possible ways to call these files: using absolute or relative pathes.  
All of them have their advantages and disadvantages.  

### Using `loadRessources`
A short documentation for `loadResources` functionality could be found [here](https://build.openmodelica.org/Documentation/Modelica.Utilities.Files.loadResource.html). 

Corresponding source code could be found e.g.in `BuildingSystems.Utilities.NcDataReader2.Example`:
```Modelica
fileName = Modelica.Utilities.Files.loadResource("modelica://BuildingSystems/Climate/weather/WeatherDataNetcdf/Germany_HamburgTRYnormal_weather.nc"));
```
or e.g. in `BuildingSystems.Utilities.NcDataReader2.ncEasyGet1D` as part of an annotation:
```Modelica
annotation (Include="#include <ncDataReaderEA.h>",IncludeDirectory=
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/",                                                             
            Library={"ncDataReader2", "netcdf"},LibraryDirectory=             
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/");
```

**Advantage**
- Independend of storage location of the `BuildingSystems` library
- Independend of `Dymola`'s working directory

**Disadvantage**   
This syntax is solver-dependend!
Working solvers are: `Lsodar`, `Dassl`, `Euler`, `Rkfix2`, `Rkfix3` and `Rkfix4`. 
Other solvers throw error mesagges corresponding to the NcDataReader

This combination of solvers is mentioned two times within the Dymola documentation - each time in combination with Embedded Server settings. So far, we do no know if this has anything todo with the calls of IncludeDirectory or LibraryDirectory

### Using relative paths
Using relative paths to include the NcDataReader libraries and header files, the implementation of  the examples from above change to

```Modelica
fileName = Modelica.Utilities.Files.loadResource("modelica://BuildingSystems/Climate/weather/WeatherDataNetcdf/Germany_HamburgTRYnormal_weather.nc"));
```
and
```Modelica
annotation (Include="#include <ncDataReaderEA.h>",IncludeDirectory=
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/",                                                             
            Library={"ncDataReader2", "netcdf"},LibraryDirectory=             
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/");
```

**Advantages**  
- Independend of storage location of the `BuildingSystems` library
- Works with all provided solvers in `Dymola`

**Disadvantage**  
Examples using this implementation will only be simulated without any error, if the working directory is set to the BuildingSystems location. 

### Using absolute paths
Using absolute paths to include the NcDataReader libraries and header files, the implementation of  the examples from above change to

```Modelica
fileName = Modelica.Utilities.Files.loadResource("modelica://BuildingSystems/Climate/weather/WeatherDataNetcdf/Germany_HamburgTRYnormal_weather.nc"));
```
and
```Modelica
annotation (Include="#include <ncDataReaderEA.h>",IncludeDirectory=
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/",                                                             
            Library={"ncDataReader2", "netcdf"},LibraryDirectory=             
             "modelica://BuildingSystems/Utilities/LibrariesNcDataReader2/");
```

**Advantages**
- Independend of `Dymola`'s working directory
- Works with all provided solvers in `Dymola`

**Disadvantage**   
Examples using this implementation will only be simulated without any error, if the location of the BuildingSystem library does not change (with respect to the host itsself). This is actually a great problem regarding the portability of the code. 

### Also note, that
- using the `SaveTotal` command will (of course) not the actual library files. If you want to distribute some models using the NcDataReader, make sure to additionally include these files. 
- the above considerations are also true, if using 'BuildingSystems.Buildings.Ambiente'. In this package a weatherfile could be referenced.

