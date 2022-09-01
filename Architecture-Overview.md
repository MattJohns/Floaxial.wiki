This document describes the layout of the code.  It is intended to help modders who are using it as a library or a starting point for their own algorithms.

## Overview

  - Gameplay

    - Adds falling blocks to the game that can also slide down 45 degree slopes.  The code refers to them as Drops.
	
    - The server does discrete block moves then client displays it as smooth movement.

    - Drops timeout from inactivity and turn back into regular blocks.  Until the terrain changes near them. 			

  - Physics
	
    - The client uses regular physics formulas for acceleration and velocity.
		
    - Each change in height is equal to one energy unit.
		
    - Energy is velocity squared.
		
    - Solid blocks like sand check each side for a 45 degree slope which gives a pyramid shape for all sand piles.
		
    - Water performs pyramid physics and then more complicated leveling functions that run at low speed.

  - Server

    - Holds list of all drops and processes them each tick.

    - Each chunk section (16 size cube) keeps its own array of drops and is processed as a unit.
		
    - Removed items are marked with a flag and the drop lists are trimmed as they are iterated.
		
    - Block update is scheduled for when the animation ends and the real block appears at destination.
		
  - Client

    - All drop moves are done using plain rendering instead of entities or block states.

    - Client receives a move list packet from server.  It then places each move into a central animation list so it can be rendered.
		
    - The animation list holds all drops currently falling.  If there are no free slots then any future animations are invisible until room opens up.
		
  - Rate limiting

    - It's not possible to update every block every cycle for a large world so various speed limits are needed:

      - Chunks processed per tick

      - Render distance

      - Moves rendered per tick

      - Velocity

      - Activity timeout before converting to a static block

      - Memory allocation
    
    - These rate configuration lets you customize the product for different terrains and gameplay types.

      - Large worlds may have millions of drops active.  That requires strict limits on chunks per
tick to avoid server load.

      - Special materials like liquid metal can have very high update rates if they are rare for your specific modpack.  With lower rates for things like sand that are more common in the world.

      - Skyblock is ideal because there is rarely more than 1,000 chunk sections active.  So rates can be quite high.

    - The mod is able to adjust some of these limits based on usage.  That can help for machine dependent things like rendering speed.

