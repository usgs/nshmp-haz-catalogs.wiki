
<!-- Overview -->
### Overview
* [Building](#building)
  * [Clone GitHub Repository](#clone-github-repository)
  * [Compile Project](#compile-project)
* [Running with Java](#running-with-java)
  * [Adaptive and Fixed Agrid](#adaptive-and-fixed-agrid)
  * [Adaptive Agrid](#adaptive-agrid)
  * [Fixed Agrid](#fixed-agrid)
* [Running from Executables](#running-from-executables)
  * [Adaptive Agrid](#adaptive-agrid)
  * [Fixed Agrid](#fixed-agrid)

<br>


<!-- Building -->
## Building 

### Clone GitHub Repository
```bash
git clone https://github.com/usgs/nshmp-haz-catalogs.git
```

or if using a fork

```bash
git clone https://github.com/your-user-name/nshmp-haz-catalogs.git
```

### Compile Project
```bash
cd nshmp-haz-catalogs
./gradlew assemble
```

This creates a Java Archive file (JAR), build/libs/nshmp-haz-catalogs.jar, for
use in agrid calculations when [running with Java](#running-with-java) as 
well as the executables, build/exe/adaptiveAgrid and build/exe/fixedAgrid, when
[running from executables](#running-from-executables).


***
[Back to top](#)
***
<br>


<!-- Running with Java -->
## Running with Java

General syntax:
```bash
java -cp path/to/nshmp-haz-catalogs/build/libs/nshmp-haz-catalogs.jar package.Class catalogFile [config]
```

Where:
- `package.Class` refers to the Java package and class to use for calculations, either:
  - `gov.usgs.earthquake.catalog.CEUSAgridCalc`
  - `gov.usgs.earthquake.catalog.CEUSAdaptiveCalc`
  - `gov.usgs.earthquake.catalog.CEUSFixedCalc`
- `catalogFile` is the NSHMP earthquake catalog file to read in
- `config` is an optional configuration file for the calculations. See [Configuration](configuration)

### Adaptive and Fixed Agrid
The `CEUSAgridCalc` program computes the agrids using both the 
[adaptive](https://github.com/usgs/nshmp-haz-catalogs/tree/master/src/agrid/adaptive) and 
[fixed](https://github.com/usgs/nshmp-haz-catalogs/tree/master/src/agrid/fixed) 
agrid codes.

```bash
java -cp nshmp-haz-catalogs.jar gov.usgs.earthquake.catalog.CEUSAgridCalc catalogFile [config]
```


### Adaptive Agrid
The `CEUSAdaptiveCalc` program computes the agrids using the 
[adaptive](https://github.com/usgs/nshmp-haz-catalogs/tree/master/src/agrid/adaptive) 
agrid code.

```bash
java -cp nshmp-haz-catalogs.jar gov.usgs.earthquake.catalog.CEUSAdaptiveCalc catalogFile [config]
```


### Fixed Agrid
The `CEUSFixedCalc` program computes the agrids using the 
[fixed](https://github.com/usgs/nshmp-haz-catalogs/tree/master/src/agrid/fixed) 
agrid code.

```bash
java -cp nshmp-haz-catalogs.jar gov.usgs.earthquake.catalog.CEUSFixedCalc catalogFile [config]
```

***
[Back to top](#)
***
<br>


<!-- Running from Executables -->
## Running from Executables

### Adaptive Agrid

#### 1. Make directory for output files to reside:
```bash
mkdir path/to/adaptive/output/files
cd path/to/adaptive/output/files
```


#### 2. Copy example agrid parameter file:
```bash
cp path/to/nshmp-haz-catalogs/etc/adaptive/adaptiveExampleParameters.in .
```
See [adaptiveExampleParameters.in](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/adaptive/adaptiveExampleParameters.in)


#### 3. Update the following parameters, at minimum, in `adaptiveExampleParameters.in`:
- `Catalog_Name`: Path to the catalog file
- `Completeness_File`: Path to a completeness file
  - See [completeness_maps](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/adaptive/completeness_maps)
- `Polygons_for_Gaps`: Path to the polygons directory
  - See [polygons_for_gaps](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/adaptive/polygons_for_gaps)
- `Catalog_Gaps_File`: Path to catalog gaps file
  - See [catalog_gaps.txt](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/adaptive/catalog_gaps.txt)


#### 4. Run adaptive executable:
General syntax:
```bash
path/to/nshmp-haz-catalogs/build/exe/adaptiveAgrid parameterFile parameterFileFormat summaryOutputFile checkParameters
```
Where:
- `parameterFile` is the parameter file to read in
- `parameterFileFormat` is the format of the `parameterFile`, must be set to 'new'
- `summaryOutputFile` is the name of the summary file that will be created
- `checkParameters` is a flag (0 = no, 1 = yes) on whether to check the parameters

Example:
```bash
./adaptiveAgrid adaptiveExampleParameters.in new agridSummary.txt 0
```


### Fixed Agrid

#### 1. Make directory for output files to reside:
```bash
mkdir path/to/fixed/output/files
cd path/to/fixed/output/files
```

#### 2. Copy fixed agrid model file:
```bash
cp path/to/nshmp-haz-catalogs/etc/fixed/fixedModelExample.in .
``` 
See [fixedModelExample.in](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/fixed/fixedModelExample.in)

#### 3. Copy region bounds file (file name cannot be changed):
```bash
cp path/to/nshmp-haz-catalogs/etc/fixed/ena.gctrl .
```
See [ena.gctrl](https://github.com/usgs/nshmp-haz-catalogs/tree/master/etc/fixed/ena.gctrl)

#### 4. Run fixed agrid:
General syntax:
```bash
path/to/nshmp-haz-catalogs/build/exe/fixedAgrid catalogFile modelInput catalogEndYear bValue smoothingCorrelationLength forceUniformEtennzNewmadRates
```
Where:
- `catalogFile` is the NSHMP earthquake catalog file 
- `modelInput` is the path to the model input file
- `catalogEndYear` is the catalog end year
- `bValue` is the b value
- `smoothingCorrelationLength` is the smoothing correlation length
- `forceUniformEtennzNewmadRates` is a flag (0 = no, 1 = yes) whether to force uniform Etennz and Newmad rates 

Example:
```bash
path/to/nshmp-haz-catalogs/build/exe/fixedAgrid catalogFile fixedModelExample.in 2012 1.0 50.0 1
```

***
[Back to top](#)
***
<br>


<div align="center">
  <h3> 
    Previous: <a href="home"> Home </a> &emsp; &emsp;
    Next: <a href="configuration"> Configuration </a>
  </h3>
</div>
