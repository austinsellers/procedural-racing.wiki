* Summary / Framework
* Business
  * Target Demographic
  * Gameplay Features
    * Racing
    * Procedurally generated track by first player
    * First player is at a disadvantage in that they cannot get powerups
    * Scoring is based on amount of track generated
    * Players can "capture" or override previously-generated tracks
      * Original player will lose their points from that track, the player who
        captures the track will gain those points
  * Platform
    * Desktop – PC / Mac
  * Out of scope / limitations
    * World generation can't be too intense
    * Physics should work properly
* Game Systems
  * Cars
    * Begin with one, fine-tune, then move forward with more later
    * Drifting
    * Slip-streams / drafting
    * Ramming possibile
    * Near same speed for different cars, different accelerations
  * World Generation
    * Randomly generated items that can be used as barricades in the generated
      tracks
    * Constrained world – big box
      * Test different sized worlds until we find one that works with the
        gameplay
    * Generated items are already there at the start of the game (trees, hills,
      etc.)
  * Track Generation
    * Boost pads / tiles
    * Cars can drive off track, will just be much slower
    * Barricades / random obstacles (for everyone behind 1st place)
    * Divided track into pieces – not all parts of the track will be "captured"
      if the entire road is not driven over
    * Colored to the player that generated it (or last "captured" it)
  * Items / Powerups
    * Generate powerups / items every little bit of distance
    * Two item slots
      * If an item is very strong, it takes up both item slots
    * First place player should be able to mitigate items or dodge other items
    * Keep items when moving to first place, but cannot receive more items
    * Ideas:
      * Determine the way the first player can generate the track (limit their
        movement)
      * Powerup to turn off collision
      * Boost
      * Ramp on front of car
      * Spikes behind you (2 hits, then they disappear)
      * Bomb – generate a bomb in front of the first player that will be hard to
        dodge without slowing down
      * Hop – jump over a player in front of you
  * Physics
    * Covered in cars section
    * No animation
    * Simple skeleton for cars
  * Minimap
    * Possible center for 4 players
    * 3 Players can use the extra space for minimap, scores, etc.
* Art Style – Toon style
  * Colorful – Bright, not neon
  * Setting
    * Trees, lamp-posts, hills
* Game Development Visual
