![Skywire](../../Images/blob/master/headers/skywire.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**SOFTWARE**](../../SkycoinProject/wiki#software) » [**SKYWIRE**](./) » **WINDOWS NODE**

# Skywire node on Windows

> needs update see https://github.com/SkycoinProject/skywire-mainnet/wiki

<-- Source: https://skywug.net/forum/Thread-Skywire-node-on-Windows -->

<-- ## Preparations -->

#### 1. GO
First make sure you have got **GO** installed and set up your **Environment Variables**. If not follow [this](../../CX/wiki/Installation-go) instruction.

#### 2. GIT
To download and install skywire we need **git**. You can download it from https://git-scm.com/downloads.

## Skywire

### Installation

1. Open **git bash window** with a right click and selecting `Git Bash Here`

2. To download Skywire, insert the following lines:

```bash
mkdir.exe -p $GOPATH/src/github.com/skycoin
cd $GOPATH/src/github.com/skycoin
git clone -b master https://github.com/skycoin/skywire.git
```
3. To build the skywire binaries run the following commands in the git bash window:

```bash
cd $GOPATH/src/github.com/skycoin/skywire/cmd
go install ./...
```

### Run

To use Skywire you have to open 2 git bash windows: one for the **manager** and one for the **node**

1. Open 2 git bash windows and type in the following commands:

**Window 1 - Manager**
```bash
cd $GOPATH/bin
skywire-manager.exe -web-dir ${GOPATH}/src/github.com/skycoin/skywire/static/skywire-manager-src/dist
```

**Window 2 - Node**
```bash
cd $GOPATH/bin
skywire-node.exe -connect-manager -manager-address :5998 -manager-web :8000 -discovery-address testnet.skywire.skycoin.com:5999-028ec969bdeb92a1991bb19c948645ac8150468a6919113061899051409de3f243 -address :5000 -web-port :6001
```

2. Now launch your browser and navigate to http://127.0.0.1:8000

3. Change the default password (1234) to a new password of your choice.

### Scripts for automated manager and node starting.

To automate the starting of the manager and node you can make yourself two bash files. You just have to create two new files, copy paste the following scripts into them and save them with the ending **.sh**.

Note that they only work when **git** is installed.

**skywire_start.sh**

```bash
#!/bin/bash
# Start script for skywire monitor and node

# Skywire Manager Start
cd $GOPATH/bin
skywire-manager.exe -web-dir ${GOPATH}/src/github.com/skycoin/skywire/static/skywire-manager-src/dist &

# Skywire Node Start
skywire-node.exe -connect-manager -manager-address :5998 -manager-web :8000 -discovery-address testnet.skywire.skycoin.com:5999-028ec969bdeb92a1991bb19c948645ac8150468a6919113061899051409de3f243  -address :5000 -web-port :6001 &

# Launch Browser
start http://127.0.0.1:8000/#/
```

**skywire_stop.sh**
```bash
#!/bin/bash
# Script to shutdown skywire monitor and node

# Skywire Manager Stop
export managerpid=`ps |grep manager |gawk '{ print $1 }'`
kill -9 $managerpid

# Skywire Node Stop
export nodepid=`ps |grep node |gawk '{ print $1 }'`
kill -9 $nodepid
```
-->