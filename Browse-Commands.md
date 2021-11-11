# Summary
The application commands `/browse official pack name:[name]`, `/browse official set name:[name]`, `/browse unofficial pack name:[name]`, and `/browse unofficial set name:[name]` are used to browse cards by their collection. If more than one result is found for the name that is queried, a select menu will appear to allow the user to choose their intended collection result. If a single result is found or after a selection is made, that collection result will be returned with a pair of buttons that can be used to navigate between all of the cards in the collection. After the interaction timeout is reached, these buttons will be removed and the most recently viewed card result will remain static within the channel in which the collection was queried.

# Semantics
Cerebro utilizes the following terminology for browse commands:
* `official` — Any collection that has been officially released by Fantasy Flight Games.
* `pack` — An official product or unofficial creation that is comprised of one or more sets and any number of cards that do not belong to a set, such as `Campaign Expansion`, `Hero Pack`, or `Scenario Pack`.
* `set` — A named group of cards, such as `Hero Set`, `Modular Set`, `Nemesis Set`, or `Villain Set`.
* `unofficial` — Any collection that has been created by a member of the Marvel Champions community with no affiliation to Fantasy Flight Games.

# Querying
There are four application commands that allow users to browse cards by their collection:
* `/browse official pack name:[name]`
* `/browse official set name:[name]`
* `/browse unofficial pack name:[name]`
* `/browse unofficial set name:[name]`

The `official`/`unofficial` flag denotes the origin of the collection being queried, the `pack`/`set` flag denotes the type of the collection being queried, and the `name` parameter specifies the name of the collection being queried.