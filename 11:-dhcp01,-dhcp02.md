## Initial Access
Power on the CentOS VM, and ensure that the virtual network adapter is set to the LAN and not the WAN. Wait for the VM to boot, and log in using the default root account.
## Network configuration
Once logged into the CentOS box, it is possible to complete all of the network configuration (including a domain join) with only one restart-- so long as the order of setup is carefully followed. The first priority is to use `nmtui` to set up the network, and then add the domain. When you are saving the domain preference, you will be prompted with the option to change the computer name, to which you want to respond with **yes**. Then, once you change the hostname, the computer will restart, and theoretically, all of the networking components will be applied with only one reboot. 
 
Enter `nmtui` into the console, and click on the first option (configuring). When you enter the new window, make sure to navigate down to IPv6 with the arrow keys, and change the option from "Automatic" to "Ignore," then navigate down to "Require IPv4 addressing" and press on the space bar to select this check box. Return back up to the IPv4 configuration, and change "Automatic" to "Manual". The screen will populate with a series of fields that need to be filled out. 
 
Keep the first two fields with the network adapter information as they are, and on the third line input the desired IP address for the box, using CIDR notation to specify the subnet ON THE SAME LINE. Below this, enter in the default gateway address, and below that, enter the primary and secondary DNS server IP addresses. Once this is complete, navigate down to the domain and enter in the full domain name (ex. DOMAIN.LOCAL). After this, you can apply the changes and go back to the main NMTUI window. 
 
From the main window, select "Change Hostname" and enter the desired hostname. Make sure to append the domain (using the same one as in network settings) to the hostname. You will be prompted to restart the computer, as well as be asked to specify domain user credentials to join the domain. Once these steps are completed and the computer restarts, test the internet connectivity using `ping` commands. 
 
On mgmt01, navigate to the Server Manager and right-click on "ad01". Select "DNS Manager", and then select the domain in the sidebar. In the large window, right-click in a blank area and select "Add an A (AAAA) record". In the window that populates, enter the hostname in the first entry box, and the IP further down. Ensure that the checkbox is selected to create an associated PTR record before saving the changes. Click "done" when finished adding hosts.  

## RVTM 2
