Made by Chibi1234 an intermediate card creator.

Step 1. Finding the folder

Navigate to your Metastone Install folder located in C:\Users\(Your name here)\AppData\Local\Metastone (Some cases the folder will be placed elsewhere depending on the installation)

Open the folder ''Cards'' and create a folder named whatever you want (I suggest something like ''Custom'' but that's up to you to decide.)

Step 2. Card creation basics

Every card must be a .json file as of Metastone's current version. You can edit .json files with any text editor but it's recommended to use Notepad++ since it's free, and it works well with Metastone.

Step 2-1. Creating a minion

First lets take a look at an already made card to understand the basics of a minion.

	{
		"name": "Wisp",
		"id": "minion_wisp",
		"type": "MINION",
		"rarity": "COMMON",
		"heroClass": "ANY",
		"baseManaCost": 0,
		"baseAttack": 1,
		"baseHp": 1,
		"set": "CLASSIC",
		"fileFormatVersion": 1
	}

This is the file of a Wisp minion card. This is all fairly self-explanatory, but let's go over it.
`"name"` symbolizes the name that is shown in-game.  
`"id"` is a unique identifier for the card. It's recommended that the file name match the id, since no card can have the same id.  
`"type"` tells the game which type of card this card is. The current choices are `"MINION"`, `"SPELL"`, `"CHOOSE_ONE"`, `"HERO_POWER"`, and `"HERO"` cards.  
`"rarity"` sets the rarity of the card. There are 5 rarities to choose from `"FREE"`, `"COMMON"`, `"RARE"`, `"EPIC"`, and `"LEGENDARY"`.  
`"heroClass"` tells the game which class this card belongs to. `"DRUID"`, `"HUNTER"`, `"MAGE"`, `"PALADIN"`, `"PRIEST"`, `"ROGUE"`, `"SHAMAN"`, `"WARLOCK"`, `"WARRIOR"`, or, if neutral, `"ANY"`.  
`"baseManaCost"` is the amount of Mana the card would cost without any modifiers.  
`"baseAttack"` is the amount of Attack the card would have without any modifiers.  
`"baseHp"` is the amount of Health the card would have without any modifiers.  
`"set"` is the Set the card will belong to in the Deck Builder. So far there are 5 Sets: `"CLASSIC"`, `"NAXXRAMAS"`, `"BLACKROCK_MOUNTAIN"`, `"THE_GRAND_TOURNAMENT"`, and `"CUSTOM"`. `"CUSTOM"` is recommended for custom cards, as it makes it easier to see all of them in the Deck Builder.  
`"fileFormatVersion"` should be set to 1. This sets how the file is read by Metastone.

These fields can be in any order, and there are also some other fields as well. For example:
`"race"` sets the Race of the card. There are so far `"BEAST"`, `"DEMON"`, `"MURLOC"`, and `"PIRATE"` races, but you can certainly add your own or remove the entire line to set a card to no race.
`"collectible": true` makes the card will be visible in the Deck Builder. The default is to set a card as collectible.  
`"description"` sets the description which the card has under its name in-game. Note: Writing taunt in the description field wont make the card a Taunt card. Do add Taunt, you would need to add

	"attributes": {  
		"TAUNT": true"  
	}  

to the card. There are a number of different attributes that can be added to the card.

There are a few more but those are really advanced like the `"options"`, and we can leave that for a more advanced tutorial.

Step 2-2. Creating a spell

First lets take a look at a simple spell, Fireball.

	{
		"name": "Fireball",
		"description": "Deal 6 damage.",
		"id": "spell_fireball",
		"type": "SPELL",
		"rarity": "FREE",
		"heroClass": "MAGE",
		"baseManaCost": 4,
		"targetSelection": "ANY",
		"spell": {
			"class": "DamageSpell",
			"value": 6
		},
		"set": "CLASSIC",
		"fileFormatVersion": 1
	}

Here we see the `"spell"` function which is used to trigger a set of events. In this case `"DamageSpell"`, which is a spell that does damage. Since it has a `"value"` of 6, it will deal 6 damage to anything it targets.  
Spells also contain a `"targetSelection"` to tell it what characters should be able to be targeted. `"ANY"` means that any character can be targeted. Some other choices might be `"FRIENDLY_CHARACTERS"`, `"ENEMY_MINIONS"`, "`HEROES"`, or, if the spell doesn't target, "NONE".
If a spell has no `"targetSelection"`, you can add a `"target"` to the spell, similar to the `targetSelection`.
Each `"spell"` requires at a bare minimum the `"class"` listed in it, or else the card won't know which spell to cast! There are a lot of different spells to cast, so for now, it might be better to use 

Now lets take a look at a more advanced spell, Far Sight.

	{
		"targetSelection": "NONE",
		"id": "spell_far_sight",
		"name": "Far Sight",
		"description": "Draw a card. That card costs (3) less.",
		"spell": {
			"class": "DrawCardAndDoSomethingSpell",
			"value": 1,
			"spell": {
				"class": "ModifyAttributeSpell",
				"attribute": "MANA_COST_MODIFIER",
				"value": -3
			}
		},
		"type": "SPELL",
		"heroClass": "SHAMAN",
		"rarity": "EPIC",
		"baseManaCost": 3,
		"collectible": true,
		"set": "CLASSIC",
		"fileFormatVersion": 1
	}

Here we can see the "spell" function being used again but by a more advanced spell. This time it's activating the very fittingly named `"DrawCardAndDoSomethingSpell"`. This spell draws one card and then casts a second spell on the card that reduces the cards Mana cost by three.

Step 3. Enjoy

The last thing you have to do now is to launch Metastone.


Notes:

`set`, `race`, `rarity`, `targetSelection`, and a few others must have an uppercase answer. For example, you cant have `"set": "Classic"`. It will not work. You will need to do `"set": "CLASSIC"` instead.

You must restart Metastone for any added cards to appear if you had it open while making new cards.

If you encounter a problem where when you start Metastone with something like ''Failed invoking method,'' I suggest you remove the custom cards you have made since the last launch of the Metastone application, put them back in small batches or 1 by 1, and restart Metastone. Do that a while until you encounter the error again. Check the previously added card and check for problems. This should fix most of your ''Failed invoking method'' problems. 

As said by demilich, ''card format is subject to change; cards you create now may not work in future versions,'' so be warned.

If you want help with anything I'm always willing to help! If you're looking to make advanced cards, look to copy a card that is similar to the card you'd like to add.