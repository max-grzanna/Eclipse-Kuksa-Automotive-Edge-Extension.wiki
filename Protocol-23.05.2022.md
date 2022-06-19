BoschIO
## Protocol: Eclipse Kuksa Edge Extension

### Date:
Week: 16.05. – 22.05.2022

### Participants:
* Johannes Kristan
* Christina Brendler
* Christoph Kellermann
* Marvin Engert
* Max Grzanna

### Progress:
Intentions: 
* Continue scripting to setup Kubernetes distribution
* Scripting to deploy kuksa-cloud into cluster
* Begin with the exchange of the Ambassador Component in Kuksa Cloud
* Setting up a debian vm
* Installing Eclipse Kanto into the vm



Accomplishments: 
Begin of the second sprint
* implemented script to install k3s, helm and finally deploy kuksa-cloud into k3s cluster
* had problems with deprecated Kubernetes APIs and k3s
* solution: update the API gateway (Ambassador) to newer version called Emissary Ingress
* BoschIO is helping with replacing Ambassador, introduced another contact person
* Installed VirtualBox and Vagrant
* Building Vagrant file for setting up a debian vm with VirtualBox
* Included scripts inside the vagrant file for installing Eclipse Kanto into the vm
* swap script into a shell file
* verified that Eclipse Kanto is running