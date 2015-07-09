# Game Design Document

## Story
The chuzzies are 
	X is in prison, he wants to get away from police but everytime he tries to do that, they catch him. He discovers that only way to get away from police is to leave the country.
Gameplay
The goal of the game is freedom. Obstacles are cops, humans, vehicles, buildings, pits and animals.  	

## Mindset
	Player is aggressive , powerful, nervous and hurried. We provoke all these emotions with the help of obstacles and cops. 

## Screens
Title Screen
	a. Catch me if you can, Start Game, How to Play,
Map Select
Game
Inventory
Assessment / Next Level
End Credits
(example)
Controls
	Controls will be direction buttons(forward, backward), action buttons(Jump and Fire).
Mechanics
	Are there any interesting mechanics? If so, how are you going to accomplish them? Physics, algorithms, etc.

## Level Design
(coming in v2)

## Themes
Forest
Mood
Dark, calm, foreboding
Objects
Ambient
Fireflies
Beams of moonlight
Tall grass
Interactive
Wolves
Goblins
Rocks
Castle
Mood
Dangerous, tense, active
Objects
Ambient
Rodents
Torches
Suits of armor
Interactive
Guards
Giant rats
Chests
(example)

## Game Flow
Player starts in forest
Pond to the left, must move right
To the right is a hill, player jumps to traverse it (“jump” taught)
Player encounters castle - door’s shut and locked
There’s a window within jump height, and a rock on the ground
Player picks up rock and throws at glass (“throw” taught)
… etc.
(example)

## Development
Abstract Classes / Components
?

Derived Classes / Component Compositions
?

## Graphic Style
What kinds of colors will you be using? Do you have a limited palette to work with? A post-processed HSV map/image? Consistency is key for immersion.

What kind of graphic style are you going for? Cartoony? Pixel-y? Cute? How, specifically? Solid, thick outlines with flat hues? Non-black outlines with limited tints/shades? Emphasize smooth curvatures over sharp angles? Describe a set of general rules depicting your style here.

	Well-designed feedback, both good (e.g. leveling up) and bad (e.g. being hit), are great for teaching the player how to play through trial and error, instead of scripting a lengthy tutorial. What kind of visual feedback are you going to use to let the player know they’re interacting with something? That they *can* interact with something?

## Graphics Needed
Characters
Human-like
Goblin (idle, walking, throwing)
Guard (idle, walking, stabbing)
Prisoner (walking, running)
Other
Wolf (idle, walking, running)
Giant Rat (idle, scurrying)
Blocks
Dirt
Dirt/Grass
Stone Block
Stone Bricks
Tiled Floor
Weathered Stone Block
Weathered Stone Bricks
Ambient
Tall Grass
Rodent (idle, scurrying)
Torch
Armored Suit
Chains (matching Weathered Stone Bricks)
Blood stains (matching Weathered Stone Bricks)
Other
Chest
Door (matching Stone Bricks)
Gate
Button (matching Weathered Stone Bricks)

## Sounds/Music
	Again, consistency is key. Define that consistency here. What kind of instruments do you want to use in your music? Any particular tempo, key? Influences, genre? Mood?

Stylistically, what kind of sound effects are you looking for? Do you want to exaggerate actions with lengthy, cartoony sounds (e.g. mario’s jump), or use just enough to let the player know something happened (e.g. mega man’s landing)? Going for realism? You can use the music style as a bit of a reference too.
	
	Remember, auditory feedback should stand out from the music and other sound effects so the player hears it well. Volume, panning, and frequency/pitch are all important aspects to consider in both music and sounds - so plan accordingly!

## Sounds Needed
Effects
Soft Footsteps (dirt floor)
Sharper Footsteps (stone floor)
Soft Landing (low vertical velocity)
Hard Landing (high vertical velocity)
Glass Breaking
Chest Opening
Door Opening

## Music Needed
Slow-paced, nerve-racking “forest” track
Exciting “castle” track
Creepy, slow “dungeon” track
Happy ending credits track
Rick Astley’s hit #1 single “Never Gonna Give You Up”
(example)

## Schedule
? 
