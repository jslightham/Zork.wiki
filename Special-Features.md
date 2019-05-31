## Combat
One of the unique features of this Zork game is the combat in the game. One may instantiate combat with an enemy that is in the room by using the command word "attack" (or any synonyms such as destroy, kill, charge, raid, strike), followed by the name of the enemy, and the weapon they would like to use. 
Once a player has entered combat, they may only leave by dying or killing the enemy. If the player dies, all of their items will be dropped where they died and the enemy will remain there. If the enemy dies, their predetermined loot will be added to the inventory of the room. The player may also choose to use their turn to eat instead of attacking, which will increase their health but will still count toward a turn for the player. 
In combat, the player and enemy both take turns attacking one another, with different possible outcomes. For both the player and the enemy, there is a 10% chance that the attacker misses, a 5% chance that the attacker gets a critical hit (1.5 times the damage), and an 85% chance of a normal hit.
Additionally, if the player chooses to attack the enemy with shaving cream, the enemy will become blinded and will not be able to attack until they unblind themself in which there is a 40% chance of this happening each turn they have. 

Combat is stored in a combat member variable of the game class, which can either be null meaning no current combat or contain an instance of the combat class. The combat member variable is instantiated with a new combat, each first time that an attack is made by the player and is set back to null at the death of the player or enemy. The combat class stores the enemy and player that are in combat, and takes care of turns for the player and enemy. 

## Riddles
