# Regions

## Common Properties

Regions have the following common properties:

## Groups

**Owners** -  have full control over the region. They can manage flags, members, and children. Owners can also manage the state of the region.

**Members** - Members can bypass flags set in the region. They can't manage the region itself.

These groups can be individual players or a [team](https://minecraft.fandom.com/wiki/Commands/team) or both.

You will be able to define own groups **in the future**, each with different permissions.

## Flags

Flags are rules you can add to regions. If the flag is initially defined, it prevents the defined action associated with the flag.

Flags can be added and removed like for the Dimensional Regions. The CLI allows easy removal and adding via interactive links.

The picture shows a flag list of a Dimensional Region, but this is equivalent for Local Regions or the Global Region

![dim-regions](img/cli-dim-region-info-flags.png)


## State

![local-region-state](img/cli-local-region-info-state.png)

The state of a region includes the enabled state and the alert state. If the enabled state is off, the flags are all deactivated. The alert state enables and disables messages sent to the player to inform them that a specific action is denied by a flag in this region.

Local Regions also have a priority to manage overlapping regions. The higher the number, the higher the regions' priority.


## Hierarchy

![cli-missing-resource-pack](img/cli-local-region-info-childs.png)

Local Regions can have a parent. Whenever a new Local Region is created without supplying a parent region, the parent is set to the Dimensional Region which the new Local Region is created in.

Local Regions can also have child regions. The children of a Local Regions need to be contained in the area of the parent region. The region hierarchy also defines the region priorities. Child regions always must have a higher priority than their parent.

Dimensional Regions always have the Global Region as a parent, and thus the Global Region all Dimensional Regions as child regions.

## Flag inheritance

Since 0.0.4.0-beta1, there is finally a flag inheritance feature.

Child regions have the ability to override the flags of the parent (given the child priority is higher which is mandatory).

This means that if a flag is set in the parent region, the child region can override this flag by setting it to a different value. If a flag is not set in the parent region, the child region can set it to a value. 

If a flag is set in the parent region, but not set in the child region, the flag will be inherited from the parent region.

A parent region can set its flag to override the flags of all child regions. This means that the child regions can't override the flag set in the parent region.

The following table show how flags are handled for region hierarchies:

| Parent                |  Child  | Result  |
|:----------------------|:-------:|:-------:|
| DENIED with override  |   Any   | DENIED  |
| ALLOWED with override |   Any   | ALLOWED |
| DENIED                | DENIED  | DENIED  |
| DENIED                | ALLOWED | ALLOWED |
| ALLOWED               | DENIED  | DENIED  |
| ALLOWED               | ALLOWED | ALLOWED |
| n/a                   | DENIED  | DENIED  |
| n/a                   | ALLOWED | ALLOWED |
| DENIED                |   n/a   | DENIED  |
| ALLOWED               |   n/a   | ALLOWED |
