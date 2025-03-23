The `Card` class is the foundation for representing individual playing cards in
PyCardGame. It encapsulates properties such as rank, suit, and trump status, and
supports dynamic attributes through additional keyword arguments.

## Overview

- **Purpose:**  
  Represent a single playing card that can be compared, printed, and manipulated
  within a deck.
- **Usage:**  
  Cards are used to build decks, participate in games, and facilitate card
  comparisons based on their rank, suit, and trump status.

## Attributes

- **Class Attributes:**
  - <a name="rank_names"/>**`rank_names`**: `list[`[`Rank`](Types#Rank)`| str]`
    — A list of rank names in ascending order. Defaults to:
    `["2", "3", "4", "5", "6", "7", "8", "9", "10", "Jack", "Queen", "King", "Ace"]`
  - <a name="suit_names"/>**`suit_names`**: `list[`[`Rank`](Types#Suit)`| str]`
    — A list of suit names in ascending order. Defaults to:
    `["Clubs", "Diamonds", "Hearts", "Spades"]`

- **Instance Attributes:**
  - **`rank`**: `int | None` — The rank of the card, stored as an integer index
    referencing [`rank_names`](#rank_names).
  - **`suit`**: `int | None` — The suit of the card, stored as an integer index
    referencing [`suit_names`](#suit_names).
    **`trump`** — A boolean indicating whether the card is marked as a trump
  - card.
  - Additional attributes can be added via `**kwargs` for extended
    functionality.

> [!WARNING]
> The `rank` and `suit` attributes are stored as _**integer indices**_, not
> strings. This allows for efficient comparison and sorting of cards. To access
> the string representation of a card’s rank or suit, the
> [`get_rank`](#get_rank) and [`get_suit`](#get_suit) methods can be used.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, rank, suit, trump=False, **kwargs)`**  
  Creates a new card instance.

  - **Parameters:**  
    - **`rank`**: [`Rank`](Types#Rank)`| int | str | None` — The card’s rank,
      provided either as a string (e.g., `"Ace"`) or an integer index. If the
      given string is not found in [`rank_names`](#rank_names) or the index is
      out of range, a `ValueError` is raised.
    - **`suit`**: [`Suit`](Types#Suit)`| int | str | None` — The card’s suit,
      provided either as a string (e.g., `"Hearts"`) or an integer index. If the
      given string is not found in [`suit_names`](#suit_names) or the index is
      out of range, a `ValueError` is raised.
    - **`trump`**: `bool` (optional) — Whether the card is a trump card.
      Defaults to `False`.
    - **`**kwargs`** — Additional attributes to set on the card.

### Getters and Setters

- <a name="get_suit"/>**`get_suit(self, as_index=False)`**  
  Returns the card’s suit.

  - **Parameters:**  
    - **`as_index`**: `bool` (optional) — If `True`, the suit is returned as an
      integer index; otherwise, as a string.
  - **Returns:** [`Suit`](Types#Suit)`| int | str` — The suit of the card.

- <a name="set_suit"/>**`set_suit(self, suit)`**  
  Sets the card’s suit. Accepts a suit name or an integer index.

  - **Parameters:**  
    - **`suit`**: [`Suit`](Types#Suit)`| int | str` — The suit to set. If the
      given string is not found in [`suit_names`](#suit_names) or the index is
      out of range, a `ValueError` is raised.
  - **Returns:** `Card` — The card instance with the updated suit.

- <a name="get_rank"/>**`get_rank(self, as_index=False)`**  
  Returns the card’s rank.

  - **Parameters:**  
    - **`as_index`**: `bool` (optional) — If `True`, the rank is returned as an
      integer index; otherwise, as a string.
  - **Returns:** [`Rank`](Types#Rank)`| int | str` — The rank of the card.

- <a name="set_rank"/>**`set_rank(self, rank)`**  
  Sets the card’s rank. Accepts a rank name or an integer index.

  - **Parameters:**  
    - **`rank`**: [`Rank`](Types#Rank)`| int | str` — The rank to set. If the
      given string is not found in `rank_names` or the index is out of range, a
      `ValueError` is raised.
  - **Returns:** `Card` — The card instance with the updated rank.

- <a name="get_trump"/>**`get_trump(self)`**  
  Returns whether the card is marked as a trump card.

  - **Returns:** `bool` — `True` if the card is a trump card; otherwise,
    `False`.

### Comparison Operators

The `Card` class implements comparison operators to facilitate card sorting and
evaluation:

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
  Returns an unambiguous representation of the card, including any additional
  attributes.

## Usage Example

Below is a simple example demonstrating how to create and work with `Card`
objects:

```python
from pycardgame import Card

# Create cards using both string and integer parameters
card1 = Card("Ace", "Hearts")
card2 = Card(7, "Diamonds")  # Using an int for rank index ("9" in this case)
card3 = Card("Jack", 0, trump=True)  # Using an integer for suit index ("Clubs")

# Print card information
print(card1)  # Output: Ace of Hearts
print(card2)  # Output: 9 of Diamonds
print(card3)  # Output: Jack of Clubs (trump)

# Compare cards
print(card1 < card2)  # Output: False (suit is prioritized)
print(card1 > card3)  # Output: False (trump is prioritized)

# Set and check trump status
card2.set_trump(True)
print(card2)  # Output: 9 of Diamonds (trump)
```

### Customizing Cards

If your card game has different suits or ranks, you can customize the `Card`
class by modifying the [`rank_names`](#rank_names) and
[`suit_names`](#suit_names) class attributes. Even if you for example only want
to use a subset of the default suits or ranks, you simply need to redefine these
lists.

In the following example, we create a custom [deck of cards](Deck) with suits
named "Cups", "Golds", "Clubs", and "Swords", and ranks from 7 to 10 followed by
"Esquire", "Knight", "King", and "Ace":

```python
from pycardgame import Card, Deck

Card.suit_names = ["Cups", "Golds", "Clubs", "Swords"]
Card.rank_names = ["7", "8", "9", "10", "Esquire", "Knight", "King", "Ace"]

deck = Deck()
print(deck[0])  # Output: 7 of Cups
```

> [!NOTE]
> Because the [`rank_names`](#rank_names) and [`suit_names`](#suit_names)
> attributes are class-level attributes, they affect all instances of the `Card`
> class. This even means that when you create a new [`Deck`](Deck), the cards in
> that deck will use the custom suits and ranks.

## Additional Features

- **Dynamic Attributes:**  
  Any extra attributes passed via `**kwargs` in the constructor are stored on
  the card instance. This allows for extended functionality without modifying
  the core class.
- **Built-in Comparisons:**  
  Implementing rich comparison methods allows cards to be easily sorted or
  compared, particularly useful when managing decks and determining game rules.
