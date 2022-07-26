## Provisions

* Set up the [Eclipse Kanto Runtime](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/wiki/Setting-up-Eclipse-Kanto-Runtime)
* Installation of Python3 inclusive pip3
* Installation of Docker 
* Installation of Git
* Installation of GitHub CLI
* Installation of an editor (i.e. vim)

## Configure your local registry as an insecure one

Edit the config.json in the kanto container-management:
* `cd /etc/container-management`
* `vim config.json`
* add: "containers":{"insecure-registries":["localhost:5000"]}
* `sudo systemctl restart container-management.service`

## Create Directories where container will be running

* `sudo mkdir kuksaval.config && sudo mkdir kuksa.gps.feeder.config && sudo mkdir kuksaval.config && sudo mkdir kuksa.dbc.feeder.config`

## Get Images of kuksa.val, kuksa-gps-feeder, kuksa-dbc-feeder and kuksa-kanto-app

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

get recent version of Kuksa-Kanto-App image (i.e.):
* login via authentication token: `gh auth login`
* checkout pull request for Kuksa-Kanto-App: `gh pr checkout 284`
* clone sub module ditto-clients-python: `cd kuksa.val/kuksa_apps/kanto && rmdir ditto-clients-python && git clone https://github.com/eclipse/ditto-clients-python.git`
* build image: `cd kuksa.val/kuksa_apps/kanto && docker build .`
* exemplary image id: 7a41b23ec094

## Create local registry and push images to it

* create local registry: `docker run -d -p 5000:5000 --name registry registry:2`
* tag image (i.e.): `docker image tag 2d5652161267 localhost:5000/kuksa-val-image`
* push image (i.e.): `docker push localhost:5000/kuksa-val-image`
* repeat tag and push for all the images so that at the end there are the images "kuksa-val-image", "kuksa-gps-feeder-image", "kuksa-dbc-feeder-iamge" and "kuksa-kanto-image" in the local repository

## Create containers using the images with Kanto

* kuksa.val: `sudo kanto-cm create -n kuksa-val localhost:5000/kuksa-val-image:latest --mp /home/vagrant/kuksaval.config/:/config --network host --e LOG_LEVEL=ALL --i --t`
* kuksa-gps-feeder: `sudo kanto-cm create -n kuksa-gps-feeder localhost:5000/kuksa-gps-feeder-image:latest --network host --mp /home/vagrant/kuksa.gps.feeder.config/:/config --i --t`
* kuksa-dbc-feeder: `sudo kanto-cm create -n kuksa-dbc-feeder localhost:5000/kuksa-dbc-feeder-image:latest --network host --mp /home/vagrant/kuksa.dbc.feeder.config/:/config --i --t`
* kuksa-kanto-app: `sudo kanto-cm create -n kuksa-kanto localhost:5000/kuksa-kanto-image:latest --i --t --network host`

## Start the containers

* `sudo kanto-cm start -n kuksa-val`
* `sudo kanto-cm start -n kuksa-gps-feeder`
* `sudo kanto-cm start -n kuksa-dbc-feeder`
* `sudo kanto-cm start -n kuksa-kanto`

If the containers do not start because of a cgroup error, try: `sudo mkdir /sys/fs/cgroup/systemd && sudo mount -t cgroup -o none,name=systemd cgroup /sys/fs/cgroup/systemd`

## Verify that the containers are running

* `sudo kanto-cm list`