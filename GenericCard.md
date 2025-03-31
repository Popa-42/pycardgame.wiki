The `GenericCard` class is the foundation for representing individual playing
cards in PyCardGame. It is a generic base class that can be used to create
custom card types with different ranks and suits. It encapsulates properties
such as rank, suit, and trump status.

## Overview

- **Purpose:**  
  Represent a single playing card that can be compared, printed, and manipulated
  within a deck.
- **Usage:**  
  Cards are used to build decks, participate in games, and facilitate card
  comparisons based on their rank, suit, and trump status.

## Attributes

- **Class Attributes:**
  - <a name="RANKS"/>**`RANKS`**: `List[`[`_RankT`](Types#_RankT)`]` — A list of
    rank names in ascending order. Must be defined by subclasses.
  - <a name="SUITS"/>**`SUITS`**: `List[`[`_SuitT`](Types#_SuitT)`]` — A list of
    suit names in ascending order. Must be defined by subclasses.

- **Instance Attributes:**
  - **`rank`**: `Optional[int]` — The rank of the card, stored as an integer
    index referencing [`RANKS`](#RANKS).
  - **`suit`**: `Optional[int]` — The suit of the card, stored as an integer
    index referencing [`SUITS`](#SUITS).
  - **`trump`**: `bool` — A boolean indicating whether the card is marked as a
    trump card.

> [!WARNING]
> The `rank` and `suit` attributes are stored as _**integer indices**_, not
> strings. This allows for efficient comparison and sorting of cards. To access
> the string representation of a card's rank or suit, the
> [`get_rank`](#get_rank) and [`get_suit`](#get_suit) methods can be used.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, rank, suit, trump=False)`**  
  Creates a new card instance.

  - **Parameters:**  
    - **`rank`**: `Optional[Union[`[`_RankT`](Types#_RankT)`, int]]` — The
      card's rank, provided either as a string (e.g., `"Ace"`) or an integer
      index. If the given string is not found in [`RANKS`](#RANKS) or the index
      is out of range, a `ValueError` is raised.
    - **`suit`**: `Optional[Union[`[`_SuitT`](Types#_SuitT)`, int]]` — The
      card's suit, provided either as a string (e.g., `"Hearts"`) or an integer
      index. If the given string is not found in [`SUITS`](#SUITS) or the index
      is out of range, a `ValueError` is raised.
    - **`trump`**: `bool` (optional) — Whether the card is a trump card.
      Defaults to `False`.

### Getters and Setters

- <a name="get_suit"/>**`get_suit(self, as_index=False)`**  
  Returns the card's suit.

  - **Parameters:**  
    - **`as_index`**: `bool` (optional) — If `True`, the suit is returned as an
      integer index; otherwise, as a string.
  - **Returns:** `Optional[Union[`[`_SuitT`](Types#_SuitT)`, int]]` — The suit
    of the card.

- <a name="set_suit"/>**`set_suit(self, suit)`**  
  Sets the card's suit. Accepts a suit name or an integer index.

  - **Parameters:**  
    - **`suit`**: `Optional[Union[`[`_SuitT`](Types#_SuitT)`, int]]` — The suit
      to set. If the given string is not found in [`SUITS`](#SUITS) or the index
      is out of range, a `ValueError` is raised.
  - **Returns:** `GenericCard[`[`_RankT`](Types#_RankT),
    [`_SuitT`](Types#_SuitT)`]` — The card instance with the updated suit.

- <a name="get_rank"/>**`get_rank(self, as_index=False)`**  
  Returns the card's rank.

  - **Parameters:**  
    - **`as_index`**: `bool` (optional) — If `True`, the rank is returned as an
      integer index; otherwise, as a string.
  - **Returns:** `Optional[Union[`[`_RankT`](Types#_RankT)`, int]]` — The rank
    of the card.

- <a name="set_rank"/>**`set_rank(self, rank)`**  
  Sets the card's rank. Accepts a rank name or an integer index.

  - **Parameters:**  
    - **`rank`**: `Optional[Union[`[`_RankT`](Types#_RankT)`, int]]` — The rank
      to set. If the given string is not found in [`RANKS`](#RANKS) or the index
      is out of range, a `ValueError` is raised.
  - **Returns:** `GenericCard[`[`_RankT`](Types#_RankT),
    [`_SuitT`](Types#_SuitT)`]` — The card instance with the updated rank.

- <a name="get_trump"/>**`get_trump(self)`**  
  Returns whether the card is marked as a trump card.

  - **Returns:** `bool` — `True` if the card is a trump card; otherwise,
    `False`.

- <a name="set_trump"/>**`set_trump(self, trump)`**  
  Sets whether the card is a trump card.

  - **Parameters:**  
    - **`trump`**: `bool` — Whether the card is a trump card.
  - **Returns:** `GenericCard[`[`_RankT`](Types#_RankT),
    [`_SuitT`](Types#_SuitT)`]` — The card instance with the updated trump
    status.

### Comparison Operators

The `GenericCard` class implements comparison operators to facilitate card
sorting and evaluation:

- <a name="__lt__"/>**`__lt__(self, other)`**  
  Implements the "less than" comparison.
  - Trump cards are considered higher than non-trump cards.
  - Non-trump cards are compared first by suit (using the index) and then by
    rank.
  - Cards with undefined attributes (`None`) are treated as having a value of
    -1.

- <a name="__eq__"/>**`__eq__(self, other)`**  
  Checks equality based solely on rank and suit.

- Other comparison methods (<a name="__gt__"/>`__gt__`,
  <a name="__le__"/>`__le__`, <a name="__ge__"/>`__ge__`,
  <a name="__ne__"/>`__ne__`) are defined based on the above logic.

### String Representations

- <a name="__str__"/>**`__str__(self)`**  
  Returns a user-friendly string representation of the card, for example:  
  `"Ace of Diamonds (trump)"` if the card is marked as trump.

- <a name="__repr__"/>**`__repr__(self)`**  
  Returns an unambiguous representation of the card.

## Usage Example

Below is a simple example demonstrating how to create and work with
`GenericCard` objects:

```python
from pycardgame import GenericCard

# Define a custom card type
class CustomCard(GenericCard):
    RANKS = ["1", "2", "3"]
    SUITS = ["Red", "Blue", "Green"]

# Create cards using both string and integer parameters
card1 = CustomCard("1", "Red")
card2 = CustomCard(1, "Blue")  # Using an int for rank index ("2" in this case)
card3 = CustomCard("3", 0, trump=True)  # Using an integer for suit index ("Red")

# Print card information
print(card1)  # Output: Red 1
print(card2)  # Output: Blue 2
print(card3)  # Output: Red 3 (trump)

# Compare cards
print(card1 < card2)  # Output: False (suit is prioritized)
print(card1 > card3)  # Output: False (trump is prioritized)

# Set and check trump status
card2.set_trump(True)
print(card2)  # Output: Blue 2 (trump)
```

## Additional Features

- **Generic Type Parameters:**  
  The class is generic with two type parameters:
  - [`_RankT`](Types#_RankT): The type of the card ranks
  - [`_SuitT`](Types#_SuitT): The type of the card suits
  This allows for type-safe card implementations with custom rank and suit
  types.

- **Built-in Comparisons:**  
  Implementing rich comparison methods allows cards to be easily sorted or
  compared, particularly useful when managing decks and determining game rules.
