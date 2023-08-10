# Overview

Local Regions a restricted to a defined area. The flags defined in the region only work in this confined area. The various properties of Local Regions are described below.

![](img/cli-local-region-info-overview.png)

# Flags

Flags can be added and remove like for the Dimensional Regions. The CLI allows easy removal and adding via interactive links.

The picture shows a flag list of a Dimensional Region, but this is equivalent for Local Regions.

![dim-regions](img/cli-dim-region-info-flags.png)

# Spatial Properties

![local-region-spatial](img/cli-local-region-info-spatial.png)

The Spacial Properties of a region describe the area the region is restricted to, the teleport position, the marked blocks to define the region area and lastly the type of the area.

The AreaType defines the shape of the region. For now, the available AreaType is restricted to Cuboids. Future updates will bring more AreaTypes like Sphere, Cylinder, Prism and Polygon shapes. 

Cuboid regions are defined by marking/supplying the diagonal opposite corner blocks.

The teleport position is automatically set when defining a region. This is a default value, which is the center of the area. It can be overwritten with the command `/wp region <dim> <region> tp set <Block>` and teleport to by using `/wp region <dim> <region> tp set <Player>`.

# Hierarchy

![cli-missing-resource-pack](img/cli-local-region-info-childs.png)

Local Regions can have parents. Whenever a new Local Region is created without supplying a parent region, the parent is set to the Dimensional Region which the new Local Region is created in. 

Local Regions can also have child regions. The children of a Local Regions need to be contained in the area of the parent region. The region hierarchy also defines the region priorities. Child regions always must have a higher priority than their parent. 

### Flag inheritance

Currently, there is **no** flag inheritance. This will be implemented in a future update.  
Child regions override the flags of the parent (given the child priority is higher) and need to define their own flags.

The following table show how flags are handled for region hierarchies:

|Parent       | Child           | Result |
|-------------|-----------------|--------|
|flag set     | flag set        | deny   |
|flag not set | flag set        | deny   |
|flag set     | flag not set    | allow  |
|flag set     | no child region | deny   |

# State

![local-region-state](img/cli-local-region-info-state.png)

The state of a Local Region includes the priority, the enabled state and the alert state. If the enabled state is off, the flags are all deactivated. The alert state enables and disables messages sent to the player to inform them that a specific action is denied by a flag in this region.

## Overlapping regions

Beside having child regions, you will sometimes have overlapping regions which are not directly related as parent or child. These overlapping regions do need to have different priorities to work properly. 

If a region is overlapping with another region, you'll need to adjust the priority for them to make the flags work properly.

**The higher the number, the higher the regions' priority.**