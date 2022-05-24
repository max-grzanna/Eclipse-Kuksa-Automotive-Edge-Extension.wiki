For setting up the Kanto Runtime, we use [VirtualBox](https://www.virtualbox.org/).

## Installing VirtualBox
### On Windows
1. Disable Hyper-V:  
`Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All` or manually:  
Control Panel --> Programs and Features --> Turn Windows Features on or off --> uncheck Hyper-V  
2. Restart your PC
3. Install VirtualBox:  
Get the latest version of [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and install it

### On Linux
1. Download and install VirtualBox using the following command:  
`sudo apt-get install virtualbox`   
2. Install the VirtualBox Extension Pack using the following command:  
`sudo apt-get install virtualbox—ext–pack`

## Installing Vagrant
We are using [Vagrant](https://www.vagrantup.com/) for automating the set up.

Download and install Vagrant from the [webpage](https://www.vagrantup.com/downloads) (Windows) or by using the command `sudo apt install vagrant` (Linux)

## Setting up Kanto
1. Download the [Vagrant File](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/blob/main/kanto-runtime/Vagrantfile) for setting up a debian based vm
2. Download the [Script](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/blob/main/kanto-runtime/install-kanto.sh) for automated installation of Kanto
3. Create a directory and save both these files there
4. Navigate to the created directory
5. Set up a Kanto Runtime using following command:  
`vagrant up`
6. Verify if Kanto is running by checking if it is displayed that the service are running (active)

## Shut Down the Runtime
If you wish to shut down the runtime you can run the following command:  
`vagrant destroy`