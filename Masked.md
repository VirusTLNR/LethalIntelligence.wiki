I will write here the rough logical process of the masked.

## All masked go through the following steps in their Update method.
1. check if they are holding an object and dead.. if they are.. drop the object.
1. check if they dead, if they are, stop updating.
1. check if they have a walkie, and if so, use it.
1. select a Personality if they don't have one.
1. Select movement animation every update
1. select item held animation every update
1. calculate the positions/reachability of objects in the ship, moon and interior
1. detect players nearby and act appropriately based off the selected personality
1. target and kill players if their personality and current focus/activity allows.
1. Set Focus/Activity if change of focus/personality is allowed
1. do focus/activity

## Masked Personalities and Focus's
### Cunning
1. Terminal - calls in a fake item dropship containing no items
2. Items - steals items from the ship and hides them in bushes around the ship
3. Breaker Box - will turn off the breaker box if it realises it is turned on.

### Deceiving
1. Terminal - will enter codes into the terminal, turning off spiketraps/mines/turrets at random, as well as opening/closing doors.
1. Items - will bring items to the ship in an attempt to trick you into thinking they are not a masked.
1. Player - will focus on a player, stop, stare, emote, dance, in order to trick you into thinking they are not a masked.

### Stealthy
1. Hiding - will attempt to run away and hide from players
1. Mimicking - will attempt to copy players

### Aggressive
1. Items - will try to find a shotgun, pick it up, and use it, if another player has it, will try to use a shovel to kill the player and take the shotgun.
1. Player - will stalk a specific player until they are dead or is unable to track them anymore.

### Insane
1. Terminal - will send signal translator messages to trick/confuse (or help?) the players.
1. Apparatus - after 2pm, find and destroy the apparatus.
1. Escape - for only an Insane masked who completed the Apparatus focus, they will head to the ship, send out a warning, and then leave.

## Masked Activity's
These activites can be done by all masked, although some masked, may do them in their own way, and not all activites are available by default, some require certain circumstances.

### Re-Positioning Activities
These activities exist to so masked do not congregate in one place and are always "on the move" with something to do as well as kick starting the Focus's
1. ItemLocker - find and walk to the item locker in the player ship (only when "outside")
2. MainEntrance - find and walk to the main entrance.
3. FireExit - find and walk to the fire exit(s). (not implemented yet)
4. BreakerBox - find and walk to the breaker box. (only when "inside")
5. Apparatus - find and walk to the apparatus. (only when "inside")


### Misc Activities
1. RandomPlayer - find a random player.
2. RandomItem - find a random item (not implemented yet)

### WalkieTalkies
If mirage/skinwalkers/wendigos voice cloning are installed, Stealthy, Deceiving or Insane will pick up a walkietalkie if they see one.
They will then use this walkie talkie, to communicate the played voice to others.