## Initial Access

Turn the virtual machine on, and make sure it is wired. The first network adapter should be set to the WAN, the second network adapter should be set to the LAN. 

## Network Configuration

Start by assigning interfaces. The first interface should be the WAN, or `em0`, and the second interface should be the LAN, or 'em1'. While configuring this, do not enable VLANs. 

Following this, set IP addresses for the interfaces. In this instance, `em0`s IP address should be `10.0.17.XXX', substituting 'XXX' for the assigned value. `em1`'s IP address should be `172.16.1.2/24`. Neither interface should be configured with DHCP, and do not revert to HTTP. Additionally, do not configure IPv6. 

## pfSense Configuration

Before proceeding to this section, do the [basic configuration for wks01](https://github.com/Ptsoares/SYS265Final/wiki/04:-Configuring-wks01). 

Navigate to the IP address of the firewall in a browser (`172.16.1.2` in this example) and log into pfSense using default credentials. Use the setup wizard prompts to change the following settings: hostname (`fw01` as an example), domain (`group5.local` as an example), set Primary DNS Server to `8.8.8.8` and uncheck "Block RFC1918 Private Networks". While in the setup wizard, you **can** change the login password, but it is not necessary for this simulation.