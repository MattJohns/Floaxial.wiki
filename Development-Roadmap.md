## Summary

## Completed changes

  - 2022 Aug: 

    - Physics code using motion equations.

    - Test 1,000 block falling 16 distance each.
   
    - Network and data packing (32 bit per move on network).
    
    - Direct block render without vanilla entities.

    - Chaining complete (a long fall split into multiple packets).

    - Tolerate missed chain handovers due to lag.

    - Compact server drop list as it iterates rather than a background task.

    - Statistics command.

  - 2022 Sep:

    - Movement between sections.

    - Fixed decimal timing (replaced need for chaining on client).

## Pending
  
  - 2022 Sep:

    - Pyramid physics: Find hole in sideways direction.

    - Physics collision.

    - Physics damping.

    - During level load queue drops into the processing list.

    - Compact render list.

    - Material with individual physics properties and texture (16 types).
    
    - Archiving.  Stationary blocks are removed from list and no longer processed, until the terrain changes.

  - 2022 Oct:

    - Early alpha release.  Missing collisions and other important gameplay elements.
    
    - Basic water leveling as background task.  It requires storage for pathing towards holes so can be tricky for performance.

    - Solid stone: Cave-in if air below, unless it touches another stone that is supported.  Support means it has > 0 stone directly below.

    - Basic collision against player or other falling blocks.  
    
  - 2022 Nov:
  
    - Tune code using a simulated poor network.
        
    - Add simplified rule processor for cellular automata.  That allows many useful features such as plant growth, compost, mineral formation.  It finds a pattern of blocks and randomly replaces with a programmed pattern.
   
  - 2022 Dec:
  
    - Add skyblock and beachside mode.  Player starts on a sand pyramid with a tree and they need to build up soil to form a better island.  Lava and ores grow inside the island as it forms.

    - Render optimize. Materials need to be grouped into separate lists.  Look at render using opengl instancing if vanilla isn't already doing that. 
    
    - Lighting also needs to be investigated because it's a heavy calculation to do per block.  It's currently being rendered without proper level shading.  Best would be to use some rough average until the liquid stops moving, then do a heavy calculation of light.