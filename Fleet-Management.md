# Combat
## General Combat
To engage in space combat, fleets must be in the same system. There will always be a single rally point in each system that all fleets will travel to at their max speed. This spot can be considered the battlefield.

Before combat, each fleet is decomposed into battle groups that are ordered by effective weapons range.

Before any shot is fired, at least one fleet must detect another with their sensors. To initiate combat, a fleet must have an enemy fleet both within sensor range, and effective weapons range. If one fleet has a battle group that has an enemy fleet in both ranges, it will open fire on the ship that is within both ranges.

If both fleets enter each other’s effective weapons range simultaneously, then the battle group that fires first is determined according to weapon fire rate.

Once a battle group has engaged in combat, it stops moving towards the central rally point if there is at least one enemy ship to fire upon. Otherwise, it will continue towards the rally point.

## Flanking
When a battle group is about to fire on an opposing battle group, a check is made to determine flanking. Flanking occurs when the average Engine value of the group to fire is sufficiently higher than the battle group being fired upon. Flanking acts as a multiplier of base damage, multiplying base damage by some floating-point value determined by a flanking formula. If a shot is fired from a battle group that is flanking, it cannot be evaded.

## Defending
When a battle group is fired upon, there are three checks to mitigate the incoming damage. First, 

# Exploration
There are two primary sections of space available to explore. The relatively small area of space surrounding the Orbital, and some portion of the dwarf galaxy that is accessed through the artificial wormhole.

## Events
When exploring a system, an event is likely to occur that can be resolved in many ways depending on abilities chosen from the ruling paths, and researched abilities.


# Vertical Slice
In the simplified space combat system for the vertical slice, each fleet in a system can be represented by an offensive, defensive and speed integer value. The fleet with the higher speed (or initiative) makes the first attack. After the first attack, each fleet alternates attacking until one fleet’s defence value is reduced to zero. 

For example, consider two fleets. Fleet 1 has an offensive value of 10 and defensive value of 100, while fleet 2 has an offensive value of 10 and defensive value of 50. If fleet 1 attacks first, then fleet 2’s defensive value will be reduced by fleet 1’s offensive value of 10, leaving fleet 2 with a defensive value of 40.
