The first thing you need to do to turn the UX481 into a hackintosh is to have : 
* 4GB USB Stick min - 16GB USB Stick is recommended
* macrecovery.py 
* Python 3

# Part 1 : Install Python :

To download Python3, please go to this page, which is the official Python page: [https://www.python.org/downloads/](https://www.python.org/downloads/) and download the latest version

![image](https://github.com/UsedDiscord/ASUS-ZenBook-Duo-14-UX481-Hackintosh/assets/57113628/29d5cf39-e0f0-41a8-9c2f-67604ebda2bc)

Python is necessary and required for the rest, and will enable you to legally download a MacOS image in DMG format.

# Part 2 : Downloading macOS :

To download macOS, we use macrecovery.py via Python. It's also possible to download macrecovery.py via a copy of OpenCorePkg found on acidanthera's GitHub : [https://github.com/acidanthera/OpenCorePkg/releases](https://github.com/acidanthera/OpenCorePkg/releases) 
To save time, and to resolve bugs later, you can now download the DEBUG version of OpenCore.

We extract everything, and then go to the Utilities folder, then macrecovery. 

We open a Terminal - CMD in the macrecovery folder and, depending on the version of MacOS we want, we'll type :

```sh
# Lion (10.7):
python3 macrecovery.py -b Mac-2E6FAB96566FE58C -m 00000000000F25Y00 download
python3 macrecovery.py -b Mac-C3EC7CD22292981F -m 00000000000F0HM00 download

# Mountain Lion (10.8):
python3 macrecovery.py -b Mac-7DF2A3B5E5D671ED -m 00000000000F65100 download

# Mavericks (10.9):
python3 macrecovery.py -b Mac-F60DEB81FF30ACF6 -m 00000000000FNN100 download

# Yosemite (10.10):
python3 macrecovery.py -b Mac-E43C1C25D4880AD6 -m 00000000000GDVW00 download

# El Capitan (10.11):
python3 macrecovery.py -b Mac-FFE5EF870D7BA81A -m 00000000000GQRX00 download

# Sierra (10.12):
python3 macrecovery.py -b Mac-77F17D7DA9285301 -m 00000000000J0DX00 download

# High Sierra (10.13)
python3 macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000J80300 download
python3 macrecovery.py -b Mac-BE088AF8C5EB4FA2 -m 00000000000J80300 download

# Mojave (10.14)
python3 macrecovery.py -b Mac-7BA5B2DFE22DDD8C -m 00000000000KXPG00 download

# Catalina (10.15)
python3 macrecovery.py -b Mac-00BE6ED71E35EB86 -m 00000000000000000 download

# Big Sur (11)
python3 macrecovery.py -b Mac-42FD25EABCABB274 -m 00000000000000000 download

# Monterey (12)
python3 macrecovery.py -b Mac-FFE5EF870D7BA81A -m 00000000000000000 download

# Latest version
# ie. Ventura (13)
python3 macrecovery.py -b Mac-4B682C642B45593E -m 00000000000000000 download
```

macrecovery.py will download various files, including 2 that will be useful to us: 

* BaseSystem.dmg
* BaseSystem.chunklist

# Part 3 : Making Installer : 

To make the installer, **we need to format the USB key** and add macOS to it. To do this, we have 3 options; 

* Disk Management Method
* Rufus
* Diskpart
