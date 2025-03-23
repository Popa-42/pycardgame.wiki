The `Deck` class represents a collection of [`Card`](Card) objects and serves as
the backbone for managing a complete deck of cards in PyCardGame. It provides
methods for creating a standard deck, shuffling, drawing, adding, removing, and
sorting cards—facilitating various game mechanics.

## Overview

- **Purpose:**  
  The `Deck` class encapsulates a full set of playing cards. It can
  automatically generate a standard deck using the available ranks and suits
  defined in the [`Card`](Card) class or accept a custom list of cards. It
  supports operations like shuffling, drawing, and sorting, making it a core
  component in card game implementations.
- **Usage**:  
  Typically used in games to manage the lifecycle of cards, the deck allows for
  resetting, reordering, and drawing cards as the game progresses. Many methods
  return the deck instance (`self`), which enables method chaining.

## Attributes

- **Instance Attributes:**
  - **`cards`**: `list[`[`Card`](Card)`]` — A list containing the [`Card`](Card)
    objects that make up the deck. When no initial cards are provided, a
    standard deck is generated based on all combinations of the
    [ranks](Card#rank_names) and [suits](Card#suit_names) defined in the
    [`Card`](Card) class.

## Methods

### Constructor

- <a name="__init__"/>**`__init__(self, cards=None)`**  
  Creates a new deck instance.

  - **Parameters:**  
    - **`cards`**: `list[`[`Card`](Card)`]` (optional) — A custom list of
      [`Card`](Card) objects. If omitted, a full deck is created using the
      [`reset()`](#reset) method.

### Deck Management Methods

- <a name="reset"/>**`reset(self)`**  
  Creates a full deck by iterating over every combination of suit and rank from
  the [`Card`](Card) class, then sorts the deck.

  - **Returns:** `Deck` — The deck instance.

- <a name="shuffle"/>**`shuffle(self)`**  
  Randomly shuffles the cards in the deck.

  - **Returns:** `Deck` — The deck instance.

- <a name="draw"/>**`draw(self, n=1)`**  
  Draws `n` cards from the top of the deck.

  - **Parameters:**  
    - **`count`**: `int` (optional) — The number of cards to draw. Defaults to
      `1`.
  - **Returns:** `list[`[`Card`](Card)`]` — A list of drawn cards.

- <a name="add"/>**`add(self, *cards)`**  
  Adds one or more cards to the bottom of the deck.

  - **Parameters:**  
    - **`*cards`**: [`Card`](Card) — The cards to be added to the deck.
  - **Returns:** `Deck` — The deck instance.

- <a name="remove"/>**`remove(self, *cards)`**  
  Removes one or more cards from the deck.

  - **Parameters:**  
    - **`*cards`**: [`Card`](Card) — The cards to be removed from the deck.
      Raises a `ValueError` if any card is not found in the deck.
  - **Returns:** `Deck` — The deck instance.

- <a name="count"/>**`count(self, card)`**  
  Counts the number of occurrences of a specific card, rank, or suit in the
  deck.

  - **Parameters:**  
    - **`card`**:
      [`Card`](Card)`|`[`Rank`](Types#Rank)`|`[`Suit`](Types#Suit)`| str` —
      Either a card instance,  a rank (as a `string`), or a suit (as a
      `string`). Raises a `ValueError` if the given card is not a valid card
      instance, rank, or suit.
  - **Returns:** `int` — The number of occurrences of the specified card, rank,
    or suit in the deck.

- <a name="get_index"/>**`get_index(self, card)`**  
  Returns the indices of all occurrences of a given card in the deck.

  - **Parameters:**  
    - **`card`**: [`Card`](Card) — The card to search for in the deck.
  - **Returns:** `list[int]` — A list of indices where the card is found. If the
    card is not found, an empty list is returned.

- <a name="get_cards"/>**`get_cards(self)`**  
  Retrieves the entire list of cards in the deck.

  - **Returns:** `list[`[`Card`](Card)`]` — A list of all cards in the deck.

- <a name="get_top_card"/>**`get_top_card(self)`**  
  Returns the card at the top of the deck without removing it.

  - **Returns:** [`Card`](Card)`| None` — The top card of the deck if the deck
    is not empty; otherwise, `None`.

### Sorting and Special Methods

- <a name="sort"/>**`sort(self, by="suit")`**  
  Sorts the deck according to the specified criterion.

  - **Parameters:**  
    - `by`: `"suit" | "rank"` (optional) — The sorting criterion. Can be
      `"suit"` or `"rank"`. Defaults to `"suit"`. Raises a `ValueError` if an
      invalid criterion is provided.
  - **Returns:** `Deck` — The sorted deck instance.

- <a name="__getitem__"/>**`__getitem__(self, key)`**  
  Enables indexing into the deck to retrieve a specific card.

- <a name="__len__"/>**`__len__(self)`**  
  Returns the total number of cards in the deck.

- <a name="__iter__"/>**`__iter__(self)`**  
  Allows iteration over the cards in the deck.

- <a name="__str__"/>**`__str__(self)`**  
  Provides a user-friendly string representation of the deck, including the card
  count and top card information.

- <a name="__repr__"/>**`__repr__(self)`**  
  Returns an unambiguous representation of the deck for debugging purposes.

## Usage Example

Below is an example demonstrating the basic usage of the `Deck` class in
PyCardGame:

```python
from pycardgame import Deck, Card

# Create a new deck and shuffle it
deck = Deck().shuffle()
print(deck)  # Example output: "Deck of 52 cards. Top card: Ace of Spades"

# Draw two cards from the deck
drawn_cards = deck.draw(2)
print("Drawn cards:")
for card in drawn_cards:
    print(card)  # Example outputs: "Ace of Spades", "King of Diamonds"

# Add one of the drawn cards back to the deck
deck.add(drawn_cards[0])
print("Deck after adding a card back:")
print(deck)  # Example output: "Deck of 51 cards. Top card: 6 of Clubs"

# Count occurrences of a specific rank and suit in the deck
ace_count = deck.count("Ace")
hearts_count = deck.count("Hearts")
print(f"Ace count: {ace_count}, Hearts count: {hearts_count}")
# Example output: "Ace count: 4, Hearts count: 13"

# Sort the deck by rank
deck.sort(by="rank")
print("Sorted deck:")
for card in deck.get_cards():
    print(card)
```

## Customization

The `Deck` class leverages the definitions provided in the [`Card`](Card)
class. Modifications to [`Card.suit_names`](Card#suit_names) or
[`Card.rank_names`](Card#rank_names) will affect the composition of a standard
deck created via the [`reset()`](#reset) method.
