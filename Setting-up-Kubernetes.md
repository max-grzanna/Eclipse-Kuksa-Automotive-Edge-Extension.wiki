# Set up Kubernetes distribution
For setting up the Kubernetes cluster locally, we use [K3s](https://k3s.io/). 

## Set up on Windows Systems
1. Install Windows subsystem for Linux (WSL)  
`wsl --install`   
2. Choose Ubuntu 20.4 LTS as Linux distribution.  
`wsl --install -d ubuntu-20.04`  
3. Prepare Linux for K3s Install
In order to install K3s within WSL, set systemd as the init system in WSL.  
`sudo -b unshare --pid --fork --mount-proc /lib/systemd/systemd --system-unit=basic.target`  
`sudo -E nsenter --all -t $(pgrep -xo systemd) runuser -P -l $USER -c "exec $SHELL"`  
`sudo update-alternatives --set iptables /usr/sbin/iptables-legacy`  

4. Install K3s using the following command:  
`sudo curl -sfL https://get.k3s.io | sh -`

## Set up on Linux based Systems
1. Install K3s using the following command:  
`sudo curl -sfL https://get.k3s.io | sh -`

## Cluster Access
To use command line tools like Helm or kubectl, a proper configuration of the kubeconfig file is needed.  


Set KUBECONFIG environment variable:    
`export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`

## Install Helm
Official Documentation for installation instructions: [Install Helm](https://helm.sh/docs/intro/install/)

Install by script:
```bash
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```
