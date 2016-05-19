### Following steps will help you to install Ubuntu server and Subutai Social on it.

You can choose any server to install:
* [Ubuntu 15.10 (Wily Werewolf)](http://releases.ubuntu.com/15.10/)
* [Ubuntu 16.04 (Xenial Xerus)](http://releases.ubuntu.com/16.04/)

Server installation won't take a lot of time but here is it two points you have to note:
* While installing when you will be asked to configure update management choose "No automatic updates"
* While installing when you will be asked about 'Software selection' choose "OpenSSH Server"

Go to your router 'Virtual servers' and open **22** port for your **server IP**

### Packages required

The rest is simple. We are going to run VM with Snappy on it and subutai snap installed on it. For this we need to install the following packages. Copy this script on you server, make it executable and run with '**sudo ./packages_install.sh**'

**How to do this:**

Run '**nano**' and copy there the script below (Ctrl+C) and save it with the name '**packages_install.sh**'
```bash
#!/bin/bash
 
#Don't forget to enable Vt-x in BIOS
 
# Upgrade your system, add following to you sources and install snappy-tools to be able to build snaps
add-apt-repository ppa:snappy-dev/tools -y
apt-get update && sudo apt-get upgrade -y
apt-get install snappy-tools bzr -y
 
#Virtual Box installation steps 
apt-get install build-essential dkms unzip wget sshpass -y

echo "deb http://download.virtualbox.org/virtualbox/debian `lsb_release -cs` contrib" >> /etc/apt/sources.list.d/virtualbox.list
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -

apt-get update
apt-get install virtualbox-5.0 -y

# Note: In this step - need manually accept license
apt-get install virtualbox-ext-pack -y

```
**Then execute**
```bash
chmod +x packages_install.sh
sudo ./packages_install.sh
```

**Run these commands to get Snappy image and import it properly**

```bash
wget "https://cdn.subut.ai:8338/kurjun/rest/file/get?name=snappy.ova" -O snappy.ova
VBoxManage import snappy.ova
```

**Install git:**

`sudo apt-get install git -y`

Now lets clone **subos** repository and deploy one RH host

Copy this script on your server, make it executable and run with '**./getRepo.sh**'. See instruction above for '**packages_install.sh/**'.
```bash
#!/bin/bash
cd $HOME
git clone https://github.com/subutai-io/subos.git
cd  subos
git checkout dev
git pull
```

**Deployment**

Create ssh-key for your user:
```bash
ssh-keygen -t rsa
```
use default options _(just press Enter on questions)_


To create a RH you run this:

```bash
cd ~/subos
./autobuild.sh -v
```

**Import Management**

After this step an IP of a newly built RH will be shown in form of command: **ssh root@IP**. Get the **IP** and execute it in a form **ssh ubuntu@IP**. Then execute:

`sudo subutai import management`

**Open ports for your MH** 

Go to your router 'Virtual servers' and open 8000-9000 port for your MH.

Enjoy your **Subutai**. 