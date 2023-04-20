To-Do:
1. Define particular CardEffect subclasses
2. Define Cards' effect properties - OnActivated, OnDeactivated, OnDroppedOnto
3. Correct CardEffectContext, create ICardEffectHandler and/or IBattleManager - so that alternate battle managers such as timed turns, 1vX, Xv1, etc
4. Create CardInstanceInBattle base class (regular, no inheritance or interfaces AFAICT) - runtime data inside of a battle, to know how much stat to remove upon deactivation, etc (isActivated, current stat modifiers, how many cards it set to draw, current slot in hand, etc)
5. Modify BattleManager and implement CardEffect protected methods

Effect durations:
* Decrements if positive, at the start of your turn and end of your turn
* Negative value means it's permanent, 0 means the card immediately kills itself after resolving its effect