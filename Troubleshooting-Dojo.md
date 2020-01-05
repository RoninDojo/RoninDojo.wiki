## Installation Issues 

A common issue that causes a crash of the Dojo container is attempting to install multiple programs at once. It's **highly** suggested to only run `Setup System & Install Dependencies` & `Install Dojo` then you must wait for IBD to finish(~48-72hrs) before proceeding to `Install Whirlpool` & `Install Electrs`

## Log Examples

If your new to CL you might be thinking what the hell am I looking at or looking for?! Let's have a look at what your looking for, below is examples of logs showing everything is running smoothly:

### bitcoind

<img src="https://github.com/Crazyk031/RoninDojo/blob/Images/RoninDojo%20Images/Bitcoind%20logs.jpg" width="500" height="500" />

This shows the blocks mined.

 As well as tor connections to peers, which rotate so you can disregard `failed: general failure` & `failed: connection refused`. 

`warning= 'xx of last 100 blocks have unexpected version` Just means the miner that mined the block is running a different version of core than yourself, you can disregard. 

### db 

<img src="https://github.com/Crazyk031/RoninDojo/blob/Images/RoninDojo%20Images/DB%20logs.jpg" width="500" height="700" />

`This connection closed normally without authentication` can be disregard as this is normal. 

### tor

<img src="https://github.com/Crazyk031/RoninDojo/blob/Images/RoninDojo%20Images/Tor%20logs.jpg" width="500" height="500" />

Tor has been 100% bootstrapped and ready to go, `Have tried resolving  or connecting to address '[scrubbed]' at 3 different places. Giving up.` is totally normal and just means tor is looking for a connection

### api

From Dojo documentation:

> API (/account): web server providing a REST API and web sockets used by Samourai Wallet and Sentinel.

api will display the pubkeys that are being tracked via `multiaddr` & `unspent`, it will also display when a new block is mined. No screenshot as the pubkeys displayed are those of your HD public addresses. **If someone has access to these they can see your entire HD wallet balance & transactions!**

### tracker 

From Dojo documentation:

> Tracker (/tracker): process listening to the bitcoind node and indexing transactions of interest.

<img src="https://github.com/Crazyk031/RoninDojo/blob/Images/RoninDojo%20Images/Tracker%20logs.jpg" width="500" height="500" />


This will show your Dojo processing active mempool transactions & validating blocks mined

### pushtx

From Dojo documentation:

> A simple server that relays transactions from the wallet to the full node.
> 
> PushTx (/pushtx): web server providing a REST API used to push transactions on the Bitcoin P2P network.

This will display the transactions pushed from your wallet & their amount in BTC

### pushtx-orchest

This will show blocks mined


