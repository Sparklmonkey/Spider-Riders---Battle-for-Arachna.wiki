# Mob Data

Basic mob information is stored in a JSON file, with this format: 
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

- id : This is a unique id to identify the Mob, this is used on the overworld map to indicate where it spawns and what mob is needed for the battle.
- mobName : Pretty obvious :) The display name of the mob.
- stats : This is the stat information of the mob.
   - dice : The amount of attack dice the mob starts with.
   - defense : The amount of damage that is prevented when attacked.
   - life : How much damage the mob can take before dying.
- vp : The amount of Victory Points earned when defeating the Mob.
- deck :  Cards the Mob has access too during the battle. 