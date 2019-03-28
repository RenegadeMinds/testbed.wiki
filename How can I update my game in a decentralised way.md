# How can I update my game in a decentralised way?

Once a blockchain game is running, it's effectively unstoppable. Updating game logic is a normal part of game development, otherwise games run the risk of becoming stagnant.

To update your game, you must be able to update your game's name, e.g. "g/mv", "g/helloworld", "g/tftr", etc. Your game's name can contain update information. 

Inside your game, you should have some update logic. e.g. "if the game version is lower than the minimum game version contained in the latest game name update, then display a mandatory update notice."

Run the following command in xaya-cli:

    xaya-cli name_show g/tftr

It will return a result similar to this:

```json
    {
      "name": "g/tftr",
      "name_encoding": "utf8",
      "value": "{\"g\":{\"tftr\":[{\"o\":50,\"m\":{\"rid\":\"IAWFtULLBNjYhzjkV39ipg\",\"aid\":\"p/DonRinkula\",\"ab\":false}}]}}",
      "value_encoding": "ascii",
      "txid": "b1e2d82fb5b8a70bb499b0f48b2c4656c8004caedc732ace74d50b5dca6cc3eb",
      "vout": 1,
      "address": "CdPCK2yKsHiPTER4W6tthjmpJ8C8ifLJUz",
      "height": 435477,
      "ismine": false
    }
```

The name's value is:


```json
	{
	  "g": {
		"tftr": [
		  {
			"o": 50,
			"m": {
			  "rid": "IAWFtULLBNjYhzjkV39ipg",
			  "aid": "p/DonRinkula",
			  "ab": false
			}
		  }
		]
	  }
	}
```

Game names can contain information just as regular player names. So, consider the following:

```json
	{
	  "g": {
		"mygamename": {
		  "minimumversion": "1.2.3",
		  "newestversion": "2.3.4",
		  "newestrelease": "https://example.com/mygame.zip",
		  "economy": {
			"pricesheet": "https://example.com/prices.xml",
			"itemsheet": "https://example.com/items.xml",
			"deprecatedorobsoletedata": "https://example.com/deprecated.xml"
		  }
		}
	  }
	}
```

Inside your game you could then process that information and decide whether or not to force an update. You could also update the prices of items inside of your store or change the values associated with specific items. 

While it may seem that this isn't truly decentralised, in one way that's true, but in another way, if we know the rules of the game, then this is certainly an acceptable method to keep games up-to-date and fresh with new content. 







