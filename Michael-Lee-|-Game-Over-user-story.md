Game over - As a player I want to know when the game is over so that I can know whether I won or lost, and can start a new game.

Conversation - The program has to maintain the state of the game so that it can evaluate whether or not the game has been won or not. The Game over function will analyze the state of the game and then return a value for whether or not the game has been won or still has possible moves.

I - The Game over function obviously depends on the deal move and other functions of the game, but that's unavoidable. The game over can still function however, with a hard coded version of the gamestate.

V - This function provides obvious value to the user as they'll know when the game is over.

E - the gamestate model that it functions on should be bigger that the gameover function as it just has to analyze the state.

S - once the gamestate model is established the gameover function should be relatively small

T - with a hard coded gamestate testing the game over is possible by just putting in different stages of the game like winning, losing, progressing. 