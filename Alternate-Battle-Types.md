Ideas:
1. "Raid boss Xv1" battles, up to 4 players fight the same mob
* Player damage is capped at 25% of its health so that everyone gets a turn
* It attacks each player after they attack it
* Different IBattleManager class that has multiple player characters
2. "Timed 1vX" battles, single-player, need to defeat up to 4 mobs at the same time
* Arrow buttons (like in the character config UI) swap between battles
* Player has a turn time limit that forfeits the turn over to the mob
* Clock continuously ticks, regardless of which battle is currently displayed
* Different IBattleManager class that has time-limited turns
* X quantity of those IBattleManagers running simultaneously
3. "Survival" battles, you kill waves of mobs without getting healed in between
* Just a different battle setup (uses player health passed from previous battle instead of their max HP)
* And a different victory callback (start the next battle with current HP instead of winning and going back to the overworld)
4. "Horde" battles, 1vX, each enemy gets a turn for every turn you get
* Have to choose targets
* Not multiple _separate_, simultaneous battles, unlike "Timed 1vX" battles - you have 1 game state (health bar, hand, deck, etc) just multiple targets
* Different IBattleManager class that has multiple enemy characters