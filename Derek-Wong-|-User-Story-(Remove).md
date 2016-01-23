Remove - As a player, I want to be able to remove cards correctly so I can win the game. 

Conversation - This function must check the game state in order to tell if there is a matching suit on the board. If there is matching suit on the board we will remove the lowest card value. This is important because the point of the game is to keep the 4 highest card, so in order to do that, we must have a remove function.

I - This function is dependent on the game state. It needs cards on the board so that it can remove them. This function can still be tested by hard-coding a game state for it to remove some cards.

V - This function has value because the whole game is based on removing cards to win.

E - This is estimable because it is only one of the functions in the game and it is not very complicated.

S - The remove function should be relatively small because it only removes 1 card at a time.

T - This can be easily tested by hard-coding some cards on the game state and testing if the remove function is working properly. Unit Testing.