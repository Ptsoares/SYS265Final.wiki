NOTE: Troubleshooting-- redundant DHCP potentially doesn't need OMAPI stuff, still trying to fix configs for redundancy purposes...

## Initial Access
Power on the CentOS VM, and ensure that the virtual network adapter is set to the LAN and not the WAN. Wait for the VM to boot, and log in using the default root account.
## Network configuration
Once logged into the CentOS box, it is possible to complete all of the network configuration (including a domain join) with only one restart-- so long as the order of setup is carefully followed. The first priority is to use `nmtui` to set up the network, and then add the domain. When you are saving the domain preference, you will be prompted with the option to change the computer name, to which you want to respond with **yes**. Then, once you change the hostname, the computer will restart, and theoretically, all of the networking components will be applied with only one reboot. 
 
Enter `nmtui` into the console, and click on the first option (configuring). When you enter the new window, make sure to navigate down to IPv6 with the arrow keys, and change the option from "Automatic" to "Ignore," then navigate down to "Require IPv4 addressing" and press on the space bar to select this check box. Return back up to the IPv4 configuration, and change "Automatic" to "Manual". The screen will populate with a series of fields that need to be filled out. 
 
Keep the first two fields with the network adapter information as they are, and on the third line input the desired IP address for the box, using CIDR notation to specify the subnet ON THE SAME LINE. Below this, enter the default gateway address, and below that, enter the primary and secondary DNS server IP addresses. Once this is complete, navigate down to the domain and enter the full domain name (ex. DOMAIN.LOCAL). After this, you can apply the changes and go back to the main NMTUI window. 
 
From the main window, select "Change Hostname" and enter the desired hostname. Make sure to append the domain (using the same one as in network settings) to the hostname. You will be prompted to restart the computer, as well as be asked to specify domain user credentials to join the domain. Once these steps are completed and the computer restarts, test the internet connectivity using `ping` commands. 
 
On mgmt01, navigate to the Server Manager and right-click on "ad01". Select "DNS Manager", and then select the domain in the sidebar. In the large window, right-click in a blank area and select "Add an A (AAAA) record". In the window that populates, enter the hostname in the first entry box, and the IP further down. Ensure that the checkbox is selected to create an associated PTR record before saving the changes. Click "done" when finished adding hosts.   
 
## Configuring CentOS7 for DHCP Failover: 
   
After networking both of the CentOS machines, DHCP needs to be installed-- the config will be adjusted on both machines to provide failover services in the event that a machine goes down. Running as an elevated user, use yum to install the firewall, enable it, and check to see if the firewalld service is running-- if so, open the DHCP port to allow communication. These commands should be run in exactly the same way (until noted otherwise) on both boxes:
 
``` 
yum install dhcpd
```  
Enable the service so it doesn't need to be manually started after each reboot:
``` 
systemctl enable dhcpd
```  
Check to see if firewalld is running:
``` 
firewall-cmd --state 
```  
Add UDP port 67 to allow DHCP:
``` 
firewall-cmd --add-port=67/udp --permanent --zone=public
```  
This should return `success`... Reload the firewall to apply changes:
```
firewall-cmd --reload
``` 
List the firewall rules to check if the port was added:
```
firewall-cmd --list-all
``` 
You should see port 67 in the list.  Repeat the process of adding ports for port **53/tcp** (DNS communication with the DHCP servers) and port **647/tcp** and **847/tcp** (This is for failover messages between DHCP servers). 
 
Now, ensure that the time on both boxes is matched up, as DHCP is time-sensitive and it will cause configuration problems if it's not synced. Run `date` on both DHCP boxes to check this.  
 
### Setup Part I: **General** DHCP Server Configuration (both DHCP Servers):
 
In order for DHCP to have failover, you must first configure DHCP in the standard manner on both boxes. The following image provides the format necessary to configure `dhcpd.conf` (located in `etc/dhcp/dhcpd.conf`):
 
![image](https://user-images.githubusercontent.com/71037439/162866740-59fe6aba-6440-459b-95b6-8b28a5eb7c16.png)

This of course needs to be modified, adjusting to the proper network information-- all IPs, the time zone, and the domain name should all be changed accordingly. 
 
### Setup Part II: Primary DHCP Server Configuration 
  
The primary and secondary DHCP servers require slightly different declaration blocks in order for them to work properly. This section focuses on the **PRIMARY** DHCP server, so all of the directions until part III should be done on whichever box you assign the primary role.  
 
Start by opening the configuration file (use a text editor that you are most familiar with):
```
vi /etc/dhcp/dhcpd.conf
```
Append the declaration block below the subnet configuration, and, as with the subnet block, follow the image format below, adjusting the hostnames/IPs as you go:  

![Capture01-04-17-2022](https://user-images.githubusercontent.com/71037439/163725958-8d0f8eba-f706-4e70-90cf-c8f9c90707c6.PNG)

It is _vital_ to understand that this is not the same for the secondary server, ensure that you refer to the correct image when setting up the failover blocks on each machine. 
 
Once you've finished, save and close the file.

### Setup Part III: Secondary DHCP Server Configuration 
 
Repeat the process outlined in part II **except** make sure to use the format of the image **below** instead since certain entries are omitted from this relative to the primary server: 
 
![Capture02-04-17-2022](https://user-images.githubusercontent.com/71037439/163725997-558b3388-5a64-4a9d-8cf7-88a81ab0e625.PNG)

Save and quit out of the secondary DHCP server configuration file.
 
After the configuration has been applied to both machines, you should restart the service `systemctl restart dhcpd`, and then test to see if the failover worked properly by shutting down one of the servers, releasing the IP, and then renewing it. If it works as planned, you should still receive an IP assignment. Once this is the case, power the box back on. (We tested on a Windows machine, in `cmd` the commands are `ipconfig /release` and `ipconfig /renew`.
 
## Installing Ansible for both DHCP01 & DHCP02
Installing Ansible on the DHCP boxes is identical to what we did on the Util01 Box. First, we run ```yum update -y``` to make sure everything is up to date. Next, we have to install Pip using ```yum install python3-pip -y```. Now that Pip is installed, we have to update it using ```pip3 install --upgrade pip```. Lastly, we have to install Ansible, with the command ```pip3 install ansible```.
## Setup for Ansible
Using Vi, we built the path ```/etc/sudoers.d/sys265```. While Vi'd into sys265, we need to add the line ```deployer ALL=(ALL) NOPASSWD: ALL```. Make sure each value is separated with a TAB.

Now that we have everything set up, make sure to have a sudo user named "deployer" using the same password as the other deployer accounts. Now we can move the RSA key from our controller (MGMT02) to our DHCP boxes. Documentation for adding the keypair can be found on [MGMT02](https://github.com/Ptsoares/SYS265Final/wiki/07:-mgmt02#ansible-setup).
### References 

[DHCP Install + Firewall Config Reference](https://www.lisenet.com/2018/configure-dhcp-failover-with-dynamic-dns-on-centos-7/) 

[Configuration Reference](https://kb.isc.org/docs/aa-00502)  

[Additional Documentation](https://stevendiver.com/2020/02/21/isc-dhcp-failover-configuration/)

## RVTM 2
