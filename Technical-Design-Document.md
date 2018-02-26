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

(Controls for item use)

## Victory Condition

(Come together and decide on how many points needed to win.) (Will probably come
from game testing)

# Multiplayer

## Split Screen

(Talk about how with two players its vertical and with three or four, it's
fourths)

# Code Overview

(No idea what we are going to talk about here, especially since we are using
blueprints and not actual code) (Talk about blueprints? How they're laid out?)

# User Interface

## Game Menus

(Pause menu, main menu, and all child menus)

## In-Game UI

(Score, Items, Minimap, etc...)

# Graphics

(Cartoon-y stuff? No pictures?)

# Audio

(Talk About the music in the game.)

# Task List

(Import Cody's issue list from github)

# Timeline / Milestones

(Import timeline and deadlines from moodle page)
