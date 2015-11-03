# Plugins

The release v10.05.24 is the first release of ONA the provides the plugin framework.  This framework is an initial start so it will likely go through quite a bit of change as it develops along.  By default the NMAP plugin will come with ONA.

![Manage Plugins](images/manage_plugins.png)


## Install

To install a plugin, simply clone/untar/unzip it into the `/opt/ona/www/local/plugins` directory.  It is recommended you clone the project as you can more easily upgrade this way. 

    cd /opt/ona/www/local/plugins;git clone https://github.com/opennetadmin/<plugin_name>.git

Once you have placed the plugin into this directory, it should be visible in the "Plugins -> Manage Plugins" menu option. Simply find it in the list and click the Install icon and follow any instructions. 

  * ![err](http://demo.opennetadmin.com/images/silk/plugin_error.png) - Install dialog, click this to complete plugin installation
  * ![help](http://demo.opennetadmin.com/images/silk/help.png) - Help icon, takes you to the plugins online documentation (if one exists)
  * ![plugin](http://demo.opennetadmin.com/images/silk/plugin.png) - Activate or deactivate a plugin.  If the icon is green the plugin is active, if it is grey it is inactive.  Click to toggle.

## Available Plugins
The following is a list of plugins that I currently have in development.  Most are functional, others are not quite ready for prime time.  I'll try and release them as they become useful for general consumption.

<table><tr><th>Name</th><th>Description</th></tr>
<tr><td><a href="/opennetadmin/ona/wiki/Plugin-ona-nmap-scans">plugins/ona_nmap_scans</a></td><td>Perform nmap based network audits and compare the results to data in ONA</td></tr>
<tr><td><a href="/opennetadmin/rack_maint">rack_maint</a></td><td>Track device location in physical racks</td></tr>
<tr><td>[[plugins/puppet_facts]]</td><td>Gather puppet facts from puppetmaster servers and store those facts with the hosts in ONA</td></tr>
<tr><td>[[plugins/puppet_external_nodes]]</td><td>define external node attributes for hosts in ONA.  Allows puppet to use ONA as an external nodes source instead of using nodes.pp</td></tr>
<tr><td><a href="/opennetadmin/build_isc_dhcp">build_isc_dhcp</a></td><td> Build ISC DHCP server configuration from data in ONA</td></tr>
<tr><td><a href="/opennetadmin/build_bind">build_bind</a></td><td> Build BIND DNS server configuration from data in ONA</td></tr>
<tr><td><a href="/opennetadmin/build_tinydns">build_tinydns</a></td><td> Build Tinydns (djbdns) server configuration from data in ONA</td></tr>
<tr><td><a href="/opennetadmin/cisco_cfg_audit">plugins/cisco_cfg_audit</a></td><td> Using Cisco configuration archives stored in ONA by the cfg_archive plugin, audit NAT and IP interface data against data stored in ONA </td></tr>
<tr><td>[[plugins/ona_recent_additions]]</td><td> Shows a quick box on the dashboard with the last 5 subnets, hosts, DNS names that were added.</td></tr>
<tr><td>[[plugins/rpt_check_last_response]]</td><td> Provides a quick query report to show hosts that have not responded since the specified date.  Requires last_response data from sources such as the <a href="/opennetadmin/ona/wiki/Plugin-ona-nmap-scans">ona_nmap_scans</a> plugin</td></tr>
<tr><td><a href="/opennetadmin/cfg_archive">plugins/cfg_archive</a></td><td> A process similar to Rancid that connects to network devices and gets their configuration to archive in ONA.  Currently supports Cisco and Juniper devices. </td></tr>
<tr><td><a href="/opennetadmin/cisco_ucs_stats">plugins/cisco_ucs_stats</a></td><td> Will provide a Dashboard box showing the status of all your Cisco UCS chassis and the blades inside.  You can easily get info on hardware status, memory, serial numbers etc</td></tr>  
<tr><td>[[plugins/livestatus_stats]]</td><td> Provides a dashboard box that displays warning and critical alerts for your hosts in Nagios/Icinga.  Provides other details about he alerts as well.  Provides a box on the display host as well showing all services and their status</td></tr>
<tr><td><a href="/opennetadmin/openvmps">plugins/openvmps</a></td><td> Provide VQP responses to the openvmps server based on data in ONA.  Using openVMPS external program methods you can have the VMPS server ask ONA directly for responses</td></tr>
<tr><td><a href="/opennetadmin/vmware_stats">plugins/vmware_stats</a></td><td> Gather information from a VMware system and display it for each host.  Things such as Memory, CPU, Disks, Tools and power status are available.</td></tr>
<tr><td>[[plugins/whois]]</td><td> Provide a dashboard box for searching whois databases and a report based on your DNS domains and when they will expire.</td></tr>
</table>