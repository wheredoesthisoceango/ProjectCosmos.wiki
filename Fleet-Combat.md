# Initiation
To engage in space combat, fleets must be in the same system. There will always be a single rally point in each system that all fleets will travel to at their max speed. This spot can be considered the battlefield.

Before combat, each fleet is decomposed into battle groups that are ordered by effective weapons range.

Before any shot is fired, at least one fleet must detect another with their sensors. To initiate combat, a fleet must have an enemy fleet both within sensor range, and effective weapons range. When a battle group has an enemy ship(s) in weapons range, it will open fire on that ship(s).

If both fleets enter each other’s effective weapons range simultaneously, then the battle group that fires first is determined according to weapon fire rate or RNG.

Once a battle group has engaged in combat, its movement will slow down while continuing towards the central rally point if there is at least one enemy ship to fire upon. Otherwise, it will continue at full speed towards the rally point.

# Targeting
By default, ships in a battle group will all target the nearest vessel to fire upon. If multiple vessels are all nearest, then one is chosen at random for the whole battle group to fire upon.

An alternate fire mode will instead choose the weakest ship to fire upon. If all ships have the same defensive value, then the default targeting method will be applied.

# Flanking
When a battle group is about to fire on an opposing battle group, a check is made to determine flanking. Flanking occurs when the average Engine value of the group to fire is sufficiently higher than the battle group being fired upon. Flanking acts as a multiplier of base damage, multiplying base damage by some floating-point value determined by a flanking formula. If a shot is fired from a battle group that is flanking, it cannot be evaded.

# Defending
When a ship is fired upon, there are three checks to mitigate the incoming damage. In order, Distributed Compute determines how much damage gets evaded. Then Fields absorb whatever damage remains. If the fields are down, then armor absorbs whatever damage remains. If both fields and armor cannot absorb any more damage, and damage from the attack still remains, the ship is destroyed.