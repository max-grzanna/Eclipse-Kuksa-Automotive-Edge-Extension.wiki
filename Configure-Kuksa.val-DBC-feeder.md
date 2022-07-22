# Configure Kuksa.val DBC feeder so that it replays recording

## Provisions

* Set up the [Eclipse Kanto Runtime](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/wiki/Setting-up-Eclipse-Kanto-Runtime)
* Set up the [Kuksa.val and Kuksa-Kanto-Services](https://github.com/max-grzanna/Eclipse-Kuksa-Automotive-Edge-Extension/wiki/Setting-up-Kuksa.val-and-Kuksa-Kanto-Services)
* clone repository of [kuksa.val](https://github.com/eclipse/kuksa.val)

## Create virtual CAN interface

Prerequisites:
1. `sudo apt-get update`
2. `sudo apt-get install can-utils`
3. go to directory of the dbc feeder
4. `pip install -r requirements.txt`
5. uncompress candump log: `unxz candump-2021-12-08_151848.log.xz`

Creation:
1. Load the vcan kernel module: `sudo modprobe vcan`
2. Create the virtual CAN interface: `sudo ip link add dev vcan0 type vcan`
3. Bring the virtual CAN interface online: `sudo ip link set up vcan0`

Verification:  
`ip addr | grep "can"`  
(NOTE: when using a virtual machine, state shows "UNKNOWN")

## Start the can player

1. go to directory of the dbc feeder
2. `./createvcan.sh vcan0`
3. `canplayer vcan0=can0 -v -I candump-2021-12-08_151848.log`

The terminal should now show the data sent by the can player.

## Verify that dbc feeder is working

* open another terminal
* in the directory of the dbc feeder, run: `sudo python3 dbcfeeder.py`
* if there occurs a ModuleNotFoundError, install the missing modules via:  
`sudo python3 -m pip install <module name>`
* then run `sudo python3 dbcfeeder.py` again

The terminal should show that the dbc feeder is receiving data.

## Restart the dbc feeder managed by kanto

1. Verify that all containers are running: `sudo kanto-cm list`
2. Stop the container of the dbc feeder: `sudo kanto-cm stop -n kuksa-dbc-feeder`
3. If the container is still running, force the stopping of the container: `sudo kanto-cm stop -f -n kuksa-dbc-feeder`
4. Start the container of the dbc feeder again: `sudo kanto-cm start -n kuksa-dbc-feeder`
5. Verify that the container is running: `sudo kanto-cm list`

## Verify that the dbc feeder is replaying a recording and kuksa.val is receiving the data

Open the log file of the containers of the dbc feeder and kuksa.val:
1. Get the IDs of the containers: `sudo kanto-cm list`
2. Tail the log files: `sudo tail -f /var/lib/container-management/containers/<container ID>/json.log`

The logs should show the data transmitted.

