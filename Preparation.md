# Initial Setup for RoninDojo

### Initial Setup of Manjaro-ARM
[Flashing OS onto SD card video](https://www.youtube.com/watch?v=0mvv7Va3_hg)

Some quick steps to get started:

  1. Flash Manjaro-ARM Minimal onto your SD card, if unsure see [here](https://github.com/RoninDojo/RoninDojo/wiki/Manjaro-ARM-Detailed).
  2. Insert SD card and power up device.
  3. SSH into device ```root@192.168.X.XXX``` (look up your IP by logging into your router admin panel).
  4. Complete initial install process.
  5. Copy & Paste the following command to upgrade system ```sudo pacman -Syu```.
  6. Reboot ```sudo reboot```.

### Updating Manjaro and pulling RoninDojo Repository
[Set up video](https://www.youtube.com/watch?v=5RZMWVJcSxY)

Complete the following steps:

  1. Install git ```sudo pacman -S git```.
  2. Pull RoninDojo repository ```git clone https://github.com/RoninDojo/RoninDojo.git```.
  3. Copy & Paste to launch the User Interface (UI) ```  ~/RoninDojo/ronin  ```.
  4. Continue to [Dojo](https://github.com/RoninDojo/RoninDojo/wiki/Dojo) install.