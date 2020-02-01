# Table of Contents
1. [**Using RoninDojo with a Secondary Backup Drive**](https://github.com/RoninDojo/RoninDojo/wiki/Moving-&-Backing-Up-Data#using-ronindojo-with-a-secondary-backup-drive)
2. [**WinSCP Copy Data from Windows10 to RoninDojo**](https://github.com/RoninDojo/RoninDojo/wiki/Moving-&-Backing-Up-Data#winscp-copy-data-from-windows10-to-ronindojo)
3. [**Existing Dojo IBD Transfer**](https://github.com/RoninDojo/RoninDojo/wiki/Moving-&-Backing-Up-Data#existing-dojo-ibd-transfer)


## Using RoninDojo with a Secondary Backup Drive

See this [playlist](https://www.youtube.com/watch?v=DgDooPSAPSQ&list=PLdBz58WJ1FttVOkY4fXOUvWqDXHn8QBQ-&index=2&t=0s).

Follow this playlist and you will be able to use a secondary SSD or HDD to store a copy of the blockchain data from your RoninDojo. 

This has a very big advantage. If RoninDojo ever has a massive failure, having this data on hand will reduce your setup time when starting fresh. 

If done right, you could reduce setup time from about 2 days to just a couple of hours. This is because the blockchain takes such a long time to download when starting fresh without a backup copy.

Or check out some videos individually. Please read all video descriptions.

[Format, Mount, and Start a New Backup Drive](https://www.youtube.com/watch?v=p0G-9f8VFVs)

[Mounting an Existing Backup Drive](https://www.youtube.com/watch?v=DgDooPSAPSQ)

## WinSCP Copy Data from Windows10 to RoninDojo

See this [playlist](https://www.youtube.com/playlist?list=PLdBz58WJ1Ftvz3Z8z-dV02tuxyHKyzffU).

Want to download a copy of the blockchain on that speedy Windows10 video game computer and transfer to your RoninDojo on the same local network?

It is not too difficult, see the playlist below!

This will reduce a RoninDojo setup time from about 3 days to around half a day. This is because the blockchain takes such a long time to download when starting fresh without a backup copy.

## Existing Dojo IBD Transfer

If you've run into an issue where you cant fix your existing Dojo you can move the chainstate to preserve it, so you can uninstall Dojo and reinstall then moving the chainstate back to Dojo, this will save you significant time and bandwidth as you don't have to re validate the entire blockchain again.

Below is a guide to move the chainstate to a different location on your drive so you can uninstall & reinstall Dojo to fix errors that might persist. By doing this you save considerable time not having to IBD all over again! 

To move the chainstate run these commands in CL:

1. `sudo su`

2. `mkdir /mnt/usb/bitcoin`

3. `cd /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data`

4. `mv blocks chainstate /mnt/usb/bitcoin`

Log back in as original user:

`sudo su "username"`

Now using RoninUI:

1. **Uninstall Dojo**

2. **Install Dojo**

3. **Stop Dojo**

Now your going to remove the new chainstate and replace with the one you copied before uninstall:

1. `sudo su`

2. `cd /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data`

3. `rm -rf blocks chainstate`

4. `cd /mnt/usb/bitcoin`

5. `mv blocks chainstate cd /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data/`

6. `cd ..`

7. `sudo chown -R 1105:1108 /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data/*`

Now verify the permissions are correct:

`ls -lsa /mnt/usb/docker/volumes/my-dojo_data-bitcoind/_data/*`

You should see something similar to the following:


   ```4 drwxr-xr-x 5 1105 1108    4096 Oct 16 14:27 .

   4 drwxr-xr-x 3 root root    4096 Oct 13 09:59 ..

   4 -rw------- 1 1105 1108      37 Oct 13 10:13 banlist.dat

   4 -rw------- 1 1105 1108       3 Oct 16 04:41 bitcoind.pid

 124 drwx------ 3 1105 1108  122880 Oct 15 19:39 blocks

  72 drwx------ 2 1105 1108   69632 Oct 16 10:01 chainstate

 828 -rw------- 1 1105 1108  839728 Oct 16 14:21 debug.log

 244 -rw------- 1 1105 1108  247985 Oct 15 04:24 fee_estimates.dat

   4 drwx------ 3 1105 1108    4096 Oct  5 08:34 indexes
 
  0 -rw------- 1 1105 1108       0 Oct 13 10:13 .lock

   4 -rw------- 1 1105 1108      17 Oct 13 10:23 mempool.dat

3416 -rw------- 1 1105 1108 3493924 Oct 16 14:27 peers.dat

```
