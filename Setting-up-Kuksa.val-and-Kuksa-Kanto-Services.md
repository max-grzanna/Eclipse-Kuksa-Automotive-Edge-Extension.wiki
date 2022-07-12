# Provisions

* Set up the [Eclipse Kanto Runtim](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/wiki/Setting-up-Eclipse-Kanto-Runtime)
* Installation of Python3 inclusive pip3
* Installation of Docker 
* Installation of Git
* Installation of GitHub CLI
* Installation of an editor (i.e. vim)

# Configure your local registry as an insecure one

Edit the config.json in the kanto container-management:
* `cd /etc/container-management`
* `vim config.json`
* add: "containers":{"insecure-registries":["localhost:5000"]}

# Create Directories where container will be running

* `sudo mkdir kuksaval.config && sudo mkdir kuksa.gps.feeder.config && sudo mkdir kuksaval.config && sudo mkdir kuksa.dbc.feeder.config`

# Get Images of kuksa.val, kuksa-gps-feeder, kuksa-dbc-feeder and kuksa-kanto-app

get recent version of Kuksa.val image (i.e.): 
* `wget https://github.com/eclipse/kuksa.val/releases/download/0.2.1/kuksa-val-0.2.1-amd64.tar.xz`
* `docker load < kuksa-gps-feeder-0.2.1-amd64.tar.xz`
* exemplary image id: 2d5652161267

get recent version of Kuksa-gps-feeder image (i.e.): 
* `wget https://github.com/eclipse/kuksa.val/releases/download/0.2.1/kuksa-gps-feeder-0.2.1-amd64.tar.xz`
* `docker load < kuksa-gps-feeder-0.2.1-amd64.tar.xz`
* exemplary image id: 45ed8d1950d4

get recent version of Kuksa-dbc-feeder image (i.e.):
* `git checkout https://github.com/eclipse/kuksa.val.git`
* `cd kuksaval/kuksa.val/kuksa_feeders/dbc2val`
* `docker build .`
* exemplary image id: c47bb8c24ede

get recent version of Kuksa-Kanto-App (i.e.):
* login via authentication token: `gh auth login`
* checkout pull request for Kuksa-Kanto-App: `gh pr checkout 284`
* clone sub module ditto-clients-python: `cd kuksa.val/kuksa_apps/kanto && rmdir ditto-clients-python && git clone https://github.com/eclipse/ditto-clients-python.git`
* build image: `cd kuksa.val/kuksa_apps/kanto && docker build .`
* exemplary image id: 7a41b23ec094

