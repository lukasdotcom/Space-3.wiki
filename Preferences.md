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
	"brake": -500,
	"bullet": {
		"color" : {
			"alpha": 1,
			"blue": 0.5,
			"green" : 0.5,
			"red" : 1
		},
		"speed": 700
	},
	"color" : {
		"alpha": 1,
		"blue": 0,
		"green" : 0,
		"red" : 1
	},
	"events": [

	],
	"reload": 1200,
	"reloadConsistency": 100,
	"rotation": 1.7
},
"global": {
	"backgroundColor" : {
		"blue": 0.1,
		"green" : 0.1,
		"red" : 0.1
	},
	"bannedSpawnEnemy": [
		[
			200,
			1720,
			200,
			880
		]
	],
	"bannedSpawnPlayer": [
		[
			0,
			400,
			0,
			1080
		],
		[
			1520,
			1920,
			0,
			1080
		],
		[
			0,
			1920,
			0,
			400
		],
		[
			0,
			1920,
			680,
			1080
		]
	],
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
			],
		}
	],
	"rounds" : {
		"enemyPerRound" : 1,
		"newRound" : 0,
		"startEnemy" : 1
	},
	"friction": 0.2,
	"scale": 1.5,
	"waitAfterDeath": 1
},
"player": {
	"player1" : {
		"abilityReload": 5000,
		"accelerate": 600,
		"brake": -600,
		"bullet": {
			"color" : {
				"alpha": 1,
				"blue": 1,
				"green" : 1,
				"red" : 1
			},
			"speed": 700
		},
		"color" : {
			"alpha": 1,
			"blue": 1,
			"green" : 0,
			"red" : 0
		},
		"controls" : {
			"accelerate" : 16777232,
			"brake" : 16777234,
			"right" : 16777233,
			"left" : 16777231,
			"shoot" : 32,
			"ability" : 65
		},
		"events" : [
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
							"self",
							"bullet",
							"speed"
						],
						"time": 2000,
						"type": "set",
						"value": 1500
					},
					{
						"path": [
							"self",
							"color",
							"green"
						],
						"time": 2000,
						"type": "change",
						"value": 0.2
					},
					{
						"path": [
							"self",
							"color",
							"green"
						],
						"time": 5000,
						"type": "change",
						"value": 0.2
					}
				]
			}
		],,
		"noEnemySpawnRadius": 300,
		"reload": 1000,
		"respawn": true,
		"rotation": 2
	}
],
"version": "0.5.0"
} 
```
## Enemy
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
* accelerate is how fast the enemy can accelerate.
* brake is how fast the enemy can fly in reverse.
* bullet has 2 entries one is color and the other speed. Color is the color of the bullet and is explained [here](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#color), and speed is just how fast the bullet is.
* color is for the color of the enemy and is explained [here](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#color).
* Events, this is used for the enemy events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* reload is how fast the enemy can shoot in milliseconds.
* reloadConsistency is how much the enemy shooting can vary by ±. Ex if this were 100 than the reloading would vary by ±100 milliseconds.
* rotation is how fast the enemy can turn in radians per second.
## Global
* backgroundColor is the color of the background and is explained [here](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#color) just ignore the section about alpha.
### bannedSpawn
This has 2 types bannedSpawnEnemy for the enemy and bannedSpawnPlayer for the player
```
[[200, 1720, 200, 880]]
```
This is used to ban a certain area where the enemy/player can not spawn in. You do this by putting an element into the list. Each element is ran through and banned for the enemy to spawn in. The area is calculated by using the first 2 numbers as the x coordinates of the rectangle and the other 2 as the y coordinates. So in this example the area blocked from spawning will be a rectangle with the coordinates (200, 200), (200, 880), (1720, 880), and (1720, 200). Note the coordinate size is 1920 by 1080 and (0, 0) is the top left corner.
Now back to the global characteristics
* events is used for global events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* friction is how much friction the game has. This value is how much the speed of the enemy/player is lowered every second. Ex if this were 0.2 then every second the enemy/player's speed would be lowered to 0.2 times what it was at the start(If the enemy/player is not accelerating or braking).
### Rounds
Rounds has a few characteristics that are used to customize rounds.
* enemyPerRound is how many new enemies come every round
* newRound is the threshold for when a new round is started. Ex if it is 2 then when there are 2 or less enemies a new round is started. Warning this is only checked when an enemy is killed.
* startEnemy is the amount of enemies the game starts of with.
Now back to the global characteristics
* scale is the size of all elements in the game.
* waitAfterDeath is how long the game waits after the players death to return to the main menu.
## Player
Player is a dictionary filled with individual players which are all an entry in the dictionary like shown below with 2 example players. The inside of those dictionaries are the stats of that player which are explained below
```
"player" : {
	"player1" : {}
	"player2" : {}
}
```
### Stats
* abilityReload is how long it takes before the player can use an ability. Abilities will start an event for help on how to use abilities go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events)
* accelerate is how fast the player can accelerate.
* brake is how fast the player can fly in reverse.
* bullet has 2 entries one is color and the other speed. Color is the color of the bullet and is explained [here](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#color), and speed is just how fast the bullet is.
* color is for the color of the player and is explained [here](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#color).
* controls is used to edit controls each entry in the dictionary is the control category with the scancode of the key after that for a list of scancodes go to the [godot wiki](https://docs.godotengine.org/en/3.4/classes/class_%40globalscope.html#enum-globalscope-keylist). This is a list of all the different control names:
	* accelerate is the key to go forwards.
	* brake is the key to go backwards.
	* right is the key for turning right.
	* left is the key for turning left.
	* shoot is the key used for shooting.
	* ability is the key used to activate the ability.
* Events, this is used for the player events for details about this go to [Events](https://github.com/Lukasdotcom/Space-3/wiki/Preferences#events).
* noEnemySpawnRadius is how far away the enemy has t be from that player to spawn.
* reload is how fast the player can shoot in milliseconds.
* respawn is if the player will respawn when all enemies are dead and a new round is started this does nothing when there is only one player.
* rotation is how fast the player can turn in radians per second.
## Events
```
"events": [
	{
		"name": "ability",
		"stats": [
			{
				"path": [
					"enemy",
					"reload"
				],
				"time": 2000,
				"type": "set",
				"value": 500
			},
			{
				"path": [
					"self",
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
* path is just the path that is used to change the attribute. As an example the example below it would change the player reload attribute. self can be used as a shortcut to only change the stat of the player/enemy that caused the event. This only works on player or enemy events.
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
* spawn event which is triggered when a player spawns.
* wallBounce event which is triggered when the player bounces of the wall.
## Color
```
"color" : {
	"alpha": 1,
	"blue": 0.5,
	"green" : 0.5,
	"red" : 1
}
```
Color is the color of the object it is in. Color should like like the example above with the one exception of the global backgroundColor which does not have alpha.
* alpha is how translucent the color is. 0 is transparent and 1 opaque. 
* blue, green, and red are used together to create the rgb color of your choice. These values should be from 0 to 1 with 0 being none of that color and 1 being all of that color. For some examples of colors go to the [Godot user guide](https://docs.godotengine.org/en/stable/classes/class_color.html#constants) and look under constants.
***
Note: Last updated for v0.5.2