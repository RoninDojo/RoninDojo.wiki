# Installation and Commands
### Setup System, Install Dojo, and Install Whirlpool
[Youtube Tutorial](https://www.youtube.com/watch?v=sKN9ScfwI-g)

After setting up the system, you will be able to type `ronin` into the terminal at any time to enter the menu.

### Using Dojo Menu
#### Start Dojo
[Youtube Tutorial](https://www.youtube.com/watch?v=AkTj9h7IuDY)

#### Stop Dojo
[Youtube Tutorial](https://www.youtube.com/watch?v=RbaxW4YpQLo)

#### Dojo Onion Address
[Youtube Tutiorial](https://www.youtube.com/watch?v=yonxT8ptchY)

This will display your Dojo Maintenance Tool onion address that you can paste in a Tor brower
   
   - If you wish to access the Maintenance Tool, copy and paste the v3 onion addres into a Tor Broswer 

       - add ```/admin ``` to the end off the .onion address

       - Then enter your Node Admin Password to enter 

#### Logs Bitcoind
[Youtube Tutorial](https://www.youtube.com/watch?v=S5FxDXfJzms)

#### Logs Tracker
[Youtube Tutorial](https://www.youtube.com/watch?v=nQ6RnABuiSk)

You'll use this to verify that Dojo is pulling all the blockheaders. This is how your wallet can "see" transactions and balances. 

   - If you can't see txs you know are there, this would be the first place to check. In that situation, you want to verify that the bitcoind logs blockheight = the tracker logs. 
  
  - Or from Maintenance tool you will check the API tab and the Pushtx tab.

#### Logs Tor
[Youtube Tutiorial](https://www.youtube.com/watch?v=yonxT8ptchY)

If you notice you are having connection issues checking this log can help you figure out if Tor is the issue. 
   
  - If it is you can run this command to try to fix ```sudo docker restart tor ```

#### Logs API
[Youtube Tutorial](https://www.youtube.com/watch?v=5gsHWa-Cr5k)

#### Logs DB
[Youtube Tutiorial](https://www.youtube.com/watch?v=o5PYKHB170c)



### Trouble Shooting Dojo
See [here](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-Dojo)