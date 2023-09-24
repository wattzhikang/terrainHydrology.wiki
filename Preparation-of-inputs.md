To generate terrain, the generator will need 3 inputs.

Note: This whole system is finicky. It will be improved in future efforts.

# Shoreline

The Shoreline is an ESRI shapefile that demarcates the land from the sea.

A user may create this file manually, or using the `img-to-shp` command.

## Using `img-to-shp`

The `img-to-shp` can create a shapefile based on an image. This can be useful because such an image can be easily created from whatever workflow is used to create the river slope and terrain slope images. For more details, see the page that documents this subcommand.

## Details for creating your own shapefile

It should be a Polygon shapefile (shape type 5) with 1 polygon.

This program currently creates does everything in an orthographic projected coordinate system. This will change in the future. See the page about coordinate systems for details. For now, the shoreline shapefile should use the following well-known text description of the coordinate system:

```
PROJCS["unknown",
    GEOGCS["GCS_unknown",
        DATUM["D_WGS_1984",
            SPHEROID["WGS_1984",6378137.0,298.257223563]
        ],
        PRIMEM["Greenwich",0.0],
        UNIT["Degree",0.0174532925199433]
    ],
    PROJECTION["Orthographic"],
    PARAMETER["False_Easting",0.0],
    PARAMETER["False_Northing",0.0],
    PARAMETER["Longitude_Of_Center",{longitude}],
    PARAMETER["Latitude_Of_Center",{latitude}],
    UNIT["Meter",1.0]
]
```

(I'm not sure I would use the phrase "well-known" to describe that, but that's the official name.) Where `{latitude}` and `{longitude}` should be the coordinates of the center, lining up with the center of the river slope and terrain slope images.

# River slope

# Terrain slope