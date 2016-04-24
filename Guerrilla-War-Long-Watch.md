Guerrilla War needs a number of systems to fully realize the theme and gameplay that can make the player feel like their strategic and tactical choices are impactful in a systems driven world. As it stands XCOM is pretty predictable and laid out for the player, mission decks, scanning decks and so on are generated for the player at game start, with only two meaningful choices, take it or leave it. The following systems are there to empower the player, and also to be communicated effectively, gameplay mechanics should not be buried under the hood but effectively abstracted so the player can understand their impact on the Game World.

The following sections are to be considered a full design for the game, however it is laid out in modules so that they can be tackled separately, possibly even as separate mods. In fact, in many ways it would be good to develop in this way to avoid unnecessary coupling. Most of these features are written in a way, that while definitely a lot of work, they do not require excessive asset creation to be plausibly created at a standard that is releasable.

That said, this is definitely a 'design first' road map, we're aiming for what's best for Guerrilla War, not whats the path of least resistance modding XCOM 2. We don't need to follow the limitations of what came before as heavily as Long War did. Many modules of this design are extremely possible with whats available today, and the rest we have time to explore and pick a part into something new.

Finally, there's a few things which permeate the design, mechanics are chosen with these things in mind:

- More choices, not just direct upgrades
- Avoid death spirals and power snowballing by making perks less about upgrades and more about choices
- Reduce the need of fatigue by introducing mechanics which allows/incentivises you to employ troops on things other than missions such as training themselves, off mission operations, or training the resistance
- Increase tactical options so fights are not a case of the quick and the dead
- Systems over scenarios, predetermined scenarios offer little depth and are easy for a player to figure out and grow tired of, systems well designed offer near unlimited replay value and a sense of reward for overcoming them. 

***

# Strategy Layer

This has been explored by Part Time Commie on another page on this Wiki, and it is in need of coding exploration to see what's possible and also design exploration with Prototyping, which Beagle is working on. Rather than talk full specifics of implementation, here's the cliff notes on how strategy should feel and work but without the mechanical detail.

In the beginning, ADVENT controls the world, XCOM is low on manpower but has just recovered their commander. The Resistance is fragmented and in hiding. Every region has a low Resistance Presence, Havens, the positions unknown to ADVENT forces and XCOM. XCOM can be considered the Special Forces of the Resistance, with the Avenger as their mobile base. 

XCOM makes contact with a region's resistance. They can earn trust and show they're the real deal by performing Guerrilla Operations that weaken ADVENT or earn information/resources for the Resistance. As this goes on the resistance gains strength, which gives XCOM recruiting options, supply income, and intel on the local region.

Intelligence on the local region makes potential mission targets available, Supply Raids, POWs, Reinforcement Stations, and so on. If the Resistance is adequately strengthened it may also make opportunities available, disabling convoys for example.

The Resistance can be strengthened by:
- providing training by dedicating XCOM forces to stay on the ground at a Haven
- providing supplies from raids (if you take it all for yourself they get no benefit)
- providing equipment

As the resistance becomes strong, it becomes more noticeable, and ADVENT may retaliate in kind. Now, what follows is kind of contentious with who I've discussed it with, but I believe becoming Strong in Presence means Intelligence becomes less effective. It's the same weaknesses of ADVENT in the early game flipped on its head. With a strong resistance presence ADVENT may find it possible to sneak Special Ops teams into objectives to strike back. The greater visbility means large ADVENT deployments may be focused on Resistance Havens, or to expand Resistance Territory you need to fight in open warfare.

The idea behind this is to make becoming strong a strategic choice, not a desirable inevitability. You may want to stay low key, hitting sites across the world instead of drawing ADVENT aggression, but you'll always be outnumbered then.

The objective of strengthening the Resistance is to give you the resources and intelligence necessary to combat the Avatar Project, however if the strategy layer develops far enough it may be that instead the win condition may be ADVENT getting kicked off of Earth, although that would probably be a much longer running game. :)

The strategy layer is probably the biggest unknown in terms of what will make a fun game, so board game playtesting in an absolute must rather than just implementing in code the first ideas we come up with.

***

# Mission Variety

Missions should be made more varied, at the moment too many missions revolve around getting a maguffin whilst killing the enemy. There is also too much focus on the killing the enemy part, with objectives coming second. Already Guerrilla War does away with killing by introducing steadily intensifying reinforcements, however the objectives themselves could be made more interesting. Luckily this is all a fairly isolated concept so missions can be improved & added as time allows.

