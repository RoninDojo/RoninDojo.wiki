# Initial Setup for RoninDojo

### Initial Setup of Manjaro-ARM
[Youtube Tutorial](https://www.youtube.com/watch?v=0mvv7Va3_hg)

Some quick steps to get started:

  1. Flash Manjaro-ARM Minimal onto your SD card, if unsure see [here](https://github.com/RoninDojo/RoninDojo/wiki/Manjaro-ARM-Detailed).
  2. Insert SD card and power up device.
  3. SSH into device ```root@192.168.X.XXX``` (look up your IP by logging into your router admin panel). Windows10 users can see this [playlist](https://www.youtube.com/playlist?list=PLdBz58WJ1Ftt4xhDtAzsQu6qz_YwJ8yug) for help.
  4. Complete initial install process. 
  5. Copy & Paste the following command to upgrade system ```sudo pacman -Syu```.
  6. Reboot ```sudo reboot```.

### Updating Manjaro and pulling RoninDojo Repository
[Youtube Tutorial](https://www.youtube.com/watch?v=5RZMWVJcSxY)

Complete the following steps:

  1. Install git ```sudo pacman -S git```.
  2. Pull RoninDojo repository ```git clone https://github.com/RoninDojo/RoninDojo.git```.
  3. Copy & Paste to launch the User Interface (UI) ```  ~/RoninDojo/ronin  ```. 

----------------------------------------------------------------------------------------------------------

Continue on to [Dojo](https://github.com/RoninDojo/RoninDojo/wiki/Dojo) install.

Check out the [Troubleshooting & FAQ](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ) for more info.

Need help? Join the [RoninDojo Chatroom](https://t.me/RoninDojoUI).