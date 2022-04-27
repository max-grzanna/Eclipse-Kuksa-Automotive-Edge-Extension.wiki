# Evaluation of distributions

## Microk8s

- runs on all operation systems
- ressource footprint quite high - recommended are 4G Ram 50gb drive and 2CPU
- runs inside of VM like multipass (mac)
- supports local image registry - may be useful for helm charts? Docs for kuksa say that kuksa specific containers should be pushed to a private container registry

## Minikube

- also on all systems
- needs hypervisor like virtualbox or hyperkit
- high consumption
- not as close to the use case (IoT and edge computing)
- used it a while ago - easy setup 

## K3s

- BoschIO proven?
- lightweight and easy setup
- works probably inside WSL2
- close to usecase
- cluster could be quite ressource intensive - better if we work with extreme lightweight setup in regards of the distro
- helm support out of the box


### Conclusion

- all distos use containerd as runtime 
- Scripting the K3s installation seems to be more easy than to configure a VM or hypervisor 
  - Install binaries 
  - Install Helm and maybe other plugins?
  - should be ready to go
 

If something with K3s is not working (windows) K3d could be a solution. It is K3s in a docker container.
