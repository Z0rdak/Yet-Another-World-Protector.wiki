# RegionMarker commands

The RegionMarker are used to mark areas for easy region creation. Right-click two blocks to mark a Cuboid area to create a new region.

When you have selected two blocks, the RegionMarker name will have a green star (*) in its item name to indicate that you have marked enough blocks to create a new region.

![](img/regionmarker.png)

Right-clicking more than two times will again mark the first position, clicking again marks the second, the first, and so on...

You can obtain the RegionMarker by using the command `/wp marker give` or by renaming a vanilla Stick item in an anvil to 'RegionMarker'.

The command `/wp marker reset` resets the data of the RegionMarker (e.g. marked blocks) if necessary. 

The command `/wp marker create <regionname> <parent>` can be used to create a new region, if the marked area is valid. See above: [Creating a region with the RegionMarker](Commands#creating-a-region-with-the-regionmarker).


# Creating a region with the RegionMarker

1. Use the RegionMarker to mark two Blocks, defining the area of the Region.
2. Use the command `/wp marker create <regionname> [<parent>]` to create a new region.

<!-- ![](img/yawp-create-region-with-marker.gif) -->

The arguments are explained as follows:
* `<regionname>`: the name of the region you want to create. Duplicate region names in the same dimensions are not allowed.
* `[<parent>]`: is an optional parent region for the new region.

The CLI only lists Local Regions as potential parents which you own yourself. A new region without a parent argument will be created as a child region of the Dimensional Region you are currently in. This requires the appropriate permission to do so. You either need to be an owner of the Dimensional Region OR you need permissions from the configuration.
