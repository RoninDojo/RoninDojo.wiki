# Table of Contents
- [**Access RoninDojo Menu**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#how-to-access-ronindojo-menu)
- [**Additional Dojo Issues**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#additional-dojo-issues)
- [**Backup Data**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#backup-data)
- [**Dojo Error Logs**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#dojo-error-logs)
- [**Dojo Installation Issues**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#dojo-installation-issues)
- [**Dojo Logs & Examples**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#dojo-log-examples)
- [**Dojo Maintenance Tool**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#dojo-maintenance-tool-onion-address)
- [**Dojo Start/Stop**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#start-dojo)
- [**Dojo Uninstall**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#dojo-uninstall)
- [**Firewall**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#firewall)
- [**Moving RoninDojo**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#moving-ronin-dojo)
- [**Operating System**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#operating-system)
- [**Task Manager**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#task-manager)
- [**Upgrade Dojo**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#upgrade-dojo)
- [**Upgrade Manjaro**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#upgrade-manjaro)
- [**Upgrade Ronin**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#upgrade-ronin)
- [**Using Dojo Menu**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#using-dojo-menu)
- [**Using SSH Remote Login**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#ssh-remote-login)
- [**Using Win10 with RoninDojo**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#using-windows10-with-ronindojo)
- [**Verifying Manjaro**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#verifying-manjaro)
- [**Verifying Ronin**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#verifying-ronin)
- [**Wipe Drive**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#wipe-drive)
- [**Wrong Whirlpool Pairing Key**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#wrong-whirlpool-pairing-key)
- [**Checking & Changing Permissions for Dojo Docker Containers**](https://github.com/RoninDojo/RoninDojo/wiki/Troubleshooting-&-FAQ#Checking-&-Changing-Permissions-for-Dojo-Docker-Containers)

## How To Access RoninDojo Menu

After setting up the system, you will be able to type `ronin` into the terminal at any time to enter the menu.

## Additional Dojo Issues

These issues are not typical for Ronin users as this is all done via scripts, but very common with manual Dojo installs. 

1. After the first run of `dojo.sh install` the MySQL configs **should not** be modified. This can result in permission issues & the only solution(if you can't remember  original password) is to completely remove and reinstall Dojo. 
- A sign that this has happened is getting a "Bad Request" when checking the Api & pushtx tabs in the Dojo maintenance tool. 

2. You need to know what are the different types of `.config` files for Dojo to know which one needs to be modified to make changes. 
- `.conf` is the config file your Dojo is working off of
- `.conf.tpl` is the temporary config file that's in Dojo that gets used to setup the initial install. 
- `.conf.save` is the config that is stored after an update to Dojo has been done to make a copy of the previous settings, just in case! 

3. With Dojo installed to use an external `bitcoind` you can run into network issues. Usual causes are:
-  A firewall blocking a port used by `bitcoind`
- An incorrect configuration (in `bitcoin.conf` or in `docker-nodejs.conf`)
- Running into difficulty to determine the correct IP addresses to be used in `bitcoin.conf`

## Backup Data

Please see [here](https://github.com/RoninDojo/RoninDojo/wiki/Moving-&-Backing-Up-Data).

## Using Dojo Menu

### Dojo Error Logs

Checking the error logs is the first step in troubleshooting your Dojo! You can view errors anytime by going to the the Dojo menu, selecting to view the logs, and then select ```Troubleshooting Logs```.

**Note:** Within the RoninDojo menu, some error logs will return you menu immediately if there are **not** any errors.

You can also pull them via command line. Check [here](https://github.com/RoninDojo/RoninDojo/wiki/Common-CLI-Commands) to see how it can be done via CL. 

Please don't be afraid to reach out to the community with your issues! 

[Ronin Chatroom](https://t.me/RoninDojoUI)

[Dojo Chatroom](https://t.me/samourai_dojo)

### Dojo Installation Issues 

A common issue that causes a crash of the Dojo container is attempting to install multiple programs at once. It's **highly** suggested to only run `Setup System & Install Dependencies` & `Install Dojo` then you must wait for IBD to finish(~48-72hrs) before proceeding to `Install Whirlpool` & `Install Electrs`.

### Dojo Log Examples

The Dojo Logs and can be found from within the Dojo menu. Press ```Ctrl+C``` to exit from viewing logs anytime.

If you are new to the command line, you might be thinking "What the hell am I looking at or looking for?!" 

Below are examples of logs showing everything is running smoothly:

### bitcoind

<img src="https://github.com/Crazyk031/Images/blob/master/Bitcoind%20logs.jpg" width="500" height="500" />

This shows the blocks mined. Take a look at this [Example Video](https://www.youtube.com/watch?v=S5FxDXfJzms&list=PLdBz58WJ1FtvAQk2TaFo_3-Xn5lZJqPNg&index=4) if you like.

 As well as tor connections to peers, which rotate so you can disregard `failed: general failure` & `failed: connection refused`. 

`warning= 'xx of last 100 blocks have unexpected version` Just means the miner that mined the block is running a different version of core than yourself, you can disregard. 

### db 

<img src="https://github.com/Crazyk031/Images/blob/master/DB%20logs.jpg" width="500" height="700" />

`This connection closed normally without authentication` can be disregard as this is normal. Take a look at this [Example Video](https://www.youtube.com/watch?v=o5PYKHB170c&list=PLdBz58WJ1FtvAQk2TaFo_3-Xn5lZJqPNg&index=3) if you like.

### tor
<img src="https://github.com/Crazyk031/Images/blob/master/Tor%20logs.jpg" width="500" height="500" />

Tor has been 100% bootstrapped and ready to go, `Have tried resolving  or connecting to address '[scrubbed]' at 3 different places. Giving up.` is totally normal and just means tor is looking for a connection. Take a look at this [Example Video](https://www.youtube.com/watch?v=yonxT8ptchY&list=PLdBz58WJ1FtvAQk2TaFo_3-Xn5lZJqPNg&index=2) if you like.

### api

From Dojo documentation:

> API (/account): web server providing a REST API and web sockets used by Samourai Wallet and Sentinel.

api will display the pubkeys that are being tracked via `multiaddr` & `unspent`, it will also display when a new block is mined. No screenshot as the pubkeys displayed are those of your HD public addresses. **If someone has access to these they can see your entire HD wallet balance & transactions!** Take a look at this [Example Video](https://www.youtube.com/watch?v=5gsHWa-Cr5k&list=PLdBz58WJ1FtvAQk2TaFo_3-Xn5lZJqPNg&index=5) if you like.

### tracker 

From Dojo documentation:

> Tracker (/tracker): process listening to the bitcoind node and indexing transactions of interest.

<img src="https://github.com/Crazyk031/Images/blob/master/Tracker%20logs.jpg" width="500" height="500" />


This will show your Dojo processing active mempool transactions & validating blocks mined. Take a look at this [Example Video](https://www.youtube.com/watch?v=nQ6RnABuiSk&list=PLdBz58WJ1FtvAQk2TaFo_3-Xn5lZJqPNg) if you like.

### pushtx
From Dojo documentation:

> A simple server that relays transactions from the wallet to the full node.
> 
> PushTx (/pushtx): web server providing a REST API used to push transactions on the Bitcoin P2P network.

This will display the transactions pushed from your wallet & their amount in BTC.

### pushtx-orchest

This will show blocks mined.

### Dojo Maintenance Tool Onion Address

The Tor (browser) address for the Dojo Maintenance Tool can be obtained at anytime, by going to the Dojo Menu, and selecting ```Tor Hidden Service Address```.

[Youtube Tutiorial](https://www.youtube.com/watch?v=yonxT8ptchY)

This will display your Dojo Maintenance Tool onion address that you can paste in a Tor browser.
   
   - If you wish to access the Maintenance Tool, copy and paste the v3 onion address into a Tor Browser: 

       - add ```/admin``` to the end off the .onion address

       - Then enter your ```Node Admin Password``` to gain access 

### Start Dojo

A Start Dojo command can be issued from the Dojo Menu.

[Youtube Tutorial](https://www.youtube.com/watch?v=AkTj9h7IuDY)

Once Dojo is set up and installed, it will autostart when your device is powered on.

### Stop Dojo

A Stop Dojo command can be issued from the Dojo Menu.

[Youtube Tutorial](https://www.youtube.com/watch?v=RbaxW4YpQLo)

Make sure Dojo is stopped before your device turns off or your data could be corrupted. Dojo will be stopped first if you use the RoninDojo menu to turn off or restart your device.

### Dojo Uninstall

A Dojo Uninstall can be done from the Dojo Menu.

Here is a [video](https://www.youtube.com/watch?v=ywFyqokd8lk&list=PLdBz58WJ1FtvQmOvmg6kTu8FBeW8RMxY_&index=6) for those that prefer it.

### Upgrade Dojo

Always upgrade Ronin prior to upgrading Dojo. This is important because each new release of Dojo may have some changes that need to address. All upgrades will be announced on Social Media, Telegram, etc.

An upgrade to Dojo can be done from the Dojo Menu.

Here is a [video](https://www.youtube.com/watch?v=t_u_wP2RmNk&t=2s) for those that prefer it.

## Firewall

The Firewall menu can be accessed anytime from the main RoninDojo menu.

Please take note that during the system setup of RoninDojo, your device's local IP address range is added the the Firewall's "Allow" list for SSH Port 22. That means any device on your local network has SSH access to your RoninDojo. 

If you would like to add add a specific IP address instead of an IP address range, delete rules, etc. please visit the Firewall menu.

### Moving Ronin Dojo

Are you on the move? Time to change locations or networks? Take a look at this [playlist](https://www.youtube.com/watch?v=n-lLo9eGtjY&list=PLdBz58WJ1Ftvn4GRBrH52t9A8jDcJ6l8k&index=2) for more info on adding a new SSH IP Range, deletion of a specific rule, checking Firewall status, and more.

## Operating System

We use Manjaro ARM Minimal OS for RoninDojo. 

Check out the [Manjaro ARM Forums(https://forum.manjaro.org/c/manjaro-arm) and please consider donating to keep great projects like this alive!

## Verifying Manjaro

See [here](https://www.youtube.com/watch?v=bIfVwZU9eWQ&list=PLdBz58WJ1Ftt4xhDtAzsQu6qz_YwJ8yug&index=2) for videos on using GPG to verify your copy of Manjaro is authentic. There are other good videos in that playlist including flashing the OS to an SD card, how to setup Manjaro, and more.

## Verifying Ronin

Verify you have an authentic or current copy of Ronin using the following commands.

Enter the RoninDojo directory:
```cd ~/RoninDojo/```

Get SHA1 hash:
```git rev-parse HEAD```

Now compare to the latest commit on Github. 

For example, I got the output ```d89b9e4f33d4913ead963a6890d0665328af7a5e```, which matches the [latest commit](https://github.com/RoninDojo/RoninDojo/commit/d89b9e4f33d4913ead963a6890d0665328af7a5e) on the master branch (at the time of writing this).

## Task Manager

Go to the System menu and then click ```Task Manager```.

Here is a [video](https://www.youtube.com/watch?v=SstEFRSaAhs) of the Task Manager.

## Upgrade Manjaro

An upgrade to Manjaro can be done from the System menu.

Here is a [video](https://www.youtube.com/watch?v=VFJ5CtqUPMQ) for those that prefer it.

## Upgrade Ronin

An upgrade to Ronin  can be done from the System menu.

Here is a [video](https://www.youtube.com/watch?v=NqNW1IW2lM8) for those that prefer it.

Always upgrade Ronin prior to upgrading Dojo. This is important because each new release of Dojo may have some changes that need to address. All upgrades will be announced on Social Media, Telegram, etc.

## SSH Remote Login

SSH into your RoninDojo device from any computer on your network. Simply open terminal, type in ```ssh``` with a space after, type in the username, an @ symbol, and follow with the local IP of your RoninDojo device. 

An example is ```ssh username@192.168.1.12``` (look up your IP by logging into your router admin panel). 

Here is a [video example](https://www.youtube.com/watch?v=nZr17sLp5Ks&list=PLdBz58WJ1Ftt4xhDtAzsQu6qz_YwJ8yug&index=6&t=0s) of using SSH to login remotely. This will work from most Terminals.

Windows10 users can see this [playlist](https://www.youtube.com/playlist?list=PLdBz58WJ1Ftt4xhDtAzsQu6qz_YwJ8yug) for help.

## Using Windows10 With RoninDojo
Take a look at this [playlist](https://www.youtube.com/playlist?list=PLdBz58WJ1Ftt4xhDtAzsQu6qz_YwJ8yug) to see how a Windows10 user can utilize the Windows Linux Subsystem for SSH Login, Balena Etcher to flash OS to SD card, GPG4WIN to verify an authentic copy of Manjaro ARM Minimal, and more.

## Wipe Drive

Sometimes you can need to delete or format a hard drive for some operations. The most common use case for completely and irrevocably wiping a device will be when the device is going to be given away or sold as this is really important for data protection. There are some commands which can help you to do these operations in Linux.

The following ```dd``` command can overwrite the whole disk with zeros, and is considerably faster than generating gigabytes of random data.

```dd if=/dev/zero of=/dev/sda1 bs=512 count=1```

If you prefer to further complicate the recovering process, you can write over the entire drive with random data using the following command. This command will take much longer than the overwrite using zeros above.

```dd if=/dev/urandom of=/dev/sda1 bs=4096```

## Wrong Whirlpool Pairing Key

"I think I entered the wrong Whirlpool Pairing Key during install. How do I change this afterwards?"

Run this command ```java -jar whirlpool.jar --init --tor``` and copy over the correct key

## Checking & Changing Permissions for Dojo Docker Containers 

If you have a docker container that isn't launching successfully, first step should be check the container permissions

If you have a sudden power loss of your RoninDojo, its not unusual for these permissions to get corrupted back to root

## Changing Permissions

To change the permissions you use

`sudo chown xxxx:xxxx /mnt/usb/docker/volumes/my-dojo_data-"Container"/_data`

Replace the `xxxx` with the permission you want 

Replace `"Container"` with the container you want.

You can reference the check permission commands to find correct container name

To change bitcoind permissions to `1105:1108`
Example:

`sudo chown 1105:1108 /mnt/usb/docker/volumes/my-dojo_data-bitcoin/_data`

## Checking Permissions

### bitcoind

Check bitcoind directory permissions:

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-bitcoind/`

Example:

```
Total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-xr-x 5 1105 1108 4096 Jan 31 19:47 _data
```

Check bitcoind directory individual permissions:

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data/`

Example:

```
total 16624
    4 drwxr-xr-x 5 1105 1108     4096 Jan 31 19:47 .
    4 drwxr-xr-x 3 root root     4096 Dec 21 23:14 ..
    4 -rw------- 1 1105 1108       37 Jan 30 15:17 banlist.dat
    4 -rw------- 1 1105 1108        3 Jan 28 20:15 bitcoind.pid
  132 drwx------ 3 1105 1108   131072 Jan 31 08:04 blocks
  132 drwx------ 2 1105 1108   131072 Jan 31 05:34 chainstate
10588 -rw------- 1 1105 1108 10838553 Jan 31 19:40 debug.log
  244 -rw------- 1 1105 1108   247985 Jan 19 14:07 fee_estimates.dat
    4 drwx------ 3 1105 1108     4096 Dec 21 23:29 indexes
    0 -rw------- 1 1105 1108        0 Dec 21 23:29 .lock
 1392 -rw------- 1 1105 1108  1424966 Jan 19 14:07 mempool.dat
 4116 -rw------- 1 1105 1108  4214646 Jan 31 19:47 peers.dat
```

### tor

Check tor directory permissions:

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-tor/`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-x--- 8 1104 1107 4096 Jan 28 20:15 _data
```

Check tor directory individual permissions:

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-tor/_data`

Example:

```
total 32
4 drwxr-x--- 8 1104 1107 4096 Jan 28 20:15 .
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 ..
4 drwxr-x--- 2 1104 1107 4096 Jan 28 20:15 hsv2bitcoind
4 drwx------ 2 1104 1107 4096 Jan 28 20:15 hsv2dojo
4 drwx------ 3 1104 1107 4096 Jan 28 20:15 hsv3dojo
4 drwx------ 3 1104 1107 4096 Jan 18 14:16 hsv3electrs
4 drwxr-x--- 3 1104 1107 4096 Jan 28 20:15 hsv3explorer
4 drwxr-x--- 3 1104 1107 4096 Jan 31 19:57 .tor
```

### nodejs

Check nodejs directory permissions:

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-nodejs/`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-xr-x 3 root root 4096 Dec 21 23:29 _data
```

Check nodejs directory individual permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-nodejs/_data`

Example:

```
total 12
4 drwxr-xr-x 3 root      root      4096 Dec 21 23:29 .
4 drwxr-xr-x 3 root      root      4096 Dec 21 23:14 ..
4 drwxr-xr-x 2 "user" "user" 4096 Dec 21 23:29 logs
```

### nginx

Check nginx directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-nginx`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-xr-x 3 root root 4096 Dec 21 23:29 _data
```

Check nginx individual directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-nginx/_data`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:29 .
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 ..
4 drwxr-xr-x 2  100  101 4096 Dec 21 23:29 logs
```

### explorer

Check explorer directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-explorer`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Jan 18 13:54 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-xr-x 2 root root 4096 Jan 18 14:16 _data
```

Check explorer individual directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-explorer/_data`

Example:

```
total 32
 4 drwxr-xr-x 2 root      root       4096 Jan 18 14:16 .
 4 drwxr-xr-x 3 root      root       4096 Jan 18 13:54 ..
 0 -rw-r--r-- 1 "user" "user" 0 Jan 28 20:15 explorer-error.log
24 -rw-r--r-- 1 "user" "user" 20945 Jan 28 20:24 explorer-output.log
```

### mysql/db

Check mysql/db directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-mysql`

Example:

```
total 12
4 drwxr-xr-x 3 root root 4096 Dec 21 23:14 .
4 drwx------ 9 root root 4096 Jan 26 22:01 ..
4 drwxr-xr-x 5  999 root 4096 Jan 28 20:15 _data
```

Check mysql/db individual directory permissions: 

`sudo ls -lsa /mnt/usb/docker/volumes/my-dojo_data-mysql/_data`

Example:

```
total 122968
    4 drwxr-xr-x 5  999 root     4096 Jan 28 20:15 .
    4 drwxr-xr-x 3 root root     4096 Dec 21 23:14 ..
   32 -rw-rw---- 1  999 adm     32768 Jan 28 20:15 aria_log.00000001
    4 -rw-rw---- 1  999 adm        52 Jan 28 20:15 aria_log_control
   32 -rw-rw---- 1  999 adm     31577 Jan 28 20:15 ib_buffer_pool
12288 -rw-rw---- 1  999 adm  12582912 Feb  1 07:18 ibdata1
49152 -rw-rw---- 1  999 adm  50331648 Feb  1 07:18 ib_logfile0
49152 -rw-rw---- 1  999 adm  50331648 Feb  1 07:18 ib_logfile1
12288 -rw-rw---- 1  999 adm  12582912 Jan 28 20:15 ibtmp1
    0 -rw-rw---- 1  999 adm         0 Dec 21 23:29 multi-master.info
    4 drwx------ 2  999 adm      4096 Dec 21 23:29 mysql
    4 drwx------ 2  999 adm      4096 Dec 21 23:29 performance_schema
    4 drwx------ 2  999 adm      4096 Dec 21 23:29 samourai@002dmain
```
