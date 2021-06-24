What game(s)?
Blackjack – good starter, easy AI
- Player(s) and Dealer; Players vs. Dealer
- Multiple decks (as a toggle)
- Tracking point / safe or bust / over 21 bust
- Splitting on a pair
- Hit, stand, split
- Betting scores
- Running totals (which could be multiple for a split)
- With betting: double down, surrender; Insurance bet.
- Who wins?  In case of a tie?  In case of a same number but one is blackjack?  Blackjack beats not blackjack.  Tie is a tie and bets are returned.
- Payout ratios
- Outcomes: Win, Loss, Tie
- Card values, Ace, Faces
- Dealer will always hit until 17 or better, unless an ace is included and the total could be interpreted as 7 (e.g. 6 + A = 7 or 17) DONE

- Cards
- Standard Deck (set of all unique card values)
- Play Stack (set of all cards that can be played, could be multiple decks).  This is the thing that gets shuffled. Could be considered a starting state for the draw pile.
- Draw Pile (remainder of what was shuffled after cards are drawn) “Shoe”
- Discard pile (isn’t displayed, but is a part of the play deck, conceptually)
- Dealer and Player hands (owned by individual players like hands but not played like hands, compared with other games)

- Double down: add bet, commit to stand.  Dealer does not double down.
- Splitting requires a second bet.  Can the dealer split? No.

- Dealer is a special player with additional restrictions and no betting.
- Pushing: If you push, you will have all the chips you spent returned, including your initial wager, chips spent on splitting pairs and doubling down.  http://www.casinostrategy.org/blackjack/blackjack-terminology.htm


The Stack and Shuffling
- The house inserts a cut card at some predetermined point in the stack, after which the stack is reshuffled.

Player state
- Could involve multiple hands in the case of split



Rummy / Gin Rummy
Solitaire
Features
Implementation Layer
- A stack of cards, face down or face up.  Player interacts with this “holder of cards” rather than the deck itself.
- A deck or set of all cards
- A hand, with some shared stuff with Stack as interface implementation or subclass.
- A table set.
- Scoring
- Two or more players
- Available moves
- Turns
AI Component
- Decision making
UI / Display
- Drag and drop event handling
- Score display
- Card display

Test Suite

Tech Stack
- Persistence layer
- Implementation layer / game or business logic
JavaScript

- Display / Front-end / UI

