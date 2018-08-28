
<!-- Overview -->
### Overview
* [General JSON Structure](#general-json-structure)
* [Catalog Parameters](#catalog-parameters)
* [Adaptive Parameters](#adaptive-parameters)
* [Fixed Parameters](#fixed-parameters)
* [Output Parameters](#output-parameters)

<br>

<!-- General JSON Structure -->
## General JSON Structure
```json
{
  "catalog": { },
  "adaptive": { },
  "fixed": { },
  "output": { }
}
```

<br>

<!-- Catalog Parameters -->
## Catalog Parameters

Parameter                           | Type        | Default
---                                 | ---         | ---
**`catalog`**                       |             |
&emsp; `.bValue`                    | `Double`    | `1.0`
&emsp; `.catalogEndYear`            | `Integer`   | `2012`
&emsp; **`.sourceBoundaries`**      |             | 
&emsp; &emsp; `.latitudeIncrement`  | `Double`    | `0.1`
&emsp; &emsp; `.longitudeIncrement` | `Double`    | `0.1`
&emsp; &emsp; `.maxLatitude`        | `Double`    | `53.0` 
&emsp; &emsp; `.maxLongitude`       | `Double`    | `-60.0`
&emsp; &emsp; `.minLatitude`        | `Double`    | `23.0`
&emsp; &emsp; `.minLongitude`       | `Double`    | `-116.0`

<br>

Example: 
```json
{
  "catalog": {
    "bValue": 1.0,
    "catalogEndYear": 2012,
    "sourceBoundaries": {
      "latitudeIncrement": 0.1,
      "longitudeIncrement": 0.1,
      "maxLatitude": 53.0,
      "maxLongitude": -60.0,
      "minLatitude": 23.0,
      "minLongitude": -116.0
    }
  }
}
```


<small><small><small> [Back to top](#overview) </small></small></small>
---
<br>


<!-- Adaptive Parameters -->
## Adaptive Parameters

Parameter                                       | Type          | Default
---                                             | ---           | ---
**`adaptive`**                                  |               |
&emsp; **`.adaptiveSmoothing`**                 |               |
&emsp; &emsp; `.adaptiveNeighborNumber`         | `Integer`     | `4`
&emsp; &emsp; `.adaptiveNeighborNumber2`        | `Integer`     | `null`
&emsp; &emsp; `.applyAdaptiveSmoothing`         | `Boolean`     | `true`
&emsp; &emsp; `.maxSigma`                       | `Double`      | `200.0`
&emsp; &emsp; `.minSigma`                       | `Double`      | `3.0`
&emsp; &emsp; `.useAverageNeighbor`             | `Boolean`     | `false`
&emsp; **`.completeness`**                      |               |
&emsp; &emsp; `.applyCatalogGaps`               | `Boolean `    | `true`
&emsp; &emsp; `.applyVariableCompleteness`      | `Boolean`     | `true`
&emsp; &emsp; `.catalogGapsFile`                | `String`      | [`catalog_gaps.txt`](../../tree/master/etc/adaptive/catalog_gaps.txt)
&emsp; &emsp; `.catalogGapsPolygonPath`         | `String`      | [`polygons_for_gaps`](../../tree/master/etc/adaptive/polygons_for_gaps)
&emsp; &emsp; `.catalogStartYear`               | `Integer`     | `1870`
&emsp; &emsp; `.completenessFile`               | `String`      | [`compl_CEUS_M3p2.txt`](../../tree/master/etc/adaptive/completeness_maps/compl_CEUS_M3p2.txt)
&emsp; &emsp; `.minMagnitude`                   | `Double`      | `3.2`
&emsp; &emsp; `.magnitudeIncrement`             | `Double`      | `0.1`
&emsp; &emsp; `.useCorrectLatitudeArea`         | `Boolean`     | `true`
&emsp; **`.smoothing`**                         |               | 
&emsp; &emsp; `.adjustCompleteness`             | `Boolean`     | `false`
&emsp; &emsp; `.applyCumulativeRates`           | `Boolean`     | `false`
&emsp; &emsp; `.applyEffectiveNumberEquations`  | `Boolean`   | `false`
&emsp; &emsp; `.applySmoothing`                 | `Boolean`   | `true`
&emsp; &emsp; `.checkSmoothingParameters`       | `Boolean`   | `false`
&emsp; &emsp; `.fixedSigma`                     | `Double`    | `null`
&emsp; &emsp; `.gaussPowerLawKernel`            | `String`    | `"gauss"`

<br>

Example: 
```json
{
  "adaptive": {
    "adaptiveSmoothing": {
      "adaptiveNeighborNumber": 4,
      "adaptiveNeighborNumber2": null,
      "applyAdaptiveSmoothing": true,
      "maxSigma": 200.0,
      "minSigma": 3.0,
      "useAverageNeighbor": false
    },
    "completeness": {
      "applyCatalogGaps": true,
      "applyVariableCompleteness": true,
      "catalogGapsFile": "nshmp-haz-catalogs/etc/adaptive/catalog_gaps.txt",
      "catalogGapsPolygonPath": "nshmp-haz-catalogs/etc/adaptive/polygons_for_gaps",
      "catalogStartYear": 1870,
      "completenessFile": "nshmp-haz-catalogs/etc/adaptive/completeness_maps/compl_CEUS_M3p2.txt",
      "minMagnitude": 3.2,
      "magnitudeIncrement": 0.1,
      "useCorrectLatitudeArea": true
    },
    "smoothing": {
      "adjustCompleteness": false,
      "applyCumulativeRates": false,
      "applyEffectiveNumberEquations": false,
      "applySmoothing": true,
      "checkSmoothingParameters": false,
      "fixedSigma": null,
      "gaussPowerLawKernel": "gauss"
    }
  }
}
```


<small><small><small> [Back to top](#overview) </small></small></small>
---
<br>


<!-- Fixed Parameters -->
## Fixed Parameters

Parameter                                 | Type        | Default
---                                       | ---         | ---
**`fixed`**                               |             |
&emsp; **`.completenessModel`**           |             |
&emsp; &emsp; `.magnitude`                | `Double[]`  | `[ 2.7, 2.7, 2.7, 2.7, 2.7, 2.7, 2.7 ]`
&emsp; &emsp; `.year`                     | `Integer[]` | `[ 1970, 1930, 1975, 1980, 1980, 1960, 1980 ]`
&emsp; &emsp; `.zone`                     | `String[]`  | `[ "cz1", "cz2", "cz3", "cz4", "cz5", "cz6", "cz0" ]`
&emsp;  `.smoothingCorrelationLength`     | `Double`    | `50.0`  
&emsp;  `.forceUniformEtennzNewmadRate`   | `Boolean`   | `true`

<br>

Example:
```json
{
  "fixed": {
    "completenessModel": {
      "magnitude": [ 2.7, 2.7, 2.7, 2.7, 2.7, 2.7, 2.7 ],
      "year": [ 1970, 1930, 1975, 1980, 1980, 1960, 1980 ],
      "zone": [ "cz1", "cz2", "cz3", "cz4", "cz5", "cz6", "cz0" ]
    },
    "smoothingCorrelationLength": 50.0,
    "forceUniformEtennzNewmadRates": true
  }
}
```


<small><small><small> [Back to top](#overview) </small></small></small>
---
<br>


<!-- Output Parameters -->
## Output Parameters

Parameter               | Type      | Default
---                     | ---       | ---
**`output`**            |           |
&emsp; `.adaptiveFile`  | `String`  | `"adaptiveAgrid"` 
&emsp;  `.directory`    | `String`  | `"agridOut"`

<br>

Example:
```json
{
  "output": {
    "adaptiveFile": "adaptiveAgrid",
    "directory": "agridOut"
  }
}
```


<small><small><small> [Back to top](#overview) </small></small></small>
---
<br>

<div align="center">
  <h3>
    Previous: <a href="building-&-running"> Building &amp; Running </a> &emsp; &emsp;
  </h3>
</div>

