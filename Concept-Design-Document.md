## Table of Contents

* Design History
* Overview
  * Concept
  * FAQ
* Business
  * Target Demographic
  * Competition
* Features
  * Summary
  * Cars
  * World Generation
  * Track Generation
  * Items / Powerups
  * Physics
  * Multiplayer
  * Minimap
* Art

# Design History

## Version (number) (Date)

Summary of changes that were made between last version and this version.

# Overview

## Concept

Track Trace is a hectic competitive racing game. The objective of the game is to
take first place and generate as much track as possible. Winners aren't
determined by time, but by the amount of track they generate. Additionally,
players can capture track from others and steal their points. There is no finish
line and the race continues until a player hits the point goal. Pickups like
bombs, boosts, and road spikes are generated behind the leader so other players
can try to steal the lead or sabotage their opponents.

## FAQ

### How do you win if you aren't racing to a finish line?

You are trying to cover the map in as much of your track as you can. Once you
hit a set amount of track laid on the map, you win.

### What happens when a player drives off the track?

If a player goes off track, their movement is greatly slowed until they return
to the track.

### What happens to players that aren't in the lead?

Placement of the racers does not matter unless you are in first place. Second,
third, and fourth place racers will be able to pick up and use items/powerups to
try and steal the first place. At the finish of the race, a racer's position
does not matter – only their points do.

### Is there a boundary on the map?

While the map is really big, there is a definite boundary that players cannot
cross.

### Are items/powerups different for players further away from the leader?

There are tiers of items/powerups that are picked from depending on a player's
distance from the leader.

# Business

## Target Demographic

PC/Mac gamers who want a new kind of racing experience

## Competition

### Mario Kart

* Focus
  * Mario Kart focuses on a cartoon-arcade style racing game where players race
    to the finish line and combat other players via items picked up at specific
    points throughout the track. Mario Kart also heavily focuses on jumping of
    ledges and drifting around turns.
* Similarities
  * Item pick-ups
  * Cartoon art style
  * Drafting
* Differences
  * Items are placed in specific areas in the map
  * Finish line
  * Only on Nintendo products

### Forza

* Focus
  * Forza focuses on being as realistic as possible. Every factor you can
    imagine will effect the way your car drives as you race to the finish line.
* Similarities
  * Drafting
  * On PC
* Differences
  * Super-realistic art style and physics
  * Finish line
  * No item-pickups
  * No split-screen multiplayer

### Need For Speed

* Focus
  * Need for Speed focuses on semi-realistic racing mechanics such as NOS to get
    a lead on your opponents as you race to the finish line
* Similarities
  * On PC and Mac
  * Drafting
* Differences
  * More realistic art style
  * No item pick-ups
  * Has a finish line players are racing to
  * No split-screen multiplayer

# Features

## General Features

* Procedurally generated track
* Pseudo-random item locations
* Split-screen multiplayer

## Cars

**This is a placeholder in case we put in multiple cars. We can talk about stat
differences here.**

## World Generation

The world you race on will be procedurally generated from a seed each time the
player starts a new race. This will create obstacles throughout the world such
as buildings and trees.

Maps will have different themes that the obstacles reflect:

* Desert
* Underwater
* Arena

## Track Generation

The player that gets in front of the group first will start creating track under
them. If they turn, the track will turn with them. If another player overtakes
them, the new leader will start to create track underneath them, and the past
leader will stop creating track. If the leader drives over previously generated
track, the points that were given to the original player are stolen from them
and given to the current leader. That track then becomes owned by the current
leader.

Random pieces of the track will be generated with boost tiles that players can
drive over and speed up.

## Items / Powerups

* Each player will have two slots for Item pick-ups. When an item is used, the
  space is freed.
* Item spawn points will be generated equidistant from each other
* The leader of the race is not able to pick up generated items. They are
  allowed to use items that were picked up before they became the leader.
* Item list
  * Speed boost that increases the player's speed for a limited time
  * A ramp on the front the player's car
  * Spikes that are thrown behind the player
  * A bomb that will spawn in front of the player generating track
  * A hop to jump over players in front of you
  * A powerup that makes the racer invisible to the minimap for a certain amount
    of time

## Physics

* Cars generate slip streams behind them. This is useful for racers who are
  trying to overtake others.
* Cars will be able to drift and receive a boost after pulling out of the drift
  after a certain amount of time.
* Cars can interact with each other and world objects (like buildings, trees, or
  hills)

## Multiplayer

Multiplayer will be split-screen. If two players are playing on the same system,
the screen will be split vertically. If three or four players are playing on the
system, The screen will be split in fourths. For three players, auxilliary
information will be displayed on the extra screen.

## Minimap

A minimap will be displayed that shows where tracks and players are on the map.

# Art

## Music

The soundtrack for the game is proprietary. Races will have themes to them with
matching music.
