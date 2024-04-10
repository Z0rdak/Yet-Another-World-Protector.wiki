# Overview

Currently, there are **80+ flags** available. See command [reference](Commands) for how to manage flags for regions.

Due to implementation details, the available flags differ slightly between versions. The goal is to achieve consistent behavior of the flags between Forge and Fabric. 

Note that not all flags are implemented for both Forge and Fabric. Please refer to the platform specific flag table.

## [Forge Flags](Flags-Forge)

## [Fabric Flags](Flags-Fabric)

***
# What are Flags?

Flags are the core of the region system. They define which actions are allowed or denied in a region. Flags can be set to 
- **ALLOWED**, to allow the corresponding action,
- **DENIED**, to deny tehe corresponding action,
- **DISABLED**, to disable the specific flag for flag checks.

Flags can be set for all kind of regions. The flags are inherited by child regions from their parents. 
Additionally, it is possible to override the flag state for child regions by setting the **override** property of the flag of the parent region accordingly.

# Flag inheritance

Version 0.0.4.0-beta1, introduced flag inheritance. This means that flags are inherited from parent regions to child regions.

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
***

# Advanced flag management

The new /wp flag <region-type> ... command allows you to further manage and customize your flags.
***
# Flag messages

TODO
***
# Interactive CLI

When managing the flags of regions you will most likely use the flag list command. This command will show you an interactive list of all flags of the region. You can then click on the flag name to get more information about the flag and to change the flag state.

![dim-regions](img/cli-dim-region-info-flags.png)


