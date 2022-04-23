## Initial Access
Power on the VM, and ensure that the virtual wiring is set to the LAN as opposed to the WAN. Wait for the console to finish loading, and then log in with default credentials.
## Network configuration
With sudo privileges or as root: 

Running the command `hostname` will show you the current hostname (`ubuntu` by default) 
 
`hostname <hostname>` will set the hostname of the machine. (make sure to follow the naming convention of the network, in this case, "docker01")

After setting the hostname, it is time to set up the network configuration file. Enter into the Netplan directory with: 
```
cd /etc/netplan
``` 

`vi 99-config.yaml` will create a config file. It is important to know that the information provided in the screenshot below is meant to demonstrate formatting, and the adapter, as well as IPs, will need to be adjusted for the context of the user. Spacing is critically important in this document. 
  
![image](https://user-images.githubusercontent.com/71037439/162591249-4157cf36-e366-4928-b565-83e6f92fdba8.png) 

Once the file is appropriately filled out, make sure to save the file, and then run `netplan apply` to apply the settings. You should be able to run a series of `ping` commands to test internet access. In order to have DNS name resolution, follow the steps under the screenshot.
 
On mgmt01, navigate to the Server Manager and right-click on "ad01". Select "DNS Manager", and then select the domain in the sidebar. In the large window, right-click in a blank area and select "Add an A (AAAA) record". In the window that populates, enter the hostname in the first entry box, and the IP further down. Ensure that the checkbox is selected to create an associated PTR record before saving the changes. Click "done" when finished adding hosts. 

## Installing Docker
In order to install docker onto an Ubuntu machine, there are a handful of commands that need to be run prior. 

Update packages and install additional necessary packages:
```
sudo apt update
```
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
Next, add the public GPG key to your box for Docker:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Add the Docker repo:
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
Check you are going to install from the Docker repo and not the Ubuntu one:
```
apt-cache policy docker-ce
```
The output should show a Docker URL. Now, you can install Docker, then check to see if it is running properly:
```
sudo apt install docker-ce
```
```
sudo systemctl status docker
```
If the following command provides the version number, you can confirm that Docker is installed on the system.
```
docker --version
```
One of the best ways to confirm that Docker is running properly is to run the following command: you should get an output similar to "Hello from Docker!"
```
docker run hello-world
```

Run the command `adduser` followed by the desired username. You'll be prompted to enter and re-type a password. Write this down somewhere so you don't forget it. There will be a few additional prompts, follow and apply as needed.

To add the user to the sudo group, run the command 
```
usermod -aG sudo username
``` 
"username" is the username of the user.

Once you've created the user, add the user to the sudo and docker groups (USER should be replaced with the username):
```
sudo usermod -aG sudo USER
```
```
sudo usermod -aG docker USER
```
To confirm that the groups were applied to the user, run the following commands:
```
sudo su - USER
```
Login with the appropriate password, and run `groups` in the console. This should return the groups that the USER is a member of.

[Reference](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

## RVTM 7