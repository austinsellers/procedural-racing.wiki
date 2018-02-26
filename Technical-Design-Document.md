Technical Design Document

## Table of Contents

* Technical Analysis
  * Technical Goals
  * System Requirements
  * Technical Risks
  * Third Party Tools
    * Unreal Engine 4
* Game Play
  * Structures / Objects
  * Physics
  * Collision
  * Player Actions
    * Movement
    * Item Use
  * Victory Condition
* Multiplayer
  * Split Screen
* Code Overview
* User Interface
* Graphics
* Audio
* Task List
* Timeline / Milestones

# Technical Analysis

## Technical Goals

* User-friendly interface
* Bouncy physics (cartoonish)
* Car acceleration – gradual, realistic
* Engine noises (realistic car sounds)
* Ambient background music – themed according to map
* Procedurally generated track (first player creates the track)
* Procedurally generated world
* Consistent items / powerups
* Minimap
* Scoring system

## System Requirements

(No idea what system requirements we are going to have at the end.) (Something
about controllers?)

* Xbox controller
* Keyboard
* Initially ported to desktop

## Technical Risks

* Physics could be wonky
* Competitive balance – ensuring players have equal opportunity to points
* Items could behave erratically (some are physics-based)

## Third Party Tools

* Unreal Engine 4
* Blender
* ProTools

## Version Control

* Git
* GitHub (issues, PRs)

# Game Play

## Structures / Objects

The map will be littered with obstacles for the players to race around. These obstacles might include buildings, hills, and towers. The obstacles are randomly generated each game.

## Physics

The car's driving will be tuned to allow for drifting and speed boosts on the track. When the car is not on track, it will move slower.

## Collision

Cars may collide with other cars and other objects in the map. Additionally, powerups and items are given to players to hit and sabotage other players.

## Player Actions

### Movement

Cars have brakes, acceleration, and directional movement. 

### Item Use

Players can use their items by using the spacebar on the desktop or left bumper on the Xbox controller. As of now, the players can only have one item at a time. In the future, the players will be able to have more than one. 

## Victory Condition

When a player is the leader of the race, they lay track. By laying track, the player gains points. The game is won by a player reaching 2,000 points.

# Multiplayer

## Split Screen

The game is played with 2-4 players. When there are 2 players, the screen is split vertically. With 3 players, the screen is split in fourths with the remaining screen having game information like score and mini-map. With four players, the game is again split in fourths and the mini-map is displayed in the center and it is translucent for the players to see through. 

# Code Overview

Unreal Engine 4 allows developers to program using "Blueprints". The game is created by drag and drop through functions created by Unreal. 

# User Interface

## Game Menus

The game will have a start screen, pause menu, and win screen. 

## In-Game UI

The game will feature a score and item list for each player as well as a mini-map.

# Graphics

Graphics for the game will be cartoon-ish. 

# Audio

There are different themes for the map. Each theme will have its own proprietary theme music. 

# Task List

* More items
  * Boost
  * Throwable item
  * Bomb on first player
  * Ramp on the player's car to ram other players
  * Road spikes
  * Control reverse
  * Aim assisted projectile 
* World obstacles
* Better UI (score / mini-map)
* Physics tweak
* Stealing track
* Splitscreen fixups
* Slip streams

# Timeline / Milestones

* 2/26/18 – Vertical Slice
  * Basic car driving
  * Track generation
  * Map generation
  * Object/powerup generation
  * Multiplayer

* Milestone 1
  * UI for score and items
    * Support for 2 items rather than 1 item per player
  * Track generation – fixup – instead of generating more objects, use spline (curves)
  * Stealing track
  * Finalize car physics
    * Work on car collision
  * Models for car and obstacles

* Milestone 2
  * Minimap
  * More items (from above list)
  * Different themes for maps
  * Start screen, pause menu, win screen