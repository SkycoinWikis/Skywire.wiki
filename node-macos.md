![Skywire](../../Images/blob/master/headers/skywire.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**SOFTWARE**](../../SkycoinProject/wiki#software) » [**SKYWIRE**](./) » **MACOS NODE**

# Skywire node on macOS

> needs update see https://github.com/SkycoinProject/skywire-mainnet/wiki

<!-- Source: https://skywug.net/forum/Thread-How-to-set-up-Skywire-on-a-Mac)

## Preparations

#### 1. GO
First make sure you have got **GO** installed and set up your **Environment Variables**. If not follow [this](../../CX/wiki/Installation-go) instruction.

#### 2. HOMEBREW, NODE.JS and GIT
To download and install skywire we need **Homebrew, node.js and git**. You can download and install them by pressing <kbd>&#8984;</kbd> + <kbd>Space</kbd> and typing in `Terminal` to start Terminal, then typing in the following commands:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”
brew install node
npm install git
```

## Skywire

### Installation

1. Open your terminal and type in the following commands:

```bash
mkdir -p $GOPATH/src/github.com/skycoin
cd $GOPATH/src/github.com/skycoin
git clone https://github.com/skycoin/skywire.git
cd $GOPATH/src/github.com/skycoin/skywire/cmd
go install ./…
```

### Run

To use Skywire you have to open 2 git bash windows: one for the **manager** and one for the **node**

1. Open 2 terminal windows and type in the following commands:

**Window 1 - Manager**
```bash
cd $GOPATH/bin
./manager -web-dir ${GOPATH}/src/github.com/skycoin/skywire/static/skywire-manager
```

**Window 2 - Node**
```bash
cd $GOPATH/bin
./node -connect-manager -manager-address :5998 -manager-web :8000 -discovery-address testnet.skywire.skycoin.com:5999-028ec969bdeb92a1991bb19c948645ac8150468a6919113061899051409de3f243 -address :5000 -web-port :6001
```

2. Now launch your browser and navigate to http://127.0.0.1:8000

3. Change the default password (1234) to a new password of your choice.
-->