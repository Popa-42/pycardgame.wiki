The `GenericPlayer` class represents a player in a card game and serves as the
base class for managing player-specific actions and state. It is a generic base
class that can be used to create custom player types for different card games.
It provides methods for managing a player's hand, playing cards, and tracking
game-specific information.

## Overview

- **Purpose:**  
  The `GenericPlayer` class encapsulates the state and behavior of a player in a
  card game. It manages the player's hand of cards, tracks played cards, and
  provides methods for playing cards and managing game-specific information.
- **Usage**:  
  Typically used in games to represent individual players, the player class
  allows for managing hands, playing cards, and tracking game state. Many
  methods return the player instance (`self`), which enables method chaining.

## Attributes

- **Class Attributes:**
  - <a name="_card_type"/>**`_card_type`**: `Type[`[`_CardT`](Types#_CardT)`]` —
    The type of card to use for the player. Must be defined by subclasses.

- **Instance Attributes:**
  - **`name`**: `str` — The name of the player.
  - **`hand`**: `List[`[`_CardT`](Types#_CardT)`]` — A list containing the cards
    currently in the player's hand.
  - **`played_cards`**: `List[`[`_CardT`](Types#_CardT)`]` — A list containing
    the cards played by the player in the current round.
  - **`info`**: `Dict[str, Any]` — A dictionary for storing game-specific
    information about the player.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, name)`**  
  Creates a new player instance.

  - **Parameters:**  
    - **`name`**: `str` — The name of the player.

### Hand Management Methods

- <a name="add_to_hand"/>**`add_to_hand(self, *cards)`**  
  Adds one or more cards to the player's hand.

  - **Parameters:**  
    - **`*cards`**: [`_CardT`](Types#_CardT) — The cards to be added to the
      player's hand.
  - **Returns:** `GenericPlayer[`[`_CardT`](Types#_CardT)`]` — The player
    instance.

- <a name="remove_from_hand"/>**`remove_from_hand(self, *cards)`**  
  Removes one or more cards from the player's hand.

  - **Parameters:**  
    - **`*cards`**: [`_CardT`](Types#_CardT) — The cards to be removed from the
      player's hand. Raises a `ValueError` if any card is not found in the hand.
  - **Returns:** `GenericPlayer[`[`_CardT`](Types#_CardT)`]` — The player
    instance.

- <a name="get_hand"/>**`get_hand(self)`**  
  Retrieves the entire list of cards in the player's hand.

  - **Returns:** `List[`[`_CardT`](Types#_CardT)`]` — A list of all cards in the
    player's hand.

### Card Playing Methods

- <a name="play_card"/>**`play_card(self, card)`**  
  Plays a card from the player's hand.

  - **Parameters:**  
    - **`card`**: [`_CardT`](Types#_CardT) — The card to be played.
  - **Returns:** `Tuple[`[`_CardT`](Types#_CardT)`, bool]` — A tuple containing
    the played card and a boolean indicating if the play was successful. Raises
    a `ValueError` if the card is not in the player's hand.

- <a name="get_played_cards"/>**`get_played_cards(self)`**  
  Retrieves the list of cards played by the player in the current round.

  - **Returns:** `List[`[`_CardT`](Types#_CardT)`]` — A list of cards played in
    the current round.

- <a name="clear_played_cards"/>**`clear_played_cards(self)`**  
  Clears the list of cards played by the player in the current round.

  - **Returns:** `GenericPlayer[`[`_CardT`](Types#_CardT)`]` — The player
    instance.

### Information Management Methods

- <a name="set_info"/>**`set_info(self, key, value)`**  
  Sets a game-specific piece of information for the player.

  - **Parameters:**  
    - **`key`**: `str` — The key for the information.
    - **`value`**: `Any` — The value to store.
  - **Returns:** `GenericPlayer[`[`_CardT`](Types#_CardT)`]` — The player
    instance.

- <a name="get_info"/>**`get_info(self, key)`**  
  Retrieves a game-specific piece of information for the player.

  - **Parameters:**  
    - **`key`**: `str` — The key for the information.
  - **Returns:** `Any` — The stored value. Raises a `KeyError` if the key does
    not exist.

- <a name="has_info"/>**`has_info(self, key)`**  
  Checks if a game-specific piece of information exists for the player.

  - **Parameters:**  
    - **`key`**: `str` — The key to check.
  - **Returns:** `bool` — `True` if the key exists, `False` otherwise.

### Special Methods

- <a name="__str__"/>**`__str__(self)`**  
  Provides a user-friendly string representation of the player.

  - **Returns:** `str` — A string representation of the player.

- <a name="__repr__"/>**`__repr__(self)`**  
  Returns an unambiguous representation of the player for debugging purposes.

  - **Returns:** `str` — A detailed string representation of the player.

## Usage Example

Below is an example demonstrating the basic usage of the `GenericPlayer` class
in PyCardGame:

```python
from pycardgame import GenericCard, GenericPlayer

# Define a custom card type
class CustomCard(GenericCard):
    RANKS = ["1", "2", "3"]
    SUITS = ["Red", "Blue", "Green"]

# Create a custom player class
class CustomPlayer(GenericPlayer[CustomCard]):
    pass

# Create a new player
player = CustomPlayer("Alice")

# Create some cards
card1 = CustomCard("1", "Red")
card2 = CustomCard("2", "Blue")

# Add cards to the player's hand
player.add_to_hand(card1, card2)
print("Player's hand:")
for card in player.get_hand():
    print(card)  # Example outputs: "1 of Red", "2 of Blue"

# Play a card
played_card, success = player.play_card(card1)
print(f"Played card: {played_card}, Success: {success}")
# Example output: "Played card: 1 of Red, Success: True"
```

## Additional Features

- **Generic Type Parameter:**  
  The class is generic with one type parameter:
  - [`_CardT`](Types#_CardT): The type of card to use for the player
  This allows for type-safe player implementations with custom card types.

- **Method Chaining:**  
  Most methods return the player instance, allowing for method chaining:
  ```python
  player = CustomPlayer("Alice").add_to_hand(card1).set_info("score", 100)
  ```
