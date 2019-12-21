# Initial Setup for RoninDojo

### Initial Setup of Manjaro-ARM
[Flashing OS onto SD card video](https://www.youtube.com/watch?v=0mvv7Va3_hg)

Some quick steps to get started:

  1. Flash Manjaro-ARM Minimal onto your SD card
  2. Insert SD card and power up device
  3. SSH into device ```root@192.168.X.XXX``` (look up your IP by logging into your router admin panel)
  4. Complete initial install process 
  5. Copy & Paste the following command to upgrade system ```sudo pacman -Syu```
  6. Reboot ```sudo reboot``` 

### Setting up system and pulling RoninDojo repository
[Set up video](https://www.youtube.com/watch?v=5RZMWVJcSxY)

Complete the following steps:

  1. Install git ```sudo pacman -S git```
  2. Pull RoninDojo repository ```git clone https://github.com/RoninDojo/RoninDojo.git```
  3. Copy & Paste to launch the User Interface (UI) ```  ~/RoninDojo/ronin  ```

### Starting up Ronin and Installing System dependencies
_INSERT VIDEO_

Now that we have Ronin Setup, we need to prepare your device for Dojo and any other apps you want to add to your stack.

  1. Go to System Setup & Installs 
  2. Select System Setup and Install Dependencies - This will prepare you device for everything you will need moving forward
     5a. Select what you would like to install (I recommend going one by one if you are a new user)
  3. Select Ok and let it run, enter any prompts as necessary