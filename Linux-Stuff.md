# > Linux Cheatsheet

**Turn a script into an executable**
```
chmod +x {scriptname}
```


## **Extra Info**
[Example Link](Example.com)
***

***
# > Installing Cockpit and plugins on Ubuntu 22.04
***

**Update and Upgrade**

```
    sudo apt update && sudo apt upgrade -y
```

**Install net tools**
```
    sudo apt net-tools
```

**Install cockpit itself**
```
    sudo apt install cockpit
```

**Install network manager**
```
    sudo apt install cockpit-networkmanager
```

**Install Cockpit-Navigator**

```
    wget https://github.com/45Drives/cockpit-navigator/releases/download/v0.5.10/cockpit-navigator_0.5.10-1focal_all.deb
```

```
    sudo apt install ./cockpit-navigator_0.5.10-1focal_all.deb
    or
    curl -sSL https://repo.45drives.com/setup -o setup-repo.sh
```

```
    sudo bash setup-repo.sh
````

**Install certificates**

```
sudo apt install make
sudo apt install npm
git clone https://github.com/skobyda/cockpit-certificates.git
cd cockpit-certificates
make
```






## **Extra Info**

[Cockpit Project](https://cockpit-project.org/applications)

[Cockpit Certificates](https://github.com/cockpit-project/cockpit-certificates)



***
# > Installing MailCow
***

**Update and Upgrade**

```
    sudo apt update && sudo apt upgrade -y
```

_Prep_

```
sudo -i 

apt update && apt upgrade -y

apt install curl nano git apt-transport-https ca-certificates gnupg2 software-properties-common -y
```

**Install Docker**
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
   
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list
   
apt install docker-ce docker-ce-cli -y  
```

**Install Docker Compose**

```
curl -L https://github.com/docker/compose/releases/download/v$(curl -Ls https://www.servercow.de/docker-compose/latest.php)/docker-compose-$(uname -s)-$(uname -m) > /usr/local/bin/docker-compose 

chmod +x /usr/local/bin/docker-compose

cd /opt

git clone https://github.com/mailcow/mailcow-dockerized

cd mailcow-dockerized

./generate_config.sh

docker-compose pull

docker-compose up -d
```

**Optional: Remove obsolete docker version warning**

```

nano mailcow.conf

obsolete docker version -> docker-compose.yml -> remove the whole "version: xx" line
```

**Optional: Commands**

```
cd /opt/mailcow-dockerized

docker-compose down
```

**Notes**
- Remember not to use your email login for the admin panel

## **Extra Info**

[Mailcow website](https://mailcow.email/)

[Mailcow install tutorial](https://www.bennetrichter.de/en/tutorials/mailcow-dockerized/)






