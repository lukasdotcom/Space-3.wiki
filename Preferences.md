# How to Edit Preferences

This page is a guide on how to edit preferences

Default Preferences
----
These are the default preferences underneath this will be an explanation for each preference and what it does.
**Do not edit the version setting this will cause your preferences to not save.**
```
{
	"enemy": {
		"AI": [
			{
				"action": "accelerate",
				"strength": 1,
				"time": 3000,
				"variance": 100
			},
			{
				"action": "brake",
				"strength": 0,
				"time": 1000,
				"variance": 100
			}
		],
		"accelerate": 500,
		"bannedSpawn": [
			[
				200,
				1720,
				200,
				880
			]
		],
		"brake": -500,
		"bullet": {
			"speed": 700
		},
		"events": [],
		"reload": 1200,
		"reloadConsistency": 100,
		"rotation": 1.7
	},
	"global": {
		"events": [
			{
				"name": "newRound",
				"stats": [
					{
						"path": [
							"global",
							"scale"
						],
						"time": 0,
						"type": "change",
						"value": -0.1
					}
				]
			}
		],
		"friction": 0.2,
		"scale": 1.5,
		"waitAfterDeath": 1
	},
	"player": {
		"abilityReload": 5000,
		"accelerate": 600,
		"brake": -600,
		"bullet": {
			"speed": 700
		},
		"events": [
			{
				"name": "ability",
				"stats": [
					{
						"path": [
							"player",
							"reload"
						],
						"time": 2000,
						"type": "set",
						"value": 500
					},
					{
						"path": [
							"player",
							"bullet",
							"speed"
						],
						"time": 2000,
						"type": "set",
						"value": 1500
					}
				]
			}
		],
		"reload": 1000,
		"rotation": 2
	},
	"version": "0.3.0"
}
```

## Enemy
```
"enemy": {
	"AI": [
		{
		"action": "accelerate",
		"strength": 1,
		"time": 3000,
		"variance": 100}
	],
	"accelerate": 500,
	"bannedSpawn": [
		[200, 1720, 200, 880]
		],
	"brake": -500,
	"bullet": {
		"speed": 700
	},
	"events": [],
	"reload": 1200,
	"reloadConsistency": 100,
	"rotation": 1.7
}
```
### AI
This is used to make the AI for the enemy. This should be a list with dictionaries in it. This list is constantly looped through. To create an action you put a dictionary into the list. The elements in the dictionary should be done like below
```
{"action": "accelerate",
"strength": 1,
"time": 3000,
"variance": 100}
```
* action is the action that the AI should do. The 2 options are brake and accelerate.
* strength is how hard the action should be pressed 1 is full power and 0 is no power.
* time is how long this action should be done in milliseconds.
* variance is by how much the time can vary ±. In the example above the variance is ±100 milliseconds.
### bannedSpawn
```
[[200, 1720, 200, 880]]
```
This is used to ban a certain area where the enemy can not spawn in. You do this by putting an element into the list. Each element is ran through and banned for the enemy to spawn in. The area is calculated by using the first 2 numbers as the x coordinates of the rectangle and the other 2 as the y coordinates. So in this example the area blocked from spawning will be a rectangle with the coordinates (200, 200), (200, 880), (1720, 880), and (1720, 200). Note the coordinate size is 1920 by 1080 and (0, 0) is the top left corner.
### Other entries
* accelerate is how fast the enemy can accelerate.
* brake is how fast the enemy can fly in reverse.
* bullet has one entry in a dictionary that is speed and that is how fast the enemy's bullet is.
* This is used for the enemy events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* reload is how fast the enemy can shoot in milliseconds.
* reloadConsistency is how much the enemy shooting can vary by ±. Ex if this were 100 than the reloading would vary by ±100 milliseconds.
* rotation is how fast the enemy can turn in radians per second.
## Global
```
"global": {
	"events": [],
	"friction": 0.2,
	"scale": 1.5,
	"waitAfterDeath": 1
}
```
### Attributes
* events is used for global events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* friction is how much friction the game has. This value is how much the speed of the enemy/player is lowered every second. Ex if this were 0.2 then every second the enemy/player's speed would be lowered to 0.2 times what it was at the start(If the enemy/player is not accelerating or braking).
* scale is the size of all elements in the game.
* waitAfterDeath is how long the game waits after the players death to return to the main menu.
## Player
```
"player": {
	"abilityReload": 5000,
	"accelerate": 600,
	"brake": -600,
	"bullet": {
		"speed": 700
	},
	"events": [],
	"reload": 1000,
	"rotation": 2
}
```
* abilityReload is how long it takes before the player can use an ability. Abilities will start an event for help on how to use abilities go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events)
* accelerate is how fast the player can accelerate.
* brake is how fast the player can fly in reverse.
* bullet has one entry in a dictionary that is speed and that is how fast the player's bullet is.
* This is used for the player events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* reload is how fast the player can shoot in milliseconds.
* rotation is how fast the player can turn in radians per second.
## Events
```
"events": [
	{
		"name": "ability",
		"stats": [
			{
				"path": [
					"player",
					"reload"
				],
				"time": 2000,
				"type": "set",
				"value": 500
			},
			{
				"path": [
					"player",
					"bullet",
					"speed"
				],
				"time": 2000,
				"type": "set",
				"value": 1500
			}
		]
	}
]
```
### Overview
Events are triggered by their name and category. The name is the first key in the event dictionary and the category is in which dictionary the event is in so enemy, global, or player. For a list of events go to the [list](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#list-of-events). You can put as many entries into the event list as you want.
### How to Style
* name is the name of the event.
The stats entry is another list of dictionaries each dictionary is one attribute that should be changed.
* path is just the path that is used to change the attribute. As an example the example below it would change the player reload attribute.
* time is how long the stat is changed in milliseconds. 0 means that the change is permanent.
* type is how it is changed the 2 options are set and change. Set means that the attribute is set to that value and change means that the attribute is changed by that amount.
* value is the amount to what the attribute is set or changed by. 
```
"path": ["player", "reload"]
```
### List of Events
#### Enemy Events
* death event which is triggered when an enemy dies.
* shoot event which is triggered when an enemy shoots their weapon.
* spawn event which is triggered when an enemy spawns.
* wallBounce event which is triggered when the enemy bounces of the wall.
#### Global Events
* gameStart event which is triggered when the game starts.
* newRound event which is triggered when a new round starts.
#### Player Events
* ability event which is triggered when the player uses their ability.
* shoot event which is triggered when a player shoots their weapon.
* wallBounce event which is triggered when the player bounces of the wall.

***
Note: Last updated for v0.3.1