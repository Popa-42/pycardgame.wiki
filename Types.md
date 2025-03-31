This document give a brief overview of the data types used in the PyCardGame
library. It is intended for developers who are working on the library or
creating custom card games using it.

## Type Aliases

- <a name="_CardT"/>**`_CardT`**: `TypeVar("_CardT", bound="GenericCard")`  
  A type variable representing a card type that is bound to the `GenericCard`
  class.

- <a name="_DeckT"/>**`_DeckT`**: `TypeVar("_DeckT", bound="GenericDeck")`  
  A type variable representing a deck type that is bound to the `GenericDeck`
  class.

- <a name="_PlayerT"/>**`_PlayerT`**: `TypeVar("_PlayerT", bound="GenericPlayer")`  
  A type variable representing a player type that is bound to the
  `GenericPlayer` class.

- <a name="_GameT"/>**`_GameT`**: `TypeVar("_GameT", bound="GenericGame")`  
  A type variable representing a game type that is bound to the `GenericGame`
  class.

- <a name="_RankT"/>**`_RankT`**: `TypeVar("_RankT")`  
  A type variable representing a rank type.

- <a name="_SuitT"/>**`_SuitT`**: `TypeVar("_SuitT")`  
  A type variable representing a suit type.
