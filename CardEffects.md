To-Do:
1. Finish initial CardInPlay implementation - need to change from UI to world-space, and separate out IBattleParticipant vs IHandOfCardsManager
2. Implement all CardEffect protected methods - will require modifying IBattleParticipant, IHandOfCardsManager, and IBattleManager
3. Define particular CardEffect subclasses
4. Define Cards' effect properties - OnActivated, OnDeactivated, OnDroppedOnto
5. Create classes that implement IBattleParticipant, IHandOfCardsManager, IBattleManager - so that there can be alternate battle managers such as timed turns, 1vX, Xv1, etc

Effect durations:
* Decrements if positive, at the start of your turn and end of your turn
* Negative value means it's permanent, 0 means the card immediately kills itself after resolving its effect