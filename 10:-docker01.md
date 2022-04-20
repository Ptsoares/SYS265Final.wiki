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
[Reference](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

## RVTM 7