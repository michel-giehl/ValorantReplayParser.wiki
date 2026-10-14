## Sage Slow Orb

The patch actor receives a node grid. `NodeArray` moves across X first, then starts the next Y row. Grid cell size is 200cm.

The replay does not include the exact grid origin offset, cell edges, or per-node spread times. Use the patch actor’s position as its anchor and direction rounded to the nearest 90° as it's orientation.

## Viper’s Pit

The replay provides the Pit’s changing `GroundVolume` fragments. Use their captured polygons for the footprint