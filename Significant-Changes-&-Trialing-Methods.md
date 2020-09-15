Significant Changes & Trialing Methods:

As mentioned previously, when making the roulette game, I realised how luck-based the game is and how the skill level does not dictate the outcome of the game. Because of this, I felt that it would detract from the end-users experience and overall enjoyment of the game, so I decided to remove it and focus primarily on getting one great game - blackjack.

Originally, I was selecting a random card from the ‘deck’ list, so the same card could be re-used again. To solve this, I added a new list called ‘usedCards’, which when a card is dealt it is added to the list and when a new card is dealt, it loops through the ‘usedCards’ and if it has already been dealt, then a new card is dealt. This makes the game seem more authentic and realistic to a real casino, where there is more skill with being able to know the options of the next cards, therefore, making the game more skill-based and enhancing the user experience.

Now that I had added this, I did not know whether to clear the used cards list after every game or if I should not clear it and have new cards every game. After further research and trialling both methods with testing the game and getting other peoples feedback on the 2 versions, I decided to clear the used cards list after every game.

This is because although it would give the user more of a challenge and add an additional aspect of the player needing to remember the previously dealt cards to calculate how likely the needed card is to be dealt. In addition to this after research, I found that the method that I have chosen is what traditional casinos use and I wanted to make the game seem as authentic to a real casino game of poker as possible.

There is also the aspect that eventually, the 52 cards will be used up and although I could clear the ‘usedCards’ list then it may be difficult for the user to understand what is happening and become confusing.

View the code for implementing the ‘usedCards’ list: https://www.teenjobs.co.nz/c-sharp-used-cards-refinement.jpg
