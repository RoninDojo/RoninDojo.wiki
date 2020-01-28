# General Command Line Interface (CLI) commands used

### *This is an incomplete list!*

Shutdown device: `sudo shutdown`

Reboot device: `sudo reboot`

Change directory: `cd`

Go back: `CTRL+C`

Show the files/directories: `ls`

Show the long list for files/directories, includes hidden: `ls -la`

**Docker:**

Show files/directories in the docker container: `sudo docker container ls`

Docker info: `sudo docker info` or `sudo docker info | grep "Docker Root Dir:"`

Restart tor: `sudo docker restart tor`

Show Docker version: `sudo docker -v`

Docker status: `sudo systemctl status docker`

Make directory to mount Docker on USB: `sudo mkdir /mnt/usb/docker`

**Chmod**

Makes file executable: `sudo chmod +x ~/"file"`
 
**Pacman**

Sync & Upgrade: `sudo pacman -Syu`

Downloads and installs package: `sudo pacman -S "package"`

Downloads and installs git: `sudo pacman -S git`

**Drives** 

Show attached drives info: `sudo lsblk -f`

Shows mounted USB drive info: `sudo df -h /dev/sda1` or `sudo df -h /mnt/usb`

Format to ext4: `sudo mkfs.ext4 /dev/sda1`

Create USB mount directory: `sudo mkdir /mnt/usb`

Mount all drives: `sudo mount -a`

Check disc info: `df -h`

**Systemctl**

Reload daemon: `sudo systemctl daemon-reload`

Stop Docker: `sudo systemctl stop docker`

Start Docker: `sudo systemctl start docker` or `sudo systemctl enable docker`

Remove file: `sudo rm -r ~/"file"`

Remove file by force: `sudo rm -rf ~/"file"`

*Example*

If you need to remove Ronin to pull the repo again, such as changing branch:

`sudo rm -rf ~/RoninDojo`

**Git**

Clone git repository: `git clone "url"`

Clone a branch of repository(must choose branch, ie "development") : `git clone -b "development" "url"`

Switches to development branch: `git checkout development`
 
**Nano**

Launch file explorer: `sudo nano`

Then `CTRL+R` + `CTRL+T` this will bring you to the `home` directory from there you can explore and edit the files & directories of the system

To go back a directory `CTRL+O` then `CTRL+T`

# Dojo
 
### Usage: `sudo ./dojo.sh  "command"  "module" "options"`

**To use these commands you must be in the correct directory**

So first:

`cd dojo/docker/my-dojo`

**Available commands:**

Display the help message: `help` 

Launch a bitcoin-cli console for interacting with bitcoind RPC API: `bitcoin-cli` 

Free disk space by deleting docker dangling images and images of previous versions: `clean` 

Install your Dojo: `install`

**Logs**

----

`sudo logs "module" "options"`

**Examples**

For logs:

`sudo ./dojo.sh logs api`

For error logs:

`sudo ./dojo.sh logs api -d error -n 500`

This shows the Api errors for up to 500 lines

Display the logs of your Dojo. Use `CTRL+C` to stop the logs. 

**Available modules:**

Display the logs of all containers: `sudo ./dojo.sh logs` 

Display the logs of bitcoind: `sudo ./dojo.sh logs bitcoind`

Display the logs of the MySQL database: `sudo ./dojo.sh logs db` 

Display the logs of tor: `sudo ./dojo.sh logs tor`

Display the logs of the REST API (nodejs): `sudo ./dojo.sh logs api`

Display the logs of the Tracker (nodejs): `sudo ./dojo.sh logs tracker`

Display the logs of the pushTx API (nodejs): `sudo ./dojo.sh logs pushtx`

Display the logs of the Orchestrator (nodejs): `sudo ./dojo.sh logs pushtx-orchest`

**Available options:** _(for api, tracker, pushtx and pushtx-orchest modules):_

Select the type of log to be displayed. VALUE can be output (default) or error: `-d [VALUE]`

Display the last VALUE lines: ` -n [VALUE]`

----
**Other information**

Show current blockchain info: `sudo ./dojo.sh bitcoin-cli getblockchaininfo`

Show Dojo network info: `sudo ./dojo.sh bitcoin-cli getnetworkinfo` or `sudo ./dojo.sh bitcoin-cli --getinfo`

----

Display the Tor onion address allowing your wallet to access your Dojo: `sudo ./dojo.sh onion` 

Restart your Dojo: `sudo ./dojo.sh restart` 

Start your Dojo: `sudo ./dojo.sh start` 

Stop your Dojo: `sudo ./dojo.sh stop` 

Delete your Dojo. **Be careful! This command will also remove all data**: `sudo ./dojo.sh uninstall` 

Upgrade your Dojo: `sudo ./dojo.sh upgrade` 

Display the version of dojo: `sudo ./dojo.sh version` 