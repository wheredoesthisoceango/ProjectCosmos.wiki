As each ship is grouped into battle groups according to effective weapons range, which is linked to fire rate, the following combat systems will describe how battle fleets shoot as a group as opposed to each ship firing on its own. 

All shots fired by ships are applied immediately, like a hitscan system.

Fleet combat should mostly performed without the player requiring supervising it, at least when the player's fleet has a overwhelming fleet power advantage. Intervention by the player in fleet combat should only be necessary when two fleets are evenly matched, or the player's fleet is out-gunned in the automated system requiring the player to use abilities. The use of abilities should require the player to make a trade-off decision, spending antimatter to win the current fleet engagement instead of saving it for travel.

# Initiation
To engage in space combat, fleets must be in the same system. There will always be a single rally point in each system that all fleets will travel to at their max speed. This spot can be considered the battlefield.

Before combat, each fleet is decomposed into battle groups that are ordered by **effective weapons range**.

Before any shot is fired, at least one battle group must detect another with their **sensors**. To initiate combat, a battle group must have at least one enemy ship within **sensor** range, and **effective weapons range**. When a battle group has an enemy ship(s) in **effective weapons range**, it will open fire on that ship(s).

If both fleets enter each other’s **effective weapons range** simultaneously, then the battle group that fires first is determined according to **weapon fire rate** or RNG.

Once a battle group has engaged in combat, its movement will slow down while continuing towards the central rally point if there is at least one enemy ship to fire upon. Otherwise, it will continue at full speed towards the rally point.

# Attacking
When ships in a battle group fires a shot, there are four checks to determine the magnitude of the shot. In order of application, the **Weapons** system determines the base damage of the shot. Next, **Distributed Compute** determines how accurate the shot it, where the base damage is multiplied by the accuracy (clamped between 0 and 1 inclusive). **Sensors** then determine whether the shot is a critical shot, which multiplies the accuracy modified damage by some multiplier. Finally, flanking occurs when the average **Engine** value of the group to fire is sufficiently higher than the group being fired upon. Flanking acts as a multiplier of base damage, multiplying base damage by some value. If a shot is fired from a battle group that is flanking, its damage cannot be evaded. 

# Targeting
When a battle group fires a volley, it selects at random a battle group that is in range. The magnitude of the (single ship) shot is multiplied by the number of ships in the attacking battle group and sent to the receiving fleet. If the firing mode was random, then the total damage is split according to the number of ships that fired and then applied randomly to the ships in the defending group. If the firing mode was concentrated, then the total damage will be applied randomly to one ship. 

To show effect of the attack for the player, after calculations are complete a visual shot will be rendered between each ship in the attacking group and defending group.

# Defending
When a ship is fired upon, there are three checks to mitigate the incoming damage. In order of application, **Distributed Compute** determines how much damage gets evaded. Then **Fields** absorb whatever damage remains. If the fields are down, then **Armor** absorbs whatever damage remains. If both **Fields** and **Armor** cannot absorb any more damage, and damage from the attack still remains, the ship is destroyed.

# Active Player Abilities
## Concentrated Fire (Fleetwide ability)
* Cooldown: X seconds (low)
* Duration: X seconds (medium)
* Cost: X Fleet antimatter (low)
* Battle groups in a fleet will all target the same random ship to fire upon. 

## Target Wounded (Fleetwide ability)
* Cooldown: X seconds (medium)
* Duration: X seconds (low)
* Cost: X Fleet antimatter (medium)
* Battle groups in a fleet will target the weakest ship to fire upon. If all ships have the same defensive value, then a single random target will be chosen.

## Suicide Run (Fleetwide ability)
* Cooldown: X seconds (N/A)
* Duration: X seconds (N/A)
* Cost: X Fleet antimatter (N/A)
* All ships in the fleet will initiate ramming maneuvers and self-destruct their engine cores on impact with enemy ships.

## Overcharge Fields (Fleetwide ability)
* Cooldown: X seconds
* Duration: X seconds
* Cost: X Fleet antimatter
* Power is routed to Fields, increasing their effectiveness

## Overcharge Weapons (Fleetwide ability)
* Cooldown: X seconds
* Duration: X seconds
* Cost: X Fleet antimatter
* Power is routed to Weapons systems, increasing their effectiveness

## Overcharge Sensors (Fleetwide ability?)
* Cooldown: X seconds
* Duration: X seconds
* Cost: X Fleet antimatter
* Power is routed to Sensor systems, increasing their effectiveness

## Overcharge Engines (Fleetwide ability?)
* Cooldown: X seconds
* Duration: X seconds
* Cost: X Fleet antimatter
* Power is routed to Engines, increasing their effectiveness