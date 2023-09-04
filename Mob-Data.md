# Mob Data

Mobs are the enemies you can encounter in the overworld and fight to earn VP (Victory Points) that is used to Rank Up.<br>
Mob data is stored in a JSON Array. There is also a file that contains the animations for the Mob. Both of which are explained below.

# JSON Format
<pre>
{
   "id": "304",
   "mobName": "Chiggerwigz",
   "stats": {
      "dice": "8",
      "defense": "6",
      "life": "8"
   },
   "vp": "24",
   "deck": []
}
</pre>
<br>
- id : This is a unique id to identify the Mob, this is used on the overworld map to indicate where it spawns and what mob is needed for the battle.
- mobName : Pretty obvious :) The display name of the mob.
- stats : This is the stat information of the mob.
   - dice : The amount of attack dice the mob starts with.
   - defense : The amount of damage that is prevented when attacked.
   - life : How much damage the mob can take before dying.
- vp : The amount of Victory Points earned when defeating the Mob.
- deck :  Cards the Mob has access too during the battle. 

# Animation
<br>
Each mob has 5 animations: 
* Attack : When the Mob attacks the player
* Death : When the Mob is defeated
* Dodge : When the Mob is attacked but receives 0 damage
* Idle : Overworld animation and is played when no other animation is playing
* Take Damage : When the Mob is attacked and receives more than 0 damage
