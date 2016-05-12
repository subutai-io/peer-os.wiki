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
echo "deb http://download.virtualbox.org/virtualbox/debian vivid contrib" >> /etc/apt/sources.list
wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -
apt-get update && sudo apt-get upgrade -y
apt-get install snappy-tools bzr -y
 
#Virtual Box installation steps
 
apt-get install build-essential dkms unzip wget sshpass -y
apt-get install VirtualBox-4.3 -y
usermod -aG vboxusers ubuntu #
/etc/init.d/vboxdrv setup
wget http://download.virtualbox.org/virtualbox/4.3.28/Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack
VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack
 
# phpvirtualbox installation steps
 
apt-get install apache2 php5 php5-mysql libapache2-mod-php5 php-soap -y
/etc/init.d/apache2 restart
wget http://sourceforge.net/projects/phpvirtualbox/files/phpvirtualbox-4.3-3.zip
unzip phpvirtualbox-4.3-3.zip
mv phpvirtualbox-4.3-3 /var/www/html/phpvirtualbox
cp /var/www/html/phpvirtualbox/config.php-example /var/www/html/phpvirtualbox/config.php
 
#User configuration steps
 
sed -i.bak 's/^\(var $username =\).*/\1 \"ubuntu\"; /' /var/www/html/phpvirtualbox/config.php
sed -i.bak 's/^\(var $password =\).*/\1 \"ubuntu\"; /'  /var/www/html/phpvirtualbox/config.php
echo "VBOXWEB_USER=ubuntu" > /etc/default/virtualbox
/etc/init.d/vboxweb-service start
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
VBoxManage modifyvm snappy --bridgeadapter `route -n | grep ^0.0.0.0 | awk '{print }'`
```

**Install git:**

`apt-get install git`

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

On new server you don't have _~/.ssh_ dir. For create it, just run
```
ssh localhost
```
and answer 'yes' on question "Are you sure you want to continue connecting (yes/no)?"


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