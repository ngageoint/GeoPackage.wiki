## NGA GeoPackage Libraries
* [Website](https://ngageoint.github.io/GeoPackage/)
* [GitHub](https://github.com/ngageoint/GeoPackage)

## DGIWG Support

### [Core Java](https://github.com/ngageoint/geopackage-core-java) - Used by Java and Android libraries

* [DGIWG Source](https://github.com/ngageoint/geopackage-core-java/tree/master/src/main/java/mil/nga/geopackage/dgiwg)
* [DGIWG Tests](https://github.com/ngageoint/geopackage-core-java/tree/master/src/test/java/mil/nga/geopackage/dgiwg)

### [Java](https://github.com/ngageoint/geopackage-java)

* [DGIWG Source](https://github.com/ngageoint/geopackage-java/tree/master/src/main/java/mil/nga/geopackage/dgiwg)
* [DGIWG Tests](https://github.com/ngageoint/geopackage-java/tree/master/src/test/java/mil/nga/geopackage/dgiwg)
* [SQLite Exec](#sqlite-exec-github)

#### GeoPackage Example Generation

* [GeoPackage Files](https://github.com/ngageoint/GeoPackage/tree/master/docs/examples/java)
* [GeoPackage Example Source](https://github.com/ngageoint/geopackage-java/blob/master/src/test/java/mil/nga/geopackage/GeoPackageExample.java)
* [DGIWG GeoPackage Source](https://github.com/ngageoint/geopackage-java/blob/master/src/test/java/mil/nga/geopackage/dgiwg/DGIWGExample.java)

### [Android](https://github.com/ngageoint/geopackage-android)

* [DGIWG Source](https://github.com/ngageoint/geopackage-android/tree/master/geopackage-sdk/src/main/java/mil/nga/geopackage/dgiwg)
* [DGIWG Tests](https://github.com/ngageoint/geopackage-android/tree/master/geopackage-sdk/src/androidTest/java/mil/nga/geopackage/dgiwg)

#### GeoPackage Example Generation

* [GeoPackage Files](https://github.com/ngageoint/GeoPackage/tree/master/docs/examples/android)
* [GeoPackage Example Source](https://github.com/ngageoint/geopackage-android/blob/master/geopackage-sdk/src/androidTest/java/mil/nga/geopackage/GeoPackageExample.java)
* [DGIWG GeoPackage Source](https://github.com/ngageoint/geopackage-android/blob/master/geopackage-sdk/src/androidTest/java/mil/nga/geopackage/dgiwg/DGIWGExample.java)

### [iOS](https://github.com/ngageoint/geopackage-ios)

* [DGIWG Source](https://github.com/ngageoint/geopackage-ios/tree/master/geopackage-ios/dgiwg)
* [DGIWG Tests](https://github.com/ngageoint/geopackage-ios/tree/master/geopackage-iosTests/dgiwg)

#### GeoPackage Example Generation

* [GeoPackage Files](https://github.com/ngageoint/GeoPackage/tree/master/docs/examples/ios)
* [GeoPackage Example Source](https://github.com/ngageoint/geopackage-ios/blob/master/geopackage-iosTests/GPKGGeoPackageExample.m)
* [DGIWG GeoPackage Source](https://github.com/ngageoint/geopackage-ios/blob/master/geopackage-iosTests/dgiwg/GPKGDgiwgExample.m)

### [JavaScript](https://github.com/ngageoint/geopackage-js)

* Currently no explicit DGIWG support

## [SQLite Exec](https://github.com/ngageoint/geopackage-java/tree/master/script/sqlite-exec)

SQL utility with additional built in GeoPackage functionality and DGIWG validation support.

* Requires Java 11 or above
* Run as the [script](https://github.com/ngageoint/geopackage-java/tree/master/script/sqlite-exec#script), the [JAR](https://github.com/ngageoint/geopackage-java/tree/master/script/sqlite-exec#jar), or as an [alias](https://github.com/ngageoint/geopackage-java/tree/master/script/sqlite-exec#alias) (the method used in examples below)
* Run on a GeoPackage as single operation or as an interactive session

### Single Operation

#### DGIWG GeoPackage Example

```
$ sql -dgiwg NGA_DGIWG-Example_Ft-Belvoir_15-16_v1-0_19SEP2023.gpkg 

GeoPackage: NGA_DGIWG-Example_Ft-Belvoir_15-16_v1-0_19SEP2023.gpkg
Path: /Users/osbornb/DGIWG/GeoPackages/NGA_DGIWG-Example_Ft-Belvoir_15-16_v1-0_19SEP2023.gpkg
Size: 456 KB (466944 bytes)
Application ID: 1196444487, 0x47504b47, GPKG
User Version: 10301
Max Rows: 100
Max Column Width: 120
Max Lines Per Row: 0 = none

DGIWG GeoPackage
Producer: NGA
Data Product: DGIWG Example
Geographic Coverage Area: Ft Belvoir
Zoom Levels: 15-16
Version: 1.0
Creation Date: 19SEP2023

Passed DGIWG validation
```

#### Non DGIWG GeoPackage Example

```
$ sql -dgiwg example.gpkg 

GeoPackage: example.gpkg
Path: /Users/osbornb/DGIWG/GeoPackages/example.gpkg
Size: 2.56 MB (2682880 bytes)
Application ID: 1196444487, 0x47504b47, GPKG
User Version: 10301
Max Rows: 100
Max Column Width: 120
Max Lines Per Row: 0 = none

DGIWG GeoPackage
File Name: example

DGIWG Validation Errors:
Table: gpkg_metadata, Column: md_standard_uri, Value: https://dgiwg.org/std/dmf/, Key Column: reference_scope, Value: geopackage, Constraint: 'No required metadata with DMF base URI and metadata reference 'geopackage' scope', Requirement: [Number: 14, Name: 'GeoPackage Metadata DMF', Identifier: /req/metadata/dmf]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon1_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 6, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 6, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 7, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry1_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 20, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 20, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 21, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: point2_tiles, Key Column: zoom_level, Value: 21, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: line2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 19, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 20, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 20, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 21, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: polygon2_tiles, Key Column: zoom_level, Value: 21, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 8, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 9, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 10, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 11, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 12, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 13, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 14, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 15, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 16, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 17, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_width, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_tile_matrix, Column: tile_height, Value: 512, Key Column: table_name, Value: geometry2_tiles, Key Column: zoom_level, Value: 18, Constraint: 256, Requirement: [Number: 21, Name: 'Tile Matrix Width Height', Identifier: /req/tile/size-matrix]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 / Pseudo-Mercator', Key Column: srs_id, Value: 3857, Constraint: http://www.opengis.net/def/crs/EPSG/0/3857, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_webp, Key Column: table_name, Value: webp_tiles, Key Column: column_name, Value: tile_data, Constraint: 'WebP encoding not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_spatial_ref_sys, Column: srs_name, Value: 'WGS 84 geodetic', Key Column: srs_id, Value: 4326, Constraint: http://www.opengis.net/def/crs/EPSG/0/4326, Requirement: [Number: 11, Name: 'Well Known Text for CRS', Identifier: /req/crs/wkt]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_CIRCULARSTRING, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_COMPOUNDCURVE, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_CURVEPOLYGON, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_MULTICURVE, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_MULTISURFACE, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_CURVE, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
Table: gpkg_extensions, Column: extension_name, Value: gpkg_geom_SURFACE, Key Column: table_name, Value: non_linear_geometries, Key Column: column_name, Value: geometry, Constraint: 'Nonlinear geometry type not allowed', Requirement: [Number: 5, Name: 'Extensions Not Allowed', Identifier: /req/extensions/not-allowed]
```