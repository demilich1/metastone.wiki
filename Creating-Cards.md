Made by Chibi1234 an intermediate card creator.

Step 1. Finding the folder

Navigate to your Metastone Install folder located in C:\Users\(Your name here)\AppData\Local\Metastone (Some cases the folder will be placed elsewhere depending on the installation)

Open the folder ''Cards'' and create a folder named whatever you want (I suggest something like ''Custom'' but thats up to you to decide)

Step 2. Card creation basics

Every card must be a .json file as of Metastone's current version. You can edit .json files with about any program ever but its recommended to use Notepad+ since its free and it works really well with Metastone as of now.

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

This is the file of a Wisp. You could probably understand just about anything just by observing it but im gonna explain them anyways.
"name": "Wisp" symbolizes the name that is shown in-game.
"id": "minion_wisp" the Id of a minion *Note the file name should always be the same as the ID.
"type": "MINION" says to the game which type of card this card is.
"rarity": "COMMON" sets the rarity of the card. There are 4 rarities so far. Common, Rare, Epic and Legendary.
"heroClass": "ANY" tells the game which class this card is accesible to.
"baseManaCost": 0 tells the game the cost of the card
"baseAttack": 1, Sets the attack value.
"baseHp": 1, Sets the health value.
"set": "CLASSIC" sets the Set the card will be displayed in, in the Deck Builder. So far there are 5 Sets. Classic, Naxxramas, Blackrock_mountain, The_grand_tournament and Custom. Custom is recommended for Custom cards. It will make it easier to see all the custom cards in the Deck Builder.
"fileFormatVersion": 1 honestly i have no idea and im waiting for someone like Webadict or demilich1 to explain this one.

There are also some others for ex:
"race": "BEAST" sets the Race of the card. There are so far Beast, Demon, Murloc and Pirate. You can remove the entire line to set a card to normal race.
"collectible": true Says if the card will be visible in the Deck Builde
"description": "Taunt." sets the description which the card has under its name in-game. Note: writing taunt in the description field wont make the card a Taunt card.

There are alot more but those are really advanced like the "options" one but im leaving that to explain to someone smarter than me.

Step 2-2. Creating a spell

First lets take a look at a common spell, Fireball.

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

Here we see the "spell" function which is used to trigger a set of events in this case DamageSpell.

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

Here we can see the "spell" function being used again but by a more advanced extent. This time its triggering the very fittingly named "DrawCardAndDoSomethingSpell" function.

Step 3. Enjoy

The last thing you have to do now is to launch Metastone.


Notes:

Set, Race, Rarity etc must have an uppercase answer. For ex you cant have "set": "Classic". It wont just work. You are gonna need to do "set": "CLASSIC" instead.

You must restart metastone for custom cards to appear if you had it on while making new cards.

If you encounter a problem where when you start metastone it says something like ''Failed invoking method'' i advice you to take out all the custom cards you have made since the last launch of the Metastone application and slowly take them back in 1 by 1 starting the game each time. Do that a while until you encounter the error again. Check the previously added card and check for problems. This is how i fixed most of my ''Failed invoking method'' problems. 

As said by demilich ''the card format is subject to change; cards you create now may not work in future versions''

If you want help with anything im always willing to help! Always remember im a bit too stupid to make really advanced cards.