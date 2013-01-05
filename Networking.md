## Enet

[Enet](http://enet.bespin.org) is a low level network protocol on top of udp that provides sub streams that can be (un)reliable and (un)ordered.

Certain types of network data such as voice and position packets need to best serve and sequenced.  Generally if you receive an older packet than one already delivered to the game then you want to drop it (you don't care about voice or position from seconds ago only newer ones).

Udp lends it self well to these types of requirements.

Although it lacks reliability and sequencing of tcp which Enet provides.

Enets channels also make it much easier to create multiple streams instead of having to create multiple tcp connections.

## Peer to Peer

Forsaken is a peer-to-peer game meaning everyone connects to everyone else in the game in a mesh topology.

Previously this was done by DirectX but was later ported to a custom layer.

See net.h and net_enet* for detailed information on the protocol.

### Protocol

```c
	(negotiate) when a new connection is made 
	
	
		send my id/name/port  > 
		                      <  acknowledge receipt
	
		                      <  send my id/name/port
		acknowledge receipt   >
	
		              negotiation complete
	
	
	new player connects to host 
	
		1. host and newplayer negotiate 
		     (except the newplayer doesn't have an id yet to send
		       the host will generate one for him after this)
		
		2. host assigns and gives newplayer his id
		3. newplayer acknowledges receiving his id
		4. host tells existingplayers to connect to newplayer + hislocalport  
		
		note: 
		  based on these steps if your the FIRST player in the game
		  then the host will always tell you to connect to newplayers
		  there will never be anyone that initiates a connection to you
		  hence you do not need to have your port open
		
		(synching faze)
		
		5. existingplayers connect and negotiate with newplayer
		
		  a. if anyone fails
		
		       1. tell the host that I failed to connect
		       2. host kicks newplayer
		       3. host tells everyone to kick newplayer
		
		  b. if all succeed
		
		       1. host sends a newplayerevent to everyone
		       2. existingplayers now see the newplayer join
		
		       3. host sends newplayerevent to the newplayer for all existingplayers
		       4. the newplayer now sees everyone else join the game
		
	someone receives/loses a connection 
	
		1. tell the host
	
	  	a. if the host is connected to them
	
		     1. host tells him to reconnect
	
	  	b. if the host is not connected to them
	
	    	 2. host tells him to drop that connection
	
	host leaves the game 
	
		player with the lowest id becomes host
	
		this happens locally on everyone's computers
	
		there is no messages about it
```

### Hand Shaking

```

== Connecting ==

1. new player connects to the host

2. host tells existing players to connect to new player

3. existing players tell the host when they succeed/fail to connect

if a player fails to connect

	4. host tells everyone to drop the player

	5. host drops the player

	6. failed to synch

if all players connected fine

	4. host sends out a new player event

	5. players receive the event

	6. new player is in the game

== In game ==

A) if a player loses connection to another player

	1. the player tells the host they lost connection to them

	2. the host checks if he's still connected

		3.1. if the host is still connected

			he tells the players to reconnect

		3.2. if the host is not connected

			he tells everyone to drop the connection

B) if the host loses connection to a player

	1. he tells everyone to drop the player
	
	2. everyone drops the player

```

## Game List

Hosts publish them selves by sending a beacon to a service running on fly.thruhere.net which will publish the game to xml/json files and announce it in the #forsaken irc chat on freenode.

The in game list pulls from these xml/json files.

## Network Packets

See [[Network Packets]] for more information packets.

## Hit Perspective

All physics and collisions are done locally for the most part thus there is no central authority on who hits/kills who.

As far as points/kills there is two modes a game can be set to in regards to determining when a player is hit.

* shooter perspective - The shooter's system determines when hits register sending a i-hit-you message to the other player.
* target perspective - The target's system determines when hits register.

Since most physics is done locally there can very well be mines that blow up on one screen that don't blow up on someone else's..  There is many reasons for this such as:

* the interval of the mines bobbing has drifted between the systems
* dropped bullet packets are not received
* all players may not be fully meshed to one another

## Forsaken Protocol

```c
JOINING:

	HEREIAM -> host

	host -> MSG_INIT {
		if player id (aka MSG_INIT.YouAre) >= MAX_PLAYERS
		then player not allowed in
	}

	MSG_STATUS -> everyone

	send player information about the game such as active mines, pickups etc..

NAMES:

	On
		status messages (mainly for title screen)
		update messages (when joining late or in game)
		on name change messages

	ShipNum and network_player pointer are used to fill in Names[]	
			
```

## Process Packets Code Path

```c
ReceiveGameMessages()
	EvaluateMessage()
```

## Incoming Bullet Code Path

```c
EvaluateMessage()
	case MSG_VERYSHORTFUPDATE:
		FirePrimaryWeapons()
			InitOnePrimBull()

				// no primaries get created
				// NOTE: groups will be visible if a REMOTE CAM is VIEWING the OBJECT
				//       (and attached light source etc..)

				if ( !IsGroupVisible[ Group ] &&
				     !VisibleOverlap( Ships[ Current_Camera_View ].Object.Group, Group, NULL )
				     && !outside_map )

					return false;

		FireSecondaryWeapons()
			InitOneSecBull()

				// secondaries that do not get created
				case MUGMISSILE:
				case ENEMYSPIRALMISSILE:
				case ENEMYHOMINGMISSILE:
				case ENEMYBLUEHOMINGMISSILE:
				case ENEMYFIREBALL:
				case ENEMYDEPTHCHARGE:
				case TITANSTARSHRAPNEL:
				case THIEFMISSILE:
				case MULTIPLEMISSILE:
				case ENEMYTENTACLE:

					// NOTE: groups will be visible if a REMOTE CAM is 
					//       VIEWING the OBJECT (and attached light source etc..)

				if ( !IsGroupVisible[ Group ] &&
				     !VisibleOverlap( Ships[ Current_Camera_View ].Object.Group, Group, NULL )
				     && !outside_map )

					return false;

				// secondaries that get created
				case SOLARISMISSILE:
				case SCATTERMISSILE:
				case TITANSTARMISSILE:
				case GRAVGONMISSILE:
				case PURGEMINE:
				case PINEMINE:
				case QUANTUMMINE:
				case SPIDERMINE:
				case PINEMISSILE:
```

## Bandwidth

The formula to calculate bandwidth for a single direction (downstream vs upstream) on a single player is:

	Where N is number of players
	Bytes is the size of the packet
	Rate is the packets per second sent

	bw = (N-1) * Bytes * Rate 

For the entire network is sending:

	N * bw

And for a single client bidirectional bw is:

	2 * bw

Position updates (VERYSHORTUPDATEMSG) are 40 bytes using short packets.

A game with 4 people at stand still would require (not including udp/enet overhead):

	2 * (4-1) * 40B * 30pps = 7,200Bps
	2 * (4-1) * 40B * 15pps = 3,600Bps

56k can handle 7000Bps

	So if you want to figure out pps to set you would use:

		pps = 7,000Bps / ( 2 * (N-1) * 40B )

	If you had 4 people in the game the result would be:

		29pps = 7,000Bps / ( 2 * (4-1) * 40B )

But don't forget that you need some breathing room on in there for other types of pkts.
Bullet, stats, pickups, bg objects everything has a pkt and they are much larger.
