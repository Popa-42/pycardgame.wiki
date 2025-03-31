Welcome to the PyCardGame documentation wiki. This resource is designed to help
you understand and use PyCardGame—a base library for creating card games in
Python.

## Overview

PyCardGame provides the essential components to build customizable card games.
The library is built around a few core concepts:

- **Generic Base Classes:**  
  The library provides generic base classes that can be used to create custom card games:
  - [`GenericCard`](GenericCard): Base class for playing cards
  - [`GenericDeck`](GenericDeck): Base class for card decks
  - [`GenericPlayer`](GenericPlayer): Base class for game players
  - [`GenericGame`](GenericGame): Base class for card games

- **Preset Implementations:**  
  The library includes preset implementations for common card games:
  - **Poker:** Standard 52-card deck implementation with poker-specific features
  - More implementations will follow

## Getting Started

Install the package using pip:

```bash
pip install -i https://test.pypi.org/simple/ pycardgame
```

## Usage

### Generic Base Classes

The library provides generic base classes that can be used to create custom card
games:

- [`GenericCard`](GenericCard): Base class for playing cards
- [`GenericDeck`](GenericDeck): Base class for card decks
- [`GenericPlayer`](GenericPlayer): Base class for game players
- [`GenericGame`](GenericGame): Base class for card games

These classes are generic and can be used to create any type of card game. They
provide methods for managing cards, decks, players, and game logic. The generic
classes are designed to be flexible and extensible, allowing you to create
custom card games with different rules and mechanics.

For a detailed explanation of each class, please refer to our
[Wiki](https://github.com/Popa-42/pycardgame/wiki).

### Preset Implementations

The library includes preset implementations for common card games:

#### Poker

- `PokerCard`: Standard playing card implementation
- `PokerDeck`: Standard 52-card deck implementation
- `PokerPlayer`: Player implementation for poker-style games
- `PokerGame`: Game implementation for poker-style games

> [!NOTE]
> More implementations will follow.

### Examples

#### Using Preset Classes

```python
from pycardgame import PokerCard, PokerDeck, PokerPlayer, PokerGame

# Create cards
ace_hearts = PokerCard("Ace", "Hearts")
king_spades = PokerCard("King", "Spades")

# Create a deck
deck = PokerDeck().shuffle()
print(deck)  # Output: Deck of 52 cards

# Create players
player1 = PokerPlayer("Alice")
player2 = PokerPlayer("Bob")

# Create a game
game = PokerGame(0, player1, player2)
game.deal_initial_cards()

# Compare cards
print(ace_hearts > king_spades)  # Output: True (Spades > Hearts)
```

#### Creating Custom Card Games

```python
from pycardgame import GenericCard, GenericDeck, GenericPlayer, GenericGame

# Define a new type of card
class CustomCard(GenericCard):
    RANKS = ["1", "2", "3"]
    SUITS = ["Red", "Blue", "Green"]

# Use custom cards
card1 = CustomCard("1", "Red")
card2 = CustomCard("2", "Blue")

# Create a custom deck class
class CustomDeck(GenericDeck[CustomCard]):
    pass

# Create a deck and add the predefined cards from above
deck = CustomDeck()
deck.add(card1, card2)

# Create a custom player class
class CustomPlayer(GenericPlayer[CustomCard]):
    pass

# Create some new players
player1 = CustomPlayer("Alice")
player2 = CustomPlayer("Bob")

# Create a custom game class
class CustomGame(GenericGame[CustomCard]):
    def __init__(self, deck=None, discard_pile=None, trump=None, hand_size=4,
                 starting_player_index=0, *players):
        super().__init__(CustomCard, CustomDeck, deck, discard_pile, trump,
                         hand_size, starting_player_index, *players)

    def play_round(self):
        # Some custom game logic
        current = self.get_current_player()
        self.play(current, current.play_card(self.get_current_player().hand[0])[0])

# ...and use the newly created classes
game = CustomGame(deck.shuffle(), None, "Red", 3, 0, player1, player2)
game.deal_initial_cards()
game.play_round()
```

## Project Structure

The repository is organized into several key files:

- `base.py`:
  Contains the core implementations of the [GenericCard](GenericCard) and
  [GenericDeck](GenericDeck) classes. These classes handle the creation and
  management of individual cards and full decks.
- `game.py`:
  Implements the [GenericPlayer](GenericPlayer) and [GenericGame](GenericGame)
  classes. These facilitate game mechanics such as dealing cards, playing turns,
  and scoring.
- `presets.py`:
  Provides preset implementations for common card games, such as poker.
- `types.py`:
  Provides several type aliases for suits and ranks using e.g. Python's Literal
  types, ensuring type safety throughout the package.

## Contributing

Contributions are welcome. Please review the contribution guidelines under
[CONTRIBUTING](CONTRIBUTING) before submitting any changes. If you encounter any
issues or have suggestions for improvements, feel free to open an issue on the
repository.

## License

This project is licensed under the GNU General Public License v3.0. For more
details, refer to the [LICENSE](LICENSE) file included in the repository.

---

For more detailed information on the library's classes, methods, and usage,
refer to the individual documentation pages for the [GenericCard](GenericCard),
[GenericDeck](GenericDeck), [GenericPlayer](GenericPlayer), and
[GenericGame](GenericGame) classes. These pages provide in-depth explanations
and examples to help you leverage PyCardGame effectively in your projects.
