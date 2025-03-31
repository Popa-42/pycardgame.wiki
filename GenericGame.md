The `GenericGame` class represents a card game and serves as the base class for
managing game state and logic. It is a generic base class that can be used to
create custom game types for different card games. It provides methods for
managing players, dealing cards, playing rounds, and tracking game state.

## Overview

- **Purpose:**  
  The `GenericGame` class encapsulates the state and behavior of a card game. It
  manages the game's deck, players, and game-specific rules. It provides methods
  for dealing cards, playing rounds, and managing game state.
- **Usage**:  
  Typically used as the main controller for a card game, the game class
  coordinates between players, manages the deck, and enforces game rules. Many
  methods return the game instance (`self`), which enables method chaining.

## Attributes

- **Class Attributes:**
  - **`_card_type`**: `Type[`[`_CardT`](Types#_CardT)`]` — The type of card to
    use for the game. Must be defined by subclasses.
  - **`_deck_type`**: `Type[`[`_DeckT`](Types#_DeckT)`]` — The type of deck to
    use for the game. Must be defined by subclasses.

- **Instance Attributes:**
  - **`deck`**: [`_DeckT`](Types#_DeckT) — The game's deck of cards.
  - **`discard_pile`**: `Optional[`[`_DeckT`](Types#_DeckT)`]` — The discard
    pile for played cards.
  - **`trump`**: `Optional[`[`_SuitT`](Types#_SuitT)`]` — The current trump
    suit, if any.
  - **`hand_size`**: `int` — The number of cards each player should have in
    their hand.
  - **`starting_player_index`**: `int` — The index of the player who starts the
    game.
  - **`players`**: `List[`[`_PlayerT`](Types#_PlayerT)`]` — A list of players in
    the game.
  - **`current_player_index`**: `int` — The index of the current player.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, deck=None, discard_pile=None,
  trump=None, hand_size=4, starting_player_index=0, *players)`**  
Creates a new game instance.

  - **Parameters:**  
    - **`deck`**: `Optional[`[`_DeckT`](Types#_DeckT)`]` — The game's deck. If
      omitted, a new deck is created.
    - **`discard_pile`**: `Optional[`[`_DeckT`](Types#_DeckT)`]` — The discard
      pile. If omitted, a new deck is created.
    - **`trump`**: `Optional[`[`_SuitT`](Types#_SuitT)`]`]` — The current trump
      suit.
    - **`hand_size`**: `int` (optional) — The number of cards each player should
      have. Defaults to `4`.
    - **`starting_player_index`**: `int` (optional) — The index of the starting
      player. Defaults to `0`.
    - **`*players`**: `[`_PlayerT`](Types#_PlayerT)` — The players in the game.

### Game Management Methods

- <a name="deal_initial_cards"/>**`deal_initial_cards(self)`**  
  Deals the initial cards to all players.

  - **Returns:** `GenericGame[`[`_CardT`](Types#_CardT),
    [`_DeckT`](Types#_DeckT), [`_PlayerT`](Types#_PlayerT)`]` — The game
    instance.

- <a name="get_current_player"/>**`get_current_player(self)`**  
  Returns the current player.

  - **Returns:** `[`_PlayerT`](Types#_PlayerT)` — The current player.

- <a name="next_player"/>**`next_player(self)`**  
  Moves to the next player.

  - **Returns:** `GenericGame[`[`_CardT`](Types#_CardT),
    [`_DeckT`](Types#_DeckT), [`_PlayerT`](Types#_PlayerT)`]` — The game
    instance.

- <a name="play"/>**`play(self, player, card)`**  
  Plays a card for the specified player.

  - **Parameters:**  
    - **`player`**: `[`_PlayerT`](Types#_PlayerT)` — The player playing the
      card.
    - **`card`**: `[`_CardT`](Types#_CardT)` — The card to be played.
  - **Returns:** `GenericGame[`[`_CardT`](Types#_CardT),
    [`_DeckT`](Types#_DeckT), [`_PlayerT`](Types#_PlayerT)`]` — The game
    instance. Raises a `ValueError` if it's not the player's turn or if the card
    is not in their hand.

### Information Management Methods

- <a name="set_info"/>**`set_info(self, key, value)`**  
  Sets a game-specific piece of information.

  - **Parameters:**  
    - **`key`**: `str` — The key for the information.
    - **`value`**: `Any` — The value to store.
  - **Returns:** `GenericGame[`[`_CardT`](Types#_CardT),
    [`_DeckT`](Types#_DeckT), [`_PlayerT`](Types#_PlayerT)`]` — The game
    instance.

- <a name="get_info"/>**`get_info(self, key)`**  
  Retrieves a game-specific piece of information.

  - **Parameters:**  
    - **`key`**: `str` — The key for the information.
  - **Returns:** `Any` — The stored value. Raises a `KeyError` if the key does
    not exist.

- <a name="has_info"/>**`has_info(self, key)`**  
  Checks if a game-specific piece of information exists.

  - **Parameters:**  
    - **`key`**: `str` — The key to check.
  - **Returns:** `bool` — `True` if the key exists, `False` otherwise.

### Special Methods

- <a name="__str__"/>**`__str__(self)`**  
  Provides a user-friendly string representation of the game.

  - **Returns:** `str` — A string representation of the game.

- <a name="__repr__"/>**`__repr__(self)`**  
  Returns an unambiguous representation of the game for debugging purposes.

  - **Returns:** `str` — A detailed string representation of the game.

## Usage Example

Below is an example demonstrating the basic usage of the `GenericGame` class in
PyCardGame:

```python
from pycardgame import GenericCard, GenericDeck, GenericPlayer, GenericGame

# Define custom types
class CustomCard(GenericCard):
    RANKS = ["1", "2", "3"]
    SUITS = ["Red", "Blue", "Green"]

class CustomDeck(GenericDeck[CustomCard]):
    pass

class CustomPlayer(GenericPlayer[CustomCard]):
    pass

class CustomGame(GenericGame[CustomCard, CustomDeck, CustomPlayer]):
    def __init__(self, deck=None, discard_pile=None, trump=None, hand_size=4,
                 starting_player_index=0, *players):
        super().__init__(CustomCard, CustomDeck, deck, discard_pile, trump,
                         hand_size, starting_player_index, *players)

    def play_round(self):
        # Some custom game logic
        current = self.get_current_player()
        self.play(current, current.play_card(self.get_current_player().hand[0])[0])

# Create players
player1 = CustomPlayer("Alice")
player2 = CustomPlayer("Bob")

# Create a deck and shuffle it
deck = CustomDeck().shuffle()

# Create a game
game = CustomGame(deck, None, "Red", 3, 0, player1, player2)

# Deal initial cards
game.deal_initial_cards()

# Play a round
game.play_round()
```

## Additional Features

- **Generic Type Parameters:**  
  The class is generic with three type parameters:
  - [`_CardT`](Types#_CardT): The type of card to use for the game
  - [`_DeckT`](Types#_DeckT): The type of deck to use for the game
  - [`_PlayerT`](Types#_PlayerT): The type of player to use for the game

This allows for type-safe game implementations with custom card, deck, and
player types.

- **Method Chaining:**  
  Most methods return the game instance, allowing for method chaining:
  ```python
  game = CustomGame(deck, None, "Red", 3, 0, player1, player2).deal_initial_cards().play_round()
  ```
