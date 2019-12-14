How to start Whirlpool

1. After downloading from Ronin UI

2. Switch to your Main Device 

3. Head to Samourai Wallet Whirlpool Repo [Release page](https://github.com/Samourai-Wallet/whirlpool-gui/releases/)
4. Download the appropriate download file 
   
   a. For Linux based machines you can do the following from terminal:

   b. ```wget https://github.com/Samourai-Wallet/whirlpool-gui/releases/download/0.9.1/whirlpool-gui.0.9.1.AppImage```
   
   c. ```chmod +x whirlpool-gui.0.9.1.AppImage```
   
   d. ```./whirlpool-gui.0.9.1.AppImage```

5. Select 'Connect to remote CLI' 
6. In the first block insert the following with your Ronin Device's IP:
 
   a. ```http://192.168.X.XXX```

7. Keep the Port 8899 and Leave the ApiKey blank
8. Click 'Connect'
9. Paste Pairing Payload from your Mobile Device

   a. Hit the 3 dots top right

   b. Settings -> Transactions

   c. Select Pair to Whirlpool GUI and copy the payload and send to your main computer

   d. Paste this payload into your Whirlpool GUI

10. After the Pairing is complete the CLI will restart and prompt you to restart the CLI
   
    a. Back in Ronin UI simply go to the Whirlpool Menu and select Restart Whirlpool

11. Back in GUI, select retry and once it connects, Enter your Samourai Wallet passphrase
12. You all set and ready to mix!

See the FAQ on more information how to use Whirlpool and Post mix tools! [Samourai Wallet FAQ Wiki](https://github.com/PuraVlda/samourai-wallet-android/wiki/FAQ.md)