The end game of missions is that they should be entirely informed by the strategy layer, so instead of being handed a Mission from a predetermined Mission Deck with set logic, the mission objectives, encounters and reinforcements are derived from what strategy knows about the mission site.

A Supply Raid is a supply raid because the mission site is a supply base, for instance. Maybe it carries some POWs too, so instead you have two possible objectives. Maybe the objective is to merely cripple ADVENT's Heavy Armor so it can't be brought to bear on the local Resistance, so you're destroying inactive Sectopods.

The building blocks for this more dynamic system are then:

**Mission Objectives**, which can spawn as characters or parcels suitable to the objective type.
**Mission Logic**, which loads whatever is relevant for the on map objectives, be it timers, counters, score boards, etc. This can be in Kismet or Unrealscript provided it is limited well to the mission requirements.
**Garrison Encounters**, the pods/squads the map starts with.
**Reinforcement Encounters**, the reinforcements the map will send as the mission progresses (so that are available to a strategy aware AI, which is detailed in another module)

***

# Skyranger Support

The way players approach missions could be given more nuance by allowing more choice over deployment and evacuation. Rather than dropping in the player automatically, they would first choose an 'edge' deployment of troops, soldiers that have walked onto the area of operation after being dropped a safe distance from the mission site. They would enter in concealment.

After that, the Skyranger would have more available calldown abilities, which by their nature break squad concealment due to the great big VTOL flying over the mission site:

- Deploy Troops
- Supply Drop (recharge grenades & ammunition)
- Airstrike (possibly)
- Evac & Revive (allow for potential redeployment of troops)

Possibly the Skyranger could be vulnerable to attack if left over the AO, meaning sending the bird away after it does it's thing.

***

# Classless Leveling System
Currently XCOM sees troops of extremely variant capability. Colonels are ridiculous murder machines while Rookies struggle to kill even basic pods. In addition to this, every soldier has a fairly narrow skill tree, so there is not much individuality beyond the window dressing. This classless system aims to address these issues whilst making min-maxing costly and counter productive. Also, the skills granted to veterans should either specialize them or increases their versatility, rather than being 100% upgrades (like, say, Rapid Fire is to a shotgunner)

## XCOM Special Forces Class
XCOM are the Special Forces of the Resistance, so any Rookie level trooper is a soldier promoted out of the Resistance at large to become an XCOM Special Forces member. This base class is what all soldiers become. General Mission Experience allows for level ups just like normal, however the perks for the base class will never be specific to a weapon class, nor confer benefits that would realistically be based on Ammunition or Weapon Type. At first pass the design would have three paths of skills: Defensive, Aggressive, and Stealth.

## Mobility
Soldiers would be given a higher base mobility, and instead that mobility be affected by the weapons and items carried (much like Long War).

## Loadout
Being a classless system, loadout is instead freeform, and the commander is free to choose whatever squad make up they like. To begin with the design would be:

- **Primary Weapon**: Assault Rifle, Sniper Rifle, Shotgun, SMG, Auto Cannon
- **Secondary Weapon**: Pistol, SMG, Grenade Launcher, Sword
- **Utility Items** x 2: Medkit, Gremlin, Battle Scanner, Grenades, Consumables

## Weapon Abilities
Weapons themselves would confer abilities that could be considered staples to a solid tactical game. Examples for these kind of abilities are:

- **Assault Rifle**: Light Suppression
- **Auto Cannon**: Standard Suppression, Area Suppression, Set Up for Limited Squadsight
- **Sniper Rifle**: Set Up & Squad Sight, Precision Shot
- **SMG**: Burst Fire

## Weapon Specialization
Soldiers gain Weapon Class Experience during missions. Once they have reached a threshold, they can train for specialization within that Weapon Class, which gives them more passive & active abilities for that Weapon Class. Training can't be interrupted without losing progress, meaning the commander must do without that soldier while they are in training. The final tier of a Weapon Specialization tree also has a Weapon Mastery skill that applies to all relevant weapons, rather than just that single class of weapon. Weapons Training gradually takes longer and longer as a soldier builds up more specialisation, so while cross training a soldier is certainly possible, it will take a long time to get a master of all. You also can't just 'leave them in the oven' like with Psionics, because of the need for weapon experience to attain their threshold.

Weapon Classes are as follows:
- **Infantry**: Assault Rifles and Auto Cannons
- **Marksman**: Sniper Rifles
- **CQB**: Shotguns, SMGs & Pistols
- **Heavy Weapons**: Grenade Launcher and Rocket Launchers
- **Support**: Medical and Engineering

