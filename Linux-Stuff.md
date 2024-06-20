# Installing Cockpit on Ubuntu 22.04
***

**Update and Upgrade**

```
    sudo apt update && sudo apt upgrade -y
```

```
    sudo apt net-tools
```

```
    sudo apt install cockpit
```

```
    sudo apt install cockpit-networkmanager
```


**Install certificates**

```
sudo apt install make
sudo apt install npm
git clone https://github.com/skobyda/cockpit-certificates.git
cd cockpit-certificates
make
```



**Cockpit-Navigator**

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


## **Extra Info**

[Cockpit Project](https://cockpit-project.org/applications)

[Cockpit Certificates](https://github.com/cockpit-project/cockpit-certificates)


