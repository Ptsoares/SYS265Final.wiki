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

`vi 99-config.yaml` will create a config file. It is important to know that the information provided in the screenshot below is meant to demonstrate formatting, and the adapter, as well as IPs, will need to be adjusted for the context of the user. Spacing is critically important in this document. [Here](https://github.com/Ptsoares/SYS265Final/blob/main/dockerNetplan.yaml) is our config file, as an example.
  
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
 
## Using Docker to install and use Nginx 
 
Now that Docker is installed and running properly, it can be utilized with containers-- one of the most powerful functions of docker is to pull third-party resources, in this example, we will be using Nginx. The first step is to pull the Nginx image from Docker Hub:
```
docker pull nginx
``` 
After this finishes, you can list the images using:
``` 
docker images
```
You should see `nginx` created seconds ago.
If that is true, then we can run the container from the pulled image:
```
docker run -d --name nginx-server -p 80:80 nginx
```
Note that the name is for you to decide, and you can also specify different port values for communication between the container and the server-- to keep things straightforward, I stuck with 80 for both. You should receive a container ID output after running the command. To check the status of the containers, run the following:
``` 
docker ps -a 
``` 
This will again show the container ID, the image name, creation time, status, and information such as the relevant ports (in case you need to open ports for the firewall or get the container ID, this command is quite helpful). 
 
Using `curl` on the Ubuntu server, and a box with a GUI, insert the server IP and the port specified in the container setup (if using 80 no need to, since it is the default). You should see the default Nginx page:
![image](https://user-images.githubusercontent.com/71037439/165584122-88eba6f4-6b78-436d-8c5f-2569ca668a1e.png)
 
Once this is working properly, it is time to shift focus and create a Docker Volume for Nginx. What this does is protect the config files if the container is deleted or modified, the data remains safe. It is also not very helpful to be unable to modify and use the webserver in a personalized manner, which is why the volume is helpful. To create the volume, run:

```
docker volume create nginx-data
```
The name of this volume should be the same as the container name that it is attached to, it will make things more straightforward.  
 
To see the volume information, such as the mount point, run the following ([Here](https://github.com/Ptsoares/SYS265Final/blob/main/nginxVolume.html) is an example of that output from our environment):
```
docker volume inspect nginx-data
``` 
Once again, ensure you are using the name of the volume that you assigned. 
The last thing to do before starting the container again is to create a symlink (replace `nginx-data` with applicable name_:

```
ln -s /var/lib/docker/volumes/nginx-data/_data /nginx
```  
 
If you try to run the Nginx server right now, you'll receive an error stating that the name cannot be used since there's already an instance with that name. In order to use the name again, we need to stop the container, and then remove the container. Remember that you can use `docker ps -a` to get the container ID. Once that is done, the container can be started again with the new configuration:
```
docker stop <CONTAINER_ID>
```
```
docker rm <CONTAINER_ID>
```
These previous two commands should return the container ID if run successfully. Now, the Nginx container with persistent data storage can be started- remember to use the proper container name and specify desired port numbers:
```
docker run -d --name nginx-server -p 80:80 -v nginx-data:/usr/share/nginx/html nginx
``` 
You should get the container ID as the output again. 
 
More than likely you'll want to change the HTML file, which can be done with this command:
```
vi /var/lib/docker/volumes/<VOLUME_NAME>/_data/index.html
```
Below are references to the tutorials for Docker: 

[Reference](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) 

[Reference](https://linuxways.net/ubuntu/how-to-install-docker-in-ubuntu-20-04-and-run-nginx-container/)
## RVTM 7 
 
[Nginx with Docker](https://drive.google.com/file/d/1_cNNau3go2nXdit4Qj2gaXv20yiA0E9d/view)