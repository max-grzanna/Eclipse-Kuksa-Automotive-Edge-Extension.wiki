# Evaluation of distributions

## Microk8s

- available on all operation systems
- ressource footprint quite high - recommended are 4G Ram 50gb drive and 2 cores
- runs inside of VM like multipass (mac) or hyper-v (windows)
- supports local image registry - may be useful for helm charts? Docs for kuksa say that kuksa specific containers should be pushed to a private container registry

## Minikube
- similar to Microk8s
- also available on all systems
- needs hypervisor like virtualbox or hyperkit
- not as close to the use case (IoT and edge computing)
- used it a while ago - easy setup 
- helm support out of the box

## K3s

- BoschIO proven?
- lightweight and easy setup
- works inside WSL2
- close to usecase
- helm support out of the box


### Conclusion

- all distros use containerd as runtime 
- Scripting the K3s installation seems to be more easy than to configure a VM or hypervisor 
  - only the binary have to be installed
  - properly set up kubeconfig to use helm
- ressource consumption from Minikube and Microk8s seem to be way higher compared to K3s
- cluster could be quite ressource intensive - better if we work with an extreme lightweight setup in regards of the distro



#### Notice
If something with K3s is not working (windows) K3d could be a solution. It is K3s in a docker container. 

