## Enet

[Enet](http://enet.bespin.org) is a low level network protocol on top of udp that provides sub streams that can be (un)reliable and (un)ordered.

Certain types of network data such as voice and position packets need to best serve and sequenced.  Generally if you receive an older packet than one already delivered to the game then you want to drop it (you don't care about voice or position from seconds ago only newer ones).

Udp lends it self well to these types of requirements.

Although it lacks reliability and sequencing of tcp which Enet provides.

Enets channels also make it much easier to create multiple streams instead of having to create multiple tcp connections.

## Peer to Peer

Forsaken is a peer-to-peer game meaning everyone connects to everyone else in the game in a mesh topology.

Previously this was done by DirectX but was later ported to a custom layer.

See net.h and net_enet*

## Game List

Hosts publish them selves by sending a beacon to a service running on fly.thruhere.net which will publish the game to xml/json files and announce it in the #forsaken irc chat on freenode.

The in game list pulls from these xml/json files.

## Network Packets

See [[Network Packets]] for more information packets.

