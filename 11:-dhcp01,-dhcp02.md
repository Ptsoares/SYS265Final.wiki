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
You should see port 67 in the list.  Repeat the process of adding ports for port **53/tcp** (DNS communication with the DHCP servers) and port **647/tcp** (This is for failover messages between DHCP servers). 
 
Now, ensure that the time on both boxes is matched up, as DHCP is time-sensitive and it will cause configuration problems if it's not synced. Run `date` on both DHCP boxes to check this.  
 
### Setup Part I: **Primary** DHCP Server Configuration
To start, copy a template into the configuration file (note that the version of DHCP should be using the most recent version:
```
cp /usr/share/doc/dhcp-4.2.5/dhcpd.conf.example /etc/dhcp/dhcpd.conf
```  
Respond with [Y] to overwrite the file. 

Open the configuration with a text editor, and start by specifying the domain name, DNS servers, ensuring lease time entries are uncommented, and the `authoritative;` line is uncommented. The document is templated, so just delete the defaults and replace them with the proper context in the same format. 
 
The next step is to update the DHCP range:
 
**RESUME WORK HERE**

### Setup Part II: Secondary DHCP Server Configuration
 
[DHCP Install + Firewall Config Reference](https://www.lisenet.com/2018/configure-dhcp-failover-with-dynamic-dns-on-centos-7/) 

[Configuration Reference](https://kb.isc.org/docs/aa-00502)  

[Additional Documentation](https://stevendiver.com/2020/02/21/isc-dhcp-failover-configuration/)

## RVTM 2
