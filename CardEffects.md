To-Do:
1. Implement all CardEffect protected methods - will require modifying IBattleParticipant, IHandOfCardsManager, and IBattleManager
2. Define particular CardEffect subclasses
3. Define Cards' effect properties - OnActivated, OnDeactivated, OnDroppedOnto
4. Create classes that implement IBattleParticipant, IHandOfCardsManager, IBattleManager

Effect durations:
* Decrements if positive, at the start of your turn and end of your turn
* Negative value means it's permanent, 0 means the card immediately kills itself after resolving its effect