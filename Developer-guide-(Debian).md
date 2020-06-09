### Contents:
1. [Install NVM](#1-install-nvm)
1. [Install yarn](#2-install-yarn)
1. [Download Kibana sources](#3-download-kibana-sources)
1. [Download plugin sources](#4-download-plugin-sources)
1. [Install dependencies](#5-install-dependencies)
1. [Launch ElasticSearch and Kibana](#6-launch-elasticsearch-and-kibana)
1. [Building the plugin distributable](#7-building-the-plugin-distributable)

_note: this guide was tested on Debian installation. It may or may not work for other Linux distributions or other operation systems._

-----
## Setting up Kibana Plugin Development

### 1. Install NVM
``` bash
apt-get install build-essential libssl-dev
curl https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash
source ~/.profile
```

### 2. Install yarn
``` bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```

### 3. Download Kibana sources
``` bash
git clone https://github.com/elastic/kibana.git kibana
cd kibana
nvm install
```

 (optional) Checkout a specific version of Kibana
``` bash
git checkout your_version_number
```

### 4. Download plugin sources
``` bash
mkdir plugins && cd plugins
git clone https://github.com/PanDAWMS/InVEx-ParCoords-Kibana.git invex-parcoords
cd invex-parcoords
```

### 5. Install dependencies

Run `nvm use` to install required node version using Node Version Manager.

Run `yarn kbn bootstrap` to install dependencies. This might take a while, so take a nice warm cup of tea, while it is installing. ☕

### 6. Launch ElasticSearch and Kibana

Open a separate console window and run the following code to launch the ElasticSearch instance:
``` bash
cd kibana
nvm use
yarn es snapshot
```

Then, open another console window and run the following to launch Kibana:
``` bash
cd kibana/plugins/invex-parcoords
nvm use
NODE_OPTIONS="--max-old-space=8000" yarn start 
```

### 7. Building the plugin distributable

Use this in case you want to send this plugin to somebody, or install it on any instance of Kibana:
``` bash
cd kibana/plugins/invex-parcoords
nvm use
yarn build
```
Your plugin will be located in `kibana/plugins/invex-parcoords/build` folder in a zip-archive.
Please refer to [[plugin installation guide|Plugin-installation-guide-(Debian)]] for installation instructions.


