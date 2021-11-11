## Summary
The application commands `/card official name terms:[terms]` and `/card unofficial name terms:[terms]` are used to query cards by name. The wrapper syntaxes `{{[terms]}}` and `<<[terms]>>` can be used as shorthands for the aforementioned application commands. If more than one result is found for the terms that are queried, a select menu will appear to allow the user to choose their intended card result. If a single result is found or after a selection is made, that card result will be returned with a variety of buttons that can be used to interact with the card result. After the interaction timeout is reached, these buttons will be removed and the card result will remain static within the channel in which it was queried.

## Querying
There are two application commands that allow users to query for card results:
* `/card official name terms:[terms]`
* `/card unofficial name terms:[terms]`

When executed, these commands will query the database for official or unofficial cards — based on the provided flag — whose `Name` and/or `Subname` values match the provided `[terms]`. If a single matching card is found, that card result will be returned immediately. If more than one matching card is found, the user will be presented with a select menu that will allow them to choose the card result which they intended to retrieve.

![Select Menu Collapsed](https://i.imgur.com/xiv5VkE.png)
![Select Menu Expanded](https://i.imgur.com/AK19vI2.png)

When a card result is returned — either as a result of a single match to the provided query or because a selection was made from the select menu — it will look similar to the image below.

![Sample Card Result](https://i.imgur.com/GtKmoM0.png)

## Wrapper Syntax
The two commands described above can be executed using wrapper syntax. A query for official cards by name can be accomplished by wrapping the query terms in two sets of curly brackets — i.e. `{{[terms]}}` — and a query for unofficial cards by name can be accomplished by wrapping the query terms in two sets of angle brackets — i.e. `<<[terms]>>`. By default, Cerebro evaluates all messages posted within channels in which it has visibility for instances of this wrapper syntax — meaning that the wrapper syntax can be used conversationally. An example of this would be `I just finished playing a game with {{Ms. Marvel}} and it was a lot of fun!` — a message that would be evaluated to execute the command `/card official name terms:Ms. Marvel`.

Cerebro is designed to evaluate _all_ instances of the wrapper syntax it discovers. This means that multiple queries can be made within a single message. An example of this would be `{{Spider-Man}}'s hero deck is great. I'm convinced that {{Backflip}} is the best card in the game` — a message that would be evaluated to execute two commands: `/card official name terms:Spider-Man` and `/card official name terms:Backflip`.