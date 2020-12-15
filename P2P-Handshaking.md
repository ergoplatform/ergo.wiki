Handshaking
===========


To establish a connection with another peer, handshake messages exchange is needed in the first place. This document
describes handshaking procedure and messages format. 

Peer Feature
------------

Every peer can have one or more peer features. A peer feature describes some properties of a peer. Features are embedded
 into a handshake message and remain unchanged during the connection. Features are optional by default: a peer can add 
 new ones, and if another peer is not recognizing it, the feature will be skipped. Feature format is arbitrary. Any 
 number of features can be added to the handshake, only handshake message has size limit (8 KB).
 
Currently the only feature the reference client supports is about operating mode. 


Handshake Format
----------------

Length is in bytes:

| Length         | Field Name                     | Details                                                        |  
| :------------  | :----------------------------  | :-----------                                                   |
|4               | Magic bytes                    | Network-specific magic bytes, see Note 1.                      |              
|1               | Message code                   | 75 (in decimal)                                                |
|4               | Handshake body length          | Length of handshake body (specified below), as signed 32-bit integer  |                                        
|*               | Handshake body                 | Handshake body (specified below)                                                               |
|4               | Handshake body checksum        | First four bytes of blake2b(handshake body)                    |

and handshake body is as follows:

| Length         | Field Name                     | Details                                                      |
| :------------  | :----------------------------  | :-----------                                                 |
|8               | Time                           | Reported handshake time (signed but positive-only 64-bit integer)              |
|1               | Agent name length              | Length of agent name string |
|0-255           | Agent name                     | Agent name (e.g. "Cypra wallet") in UTF-8 encoding, 255 bytes max |
|3               | Network protocol version       | Protocol version (e.g. [0, 1, 1]  |
|1               | Peer name length               | Length of peer name string       |      
|0-255           | Peer name                      | Peer name (e.g. "kushti's node") in UTF-8 encoding, 255 bytes max
|1               | Public node flag               | Flag indicating whether the node has a public address |
|(1)             | Public address length          | Length of public address |
|(*)             | Public address                 | Public IP address bytes, IPv4 of IPv6, 4 or 6 bytes, see Note 2 |
|(4)             | Public address port            | Public address port | 
|1               | Number of peer features        | How many features are encoded further | 
|*               | Features                       | Serialized features, one after another (specified below) | 


For client capabilities (Mode feature):
| Length         | Field Name                                  | Details                       |                                
| :------------  | :-------------------------------------      | :-----------                  |  
|1               | Feature id                                  | for mode feature = 16         |    
|2               | Feature body length                         | Length of feature description |
|1               | State type                                  | State represetnation, 0 = utxo, 1 = digest |
|1               | Whether the peer verifying transactions     | 1 = transactions being verified, 0 = not verified |                               
|1               | Whether the node bootstrapped via NiPoPoW   | 1 if yes, 0 if no (then following record is missed) |
|(4)             | Nipopow suffix length                       | Suffix length for NiPoPoW bootstrapping |      
|4               | How many block kept                         | signed 32-bit integer, if -1 then all the blocks are stored |
 

Notes:
1. For the testnet, magic bytes are [2, 0, 0, 0] (in decimal). For mainnet, [1, 0, 2, 4] (in decimal).   
2. For IPv4 or IP6 address bytes, "The result is in network byte order: the highest order byte of the address is in 
"getAddress()[0]". Please check Inet4Address.getAddress() or Inet4Address.getAddress() in Java's JDK for details.


Handshake Procedure
-------------------

A peer is sending a handshake message, another replies. If there's no handshake got within "handshakeTimeout", then 
connection is dropped. Default value for handshakeTimeout = 30s