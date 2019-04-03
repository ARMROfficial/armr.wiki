## Getting Started

### Requirements

- Trusted P2P Peer
- MongoDB Server >= v3.4

### Installation

```sh
npm install bitcore-lib
```

```sh
bower install bitcore-lib
```

## Setup Guide

### 1. Setup Bitcore config

<details>
<summary>Example bitcore.config.json</summary>
<br>

```json
{
  "bitcoreNode": {
    "chains": {
      "ARMR": {
        "mainnet": {
          "chainSource": "p2p",
          "trustedPeers": [
            {
              "host": "127.0.0.1",
              "port": 16560
            }
          ],
          "rpc": {
            "host": "127.0.0.1",
            "port": 17570,
            "username": "username",
            "password": "password" }
          }
       }
    }
  }
}
```

</details>

### 2. Setup ARMR Node

<details>
<summary>Example ARMR Mainnet Config</summary>

```sh
whitelist=127.0.0.1
txindex=0
listen=1
server=1
irc=1
upnp=1

# Make sure port & rpcport matches the
# bitcore.config.json ports for BTC mainnet

# if using Bitcoin Core v0.17+ prefix
# [main]

port=16560
rpcport=17570
rpcallowip=127.0.0.1

rpcuser=username
rpcpassword=password
```

</details>

### 3. Run ARMR node

<details>
<summary>Example Starting ARMR Node</summary>

```sh
# Path to your ARMR application and path to the config above
ARMRd -datadir=~/.ARMR
```

</details>

### 4. Start Bitcore

```sh
npm run node
```