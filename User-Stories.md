## User Story #1:  
### Card:  
As a user I want the option of choosing to hit or stay so I feel that the game is worth playing  
### Conversation:  
- When the user starts the game, the player and dealer will have two cards already dealt to them  
- The user should get an option to choose what their next move is (hit or stay) 
- The game will be implemented with the American deck, which consists of 52 cards, divided into 4 suits: spade. clubs, hearts, and diamonds  
  
### Confirmation:  
There will be buttons for the user to choose what they want to do. If they click the hit button, another card will be dealt to them. If they click the stay button, the user's turn is over and the dealer will do their moves until they get to 17 or bust.
  
## User Story #2:  
### Card:  
As a user I want the dealer to play by "Dealer Rules" so I feel immersed while playing the game  
### Conversation:  
- After the user ends their turn, by staying or bust, the dealer will be implemented to play by dealer rules  
- Dealer rules:  
      - dealer hits until they reach at least 17  
      - if the dealer goes above 21 then the user wins assuming that the user didn't go past 21  
      - if the dealer and user have the same amount then it is a draw and no one wins

### Confirmation:  
The user gets to a random value (say 16) and stays, the control of the game will be passed to the dealer who will play based on dealer rules. The dealer starts with a random value (say 16) then the dealer will hit and either win or lose based on the next card.  
## User Story #3:  
### Card:  
As user I want the option to split so that I have a better chance of beating the dealer
### Conversation:  
- The split option will only be available to the user  
- The user can only split if the two initial cards dealt to them are of the same value  
- The user will finish both hands before passing the control of the game to the dealer

### Confirmation:  
When the opportunity arises for a split, the user can click the split button which will split one hand into two hands. Then the user would have the option to hit or stay for each of their hands.