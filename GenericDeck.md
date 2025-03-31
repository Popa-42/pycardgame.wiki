The `GenericDeck` class represents a collection of [`GenericCard`](GenericCard) objects
and serves as the backbone for managing a complete deck of cards in PyCardGame.
It is a generic base class that can be used to create custom deck types for
different card types. It provides methods for creating a standard deck,
shuffling, drawing, adding, removing, and sorting cards—facilitating various
game mechanics.

## Overview

- **Purpose:**  
  The `GenericDeck` class encapsulates a full set of playing cards. It can
  automatically generate a standard deck using the available ranks and suits
  defined in the [`GenericCard`](GenericCard) class or accept a custom list of cards.
  It supports operations like shuffling, drawing, and sorting, making it a core
  component in card game implementations.
- **Usage**:  
  Typically used in games to manage the lifecycle of cards, the deck allows for
  resetting, reordering, and drawing cards as the game progresses. Many methods
  return the deck instance (`self`), which enables method chaining.

## Attributes

- **Class Attributes:**
  - **`_card_type`**: `Type[`[`_CardT`](Types#_CardT)`]` — The type of card to use in the
    deck. Must be defined by subclasses.

- **Instance Attributes:**
  - **`cards`**: `List[`[`_CardT`](Types#_CardT)`]` — A list containing the
    [`GenericCard`](GenericCard)objects that make up the deck. When no initial
    cards are provided, a standard deck is generated based on all combinations
    of the[ranks](GenericCard#RANKS) and [suits](GenericCard#SUITS) defined in
    the[`GenericCard`](GenericCard) class.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, cards=None)`**  
  Creates a new deck instance.

  - **Parameters:**  
    - **`cards`**: `Optional[List[`[`_CardT`](Types#_CardT)`]]` — A custom list
      of [`GenericCard`](GenericCard) objects. If omitted, a full deck is
      created using the [`reset()`](#reset) method.

### Deck Management Methods

- <a name="reset"/>**`reset(self)`**  
  Creates a full deck by iterating over every combination of suit and rank from
  the [`GenericCard`](GenericCard) class, then sorts the deck.

  - **Returns:** `GenericDeck[`[`_CardT`](Types#_CardT)`]` — The deck instance.

- <a name="shuffle"/>**`shuffle(self)`**  
  Randomly shuffles the cards in the deck.

  - **Returns:** `GenericDeck[`[`_CardT`](Types#_CardT)`]` — The deck instance.

- <a name="draw"/>**`draw(self, n=1)`**  
  Draws `n` cards from the top of the deck.

  - **Parameters:**  
    - **`n`**: `int` (optional) — The number of cards to draw. Defaults to
      `1`.
  - **Returns:** `List[`[`_CardT`](Types#_CardT)`]` — A list of drawn cards.

- <a name="add"/>**`add(self, *cards)`**  
  Adds one or more cards to the bottom of the deck.

  - **Parameters:**  
    - **`*cards`**: [`_CardT`](Types#_CardT) — The cards to be added to the deck.
  - **Returns:** `GenericDeck[`[`_CardT`](Types#_CardT)`]` — The deck instance.

- <a name="remove"/>**`remove(self, *cards)`**  
  Removes one or more cards from the deck.

  - **Parameters:**  
    - **`*cards`**: [`_CardT`](Types#_CardT) — The cards to be removed from the deck.
      Raises a `ValueError` if any card is not found in the deck.
  - **Returns:** `GenericDeck[`[`_CardT`](Types#_CardT)`]` — The deck instance.

- <a name="count"/>**`count(self, card)`**  
  Counts the number of occurrences of a specific card, rank, or suit in the
  deck.

  - **Parameters:**  
    - **`card`**: `Union[`[`_CardT`](Types#_CardT), [`_RankT`](Types#_RankT),
      [`_SuitT`](Types#_SuitT)`]` — Either a card instance, a rank, or a suit.
      Raises a `ValueError` if the given card is not a valid card instance,
      rank, or suit.
  - **Returns:** `int` — The number of occurrences of the specified card, rank,
    or suit in the deck.

- <a name="get_index"/>**`get_index(self, card)`**  
  Returns the indices of all occurrences of a given card in the deck.

  - **Parameters:**  
    - **`card`**: [`_CardT`](Types#_CardT) — The card to search for in the deck.
  - **Returns:** `List[int]` — A list of indices where the card is found. If the
    card is not found, an empty list is returned.

- <a name="get_cards"/>**`get_cards(self)`**  
  Retrieves the entire list of cards in the deck.

  - **Returns:** `List[`[`_CardT`](Types#_CardT)`]` — A list of all cards in the deck.

- <a name="get_top_card"/>**`get_top_card(self)`**  
  Returns the card at the top of the deck without removing it.

  - **Returns:** `Optional[`[`_CardT`](Types#_CardT)`]` — The top card of the deck if the
    deck is not empty; otherwise, `None`.

### Sorting and Special Methods

- <a name="sort"/>**`sort(self, by="suit")`**  
  Sorts the deck according to the specified criterion.

  - **Parameters:**  
    - `by`: `Literal["suit", "rank"]` (optional) — The sorting criterion. Can be
      `"suit"` or `"rank"`. Defaults to `"suit"`. Raises a `ValueError` if an
      invalid criterion is provided.
  - **Returns:** `GenericDeck[`[`_CardT`](Types#_CardT)`]` — The sorted deck instance.

- <a name="__getitem__"/>**`__getitem__(self, key)`**  
  Enables indexing into the deck to retrieve a specific card or slice of cards.

  - **Parameters:**  
    - **`key`**: `int | slice` — The index or slice to retrieve.
  - **Returns:** [`_CardT`](Types#_CardT)`| List[`[`_CardT`](Types#_CardT)`]` — The requested
    card(s).

- <a name="__len__"/>**`__len__(self)`**  
  Returns the total number of cards in the deck.

  - **Returns:** `int` — The number of cards in the deck.

- <a name="__iter__"/>**`__iter__(self)`**  
  Allows iteration over the cards in the deck.

  - **Returns:** `Iterator[`[`_CardT`](Types#_CardT)`]` — An iterator over the cards in
    the deck.

- <a name="__str__"/>**`__str__(self)`**  
  Provides a user-friendly string representation of the deck, including the card
  count and top card information.

  - **Returns:** `str` — A string representation of the deck.

- <a name="__repr__"/>**`__repr__(self)`**  
  Returns an unambiguous representation of the deck for debugging purposes.

  - **Returns:** `str` — A detailed string representation of the deck.

## Usage Example

Below is an example demonstrating the basic usage of the `GenericDeck` class in
PyCardGame:

```python
from pycardgame import GenericCard, GenericDeck

# Define a custom card type
class CustomCard(GenericCard):
    RANKS = ["1", "2", "3"]
    SUITS = ["Red", "Blue", "Green"]

# Create a custom deck class
class CustomDeck(GenericDeck[CustomCard]):
    pass

# Create a new deck and shuffle it
deck = CustomDeck().shuffle()
print(deck)  # Example output: "Deck of 9 cards. Top card: Red 1"

# Draw two cards from the deck
drawn_cards = deck.draw(2)
print("Drawn cards:")
for card in drawn_cards:
    print(card)  # Example outputs: "Red 1", "Blue 2"

# Add one of the drawn cards back to the deck
deck.add(drawn_cards[0])
print("Deck after adding a card back:")
print(deck)  # Example output: "Deck of 8 cards. Top card: Green 3"

# Count occurrences of a specific rank and suit in the deck
rank_count = deck.count("1")
suit_count = deck.count("Red")
print(f"Rank '1' count: {rank_count}, Suit 'Red' count: {suit_count}")
# Example output: "Rank '1' count: 3, Suit 'Red' count: 3"

# Sort the deck by rank
deck.sort(by="rank")
print("Sorted deck:")
for card in deck.get_cards():
    print(card)
```

## Additional Features

- **Generic Type Parameter:**  
  The class is generic with one type parameter:
  - [`_CardT`](Types#_CardT): The type of card to use in the deck
  This allows for type-safe deck implementations with custom card types.

- **Method Chaining:**  
  Most methods return the deck instance, allowing for method chaining:
  ```python
  deck = CustomDeck().shuffle().sort(by="rank").draw(2)
  ```
