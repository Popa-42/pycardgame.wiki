Welcome to the PyCardGame documentation wiki. This resource is designed to help you understand and use PyCardGame—a base
library for creating card games in Python.

## Overview

PyCardGame provides the essential components to build customizable card games. The library is built around a few core
concepts:

- **Card Class:**  
  Represents individual playing cards with attributes such as rank, suit, and trump status. Cards support comparison
  operations to easily determine their order.

- **Deck Class:**  
  Manages a collection of cards. It includes methods for shuffling, drawing, sorting, and counting cards. The deck can
  be reset to a standard 52-card set.

- **Player and Game Classes:**  
  - The **Player** class encapsulates a game participant’s details, including their hand and score.
  - The **Game** class coordinates gameplay by managing players, dealing cards, and applying game rules such as setting
    a trump suit.

- **Type Definitions:**  
  The library uses type annotations for card suits and ranks, ensuring clarity and consistency in how cards are defined
  and manipulated.

## Getting Started

Install the package using pip:

```bash
pip install -i https://test.pypi.org/simple/ pycardgame
```

## Usage

### [`Card`](Card.md) Class

The [`Card`](Card.md) class represents a single playing card. It includes attributes and methods for getting and setting
rank, suit, and whether the card is a trump card. The class also provides methods for comparing cards based on their
rank and suit.

More details can be found in the [Card documentation](Card.md).

### [`Deck`](Deck.md) Class

The [`Deck`](Deck.md) class represents a collection of [`Card`](Card.md) objects. It includes methods for shuffling,
drawing, adding, and sorting cards. The deck can be reset to a standard 52-card set.

More details in the [Deck documentation](Deck.md).

### [`Player`](Player.md) and [`Game`](Game.md) Classes

The [`Player`](Player.md) class encapsulates a game participant’s details, including their hand and score. The
[`Game`](Game.md) class coordinates gameplay by managing players, dealing cards, applying game rules such as setting a
trump suit, and much more.

More details in the [Player documentation](Player.md) and [Game documentation](Game.md).

### Examples

Below are a few examples to illustrate how to use the library:

#### Creating Cards and a Deck

```python
from pycardgame import Card, Deck

# Create a card and display it
card = Card("Ace", "Spades")
print(card)  # Output: Ace of Spades

# Create a deck, shuffle it, and display the deck
deck = Deck().shuffle()
print(deck)  # Output: Deck of 52 cards (with details about the top card)
```

#### Setting up a Game

```python
from pycardgame import Game, Player

# Create players
player1 = Player("Alice")
player2 = Player("Bob")

# Initialize a game with a specified trump suit and hand size
game = Game("Hearts", 4, player1, player2)
print(game)  # Output: Game of 2 players
```

## Project Structure

The repository is organized into several key files:

> `base.py`:
> Contains the core implementations of the [Card](Card.md) and [Deck](Deck.md) classes. These classes handle the
> creation and management of individual cards and full decks.

> `game.py`:
> Implements the [Player](Player.md) and [Game](Game.md) classes. These facilitate game mechanics such as dealing cards,
> playing turns, and scoring.

> `types.py`:
> Provides several type aliases for suits and ranks using e.g. Python's Literal types, ensuring type safety throughout
> the package.

A screenshot of the project structure is also included in the repository to provide a visual overview.

## Contributing

Contributions are welcome. Please review the contribution guidelines under [CONTRIBUTING.md](CONTRIBUTING.md) before
submitting any changes. If you encounter any issues or have suggestions for improvements, feel free to open an issue on
the repository.

## License

This project is licensed under the GNU General Public License v3.0. For more details, refer to the [LICENSE](LICENSE)
file included in the repository.

---

For more detailed information on the library's classes, methods, and usage, refer to the individual documentation pages
for the [Card](Card.md), [Deck](Deck.md), [Player](Player.md), and [Game](Game.md) classes. These pages provide in-depth
explanations and examples to help you leverage PyCardGame effectively in your projects.
