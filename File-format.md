With PR #56, this project uses a new save file. Note that this change will likely lead to significant architectural changes, so this format will change.

# Legacy format

The original save file format was developed in April and May 2021. The first logic that serialized parts of the data model into a sequence of bytes was written to enable communication between `hydrology.py` and the native module. This logic was soon adapted to serialize the entire data model. This architecture was largely finalized with commit `b9adaff` on 26 May. Breaking changes were often introduced to the serialization logic, necessitating that every save file be prepended with a version number to indicate these breaking changes.

The file was written by painstakingly encoding every value into binary one at a time, and it was not done very well. Interested parties can examine the details of this format by inspecting the git history of `SaveFile.py`.

# Motivation to develop a new file

I always knew that this was a terrible scheme. For a while I had looked into the possibility of writing the data model as a set of ESRI Shapefiles (see Issue #9), but I was not satisfied with this solution. Finally, it occurred to me that Spatialite was the obvious solution. SQLite would:

* Keep all of the data in a single file
* Perfectly preserve the relationships among the data
* Be easily usable by end users
* Allow the basic task of serialization to be done by developers who are smarter than me
* Make schema changes less likely to make older files entirely unusable
* Speed up development by not forcing me to write a lot of verbose logic for every minor change to the data model

# New schema

The new file is a SQLite database that uses SpatiaLite extensions.

![A diagram of the database schema](https://user-images.githubusercontent.com/13468523/226111942-3cac62ca-a83e-4223-ad18-72b6c94cb817.png)

This diagram can be recreated with dbdiagram.io using the following markup:

```
Table Shoreline {
  id int [pk]
  loc geom
}

Table RiverNodes {
  id int [pk]
  parent int [ref: > RiverNodes.id]
  elevation float
  localwatershed float
  inheritedwatershed float
  flow float
  contourIndex int [ref: - Shoreline.id]
  loc geom
}

Table Qs {
  id int [pk]
  elevation float
  loc geom
}

Table Cells {
  rivernode int [ref: > RiverNodes.id]
  polygonOrder int
  q int [ref: > Qs.id]
}

Table Ts {
  id int [pk]
  rivercell int [ref: > RiverNodes.id]
  elevation float
  loc geom
}

Table Edges {
  id int [pk]
  q0 int [ref: > Qs.id]
  q1 int [ref: > Qs.id]
  hasRiver bool
  isShore bool
  shore0 int [ref: > Shoreline.id]
  shore1 int [ref: > Shoreline.id]
}

Table RiverPaths {
  id int [pk]
  rivernode int [ref: > RiverNodes.id]
  path geom
}

Table Parameters {
  key text [pk]
  value text
}
```

All technical details of the schema can be found in `src/db-init.sql`, which creates all the tables and sets up their relationships.

## RiverNodes

## RiverPaths

## Qs

## Edges

## Shoreline

## Cells

## Ts

## Parameters

# Usage

## Cell polygons

## Watershed polygons