## Field Officer Training
Carrying on from Long War's original Officer system, and their Officer Mod in XCOM 2, the player can train Soldiers to become Field Officers, Squad Leaders that have specialized abilities for improving the capabilities of their squad. Only one leader can be in a Squad, and there abilities need to be trained. They are also limited, with officer billets made available as the roster size increases (following LW's example). 

***

# AI Overhaul

Currently the XCOM2 AI is fairly straightforward, its governed by a Line of Play when pods are not active, causing them to stroll into your standing overwatch more often than not if you don't move recklessly. Pod activation itself is a terrible system for tactics that causes you to employ very artificial decisions like avoiding certain areas so you don't 'trip' another pod. Although what follows would be a considerable task, it has the potential to drastically improve the tactical layer's decision making, coupled with the Classless system giving the player more 'staple' skills to manage protracted firefights.

I haven't played MGS5 (it sounds like I'll need to get around to it), but this has drawn lots from its game system as described to me. Jagged Alliance 2 is also something to note, it didn't have this model but it DID have turn based strategy without a Pod system, also allowing for you to return to stealth if you broke the engagement and stayed hidden for long enough.

## Chain of Command

The AI would be composed of 4 levels of command, from top to bottom, ADVENT Command, Mission/Garrison Control, Squads, Soldiers.

### Advent Command

ADVENT Command is not an on-map actor. It instead considers the strategic position of ADVENT on a regional scale, and determines what reinforcements will be made available when requested. This will be evaluated based on the importance of other strategic goals (reinforcements must come from somewhere), and the opportunity presented, that is, if XCOM brings forces which deem reinforcements more suitable. If you bring the best, or high numbers, expect them to take it seriously, so to speak.

Until the strategy layer is developed this will likely just be a primitive reinforcement pool rather than a full blown system with decision weights.

### Mission / Garrison Control

Mission / Garrison Control is the Controlling Squad on the map. They will usually be the strongest squad, and they also make decisions which direct the rest of the squads on map. They tell squads where to go, what patrol routes to assume, and also evaluate the need for reinforcements, requesting them from ADVENT Command when suitable. If Control is wiped out, the role will transfer to the next strongest squad, which ADVENT Command may reinforce with a new Controlling Squad (possibly a heavy hitter special ops fireteam).

### Squads

Squads take orders from the Control Squad. They get told to patrol, engage, withdraw, etc. They report to the Control when circumstances change, such as being asked to search and finding nothing, contact with the enemy, taking losses, etc. Squads only share sight with themselves, or nearby squads that join with them, so if you engage one squad, other squads will only know the last sighted area as told to them by the Control Squad. 

### Individual Soldiers 

Not much will change here, however their AI should be more mindful of the context they are in. A clear example of this is the Sectoid's predilection for making zombies at the expense of its life next turn.

***

# Expanded ADVENT Variety

The ADVENT forces should be composed more like a proper military, just like XCOM itself is. That means more diverse ADVENT Fireteams which can use all manner of Weapon Classes, Shotguns, SMGs, Machine Guns, Sniper Rifles, and so on.

Standard ADVENT Garrison Forces would be of lower quality than XCOM, but specialised Fireteams would match the capabilities of the XCOM Classless forces, with supporting soldiers that must be handled quickly or avoided.

To start off the basics could be reached with:

- ADVENT Infantry (same/similar to ADVENT Trooper)
- ADVENT Sniper
- ADVENT CQB (shotgun or SMG)
- ADVENT Heavy Infantry (Auto Cannon)
- ADVENT Demolitions (Grenade or Rocket Launcher)
- ADVENT Field Officer (Advent Captain, Commanding Abilities)

***

# Large Scale Operations (Long Long Watch)

As the Guerrilla War intensifies in a region, engagements may explode beyond small skirmishes to major engagements. Rather than maintain a standard XCOM control structure when the battles get to this point, instead the player would only control the Squad Leaders, which can either be billeted officers or soldiers from the XCOM Roster. The remainder of the squad would be AI controlled, following the directions and requested stance (Aggressive, Defensive, Balanced) of the Squad Leader.

The turn structure that would then follow would be:

XCOM Squad Leaders - Resistance Soldiers - ADVENT - repeat

These engagements would be much more bloody affairs, and generally only happen in regions where XCOM has trained up the resistance to be strong enough to resist ADVENT in open warfare.