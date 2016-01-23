# **Deal**

**Story** - As a player I want to deal shuffled cards when I'm out of moves so I can proceed with the game. 

**Conversation** - Track deck state to know how many cards are left, whether it is shuffled randomly, deal top card of deck to first empty spot in column, remove from deck after dealt, and stop dealing when deck is empty.

**Confirmation** - Each column has (total number of cards)/(4 columns) number of slots, or 13 slots each. We can make sure the deck and deal are implemented correctly by dealing 13 times in a row. If there are no duplicate cards, the cards are in a random order, and nothing happens after the last card in the deck is dealt, then deal is working correctly.

**I** - Deal is independent. After other functions are implemented, it may need to change slightly to better fit them, but the deal function works on its own.

**N** - The story is negotiable. It can be broadened or split into multiple stories (deck and deal) if the client wishes to specify more details.

**V** - Deal is very valuable. Without a deal function the game would not be able to have cards on the board.

**E** - I would estimate this to take a total of 2 days. The first to implement a working deck and deal, and the second to alter its methods to work with the other functions.

**S** - This could be shrunk into just a deck, but the deck is not valuable on its own. It makes more sense to have deal encompass deck, so I think that it is as small as it can be.

**T** - The deck and deal are very testable. If it prints shuffled cards onto the board in the first empty space it is working correctly. This can be tested without a "remove" or "move" function by hard coding a couple cards onto the board and seeing if the deal function prints around them.