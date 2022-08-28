This document describes the layout of the code.  It is intended to help modders who are using it as a library or a starting point for their own algorithms.

## Overview

  - Gameplay

    - Adds falling blocks to the game that can also slide down 45 degree slopes.  The code refers to them as Drops.
	
    - The server does discrete block moves then client displays it as smooth movement.

    - Drops timeout from inactivity and turn back into regular blocks.  Until the terrain changes near them. 			

  - Server

    - Holds list of all drops and processes them each tick.

    - Drop object:	
      - material (4 bit)
      - block location
      - velocity stored as energy (velocity squared)
      - velocity direction
      - timeout counter

    - Drops are packed into 32 bit integers and stored in a flat array.

    - Each chunk section (16 size cube) keeps its own array of drops and is processed as a unit.
		
    - Removed items are marked with a flag and the drop lists are trimmed in the background.
		
    - Server moves each drop up to 16 distance and sends that move information to client.
		
    - It also schedules a block update for when the animation ends and the real block appears at destination.
		
  - Client

    - All drop moves are done using plain rendering instead of entities or block states.

    - Client receives a move list packet from server.  It then places each move into a central animation list so it can be rendered.
		
    - The animation list is a fixed size array that holds all blocks that are currently falling.  If there are no free slots then any future animations are invisible until room opens up.
		
    - Special handling is required for moves that have fallen maximum distance (16).  The next move needs to be chained together so that it's smooth without any delay.
		
    - Chained moves go into a map instead of directly into animation list.  Once the previous chain link finishes it then finds the map entry with that block location to hand over the animation array slot.

    - The animation list is backed by an index queue which adds complexity but allows it to be a fast array instead of a map or something heavy.

  - Physics
	
    - The client uses regular physics formulas for acceleration and velocity.
		
    - Each drop in height is equal to one energy unit.
		
    - Velocity is energy squared without any proper constants from the equations.
		
    - Solid blocks like sand check each side for a 45 degree slope which gives a pyramid shape for all sand piles.
		
    - Water performs pyramid physics and then more complicated leveling functions that run at low speed. That way large volumes of water sort their general shape out quickly and then go into a finer leveling phase.   

  - Rate limiting

    - It's not possible to update every block every cycle for a large world so various speed limits are needed:

      - Chunks processed per tick

      - Render distance

      - Moves rendered per tick

      - Fall distance before splitting into 2 moves

      - Velocity

      - Activity timeout before converting to a static block

      - Memory allocation
    
    - These values let you customize the product for different terrains and gameplay types.

      - Large worlds may have millions of drops active.  That requires strict limits on chunks per
tick to avoid server load.

      - Special materials like liquid metal can have very high update rates if they are rare for your specific modpack.  With lower rates for things like sand that are more common in the world.

      - Skyblock is ideal because there is rarely more than 1,000 chunk sections active.  So rates can be quite high.

    - The mod is able to adjust some of these limits based on usage.  That can help for machine dependent things like rendering speed.

