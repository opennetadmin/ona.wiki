# Plugins

The release v10.05.24 is the first release of ONA the provides the plugin framework.  This framework is an initial start so it will likely go through quite a bit of change as it develops along.  By default the NMAP plugin will come with ONA.

![Manage Plugins](images/manage_plugins.png)


## Install

To install a plugin, simply untar/unzip it into the `/opt/ona/www/local/plugins` directory.  Once you have placed the plugin into this directory, it should be visible in the "Plugins -> Manage Plugins" menu option. Simply find it in the list and click the Install icon and follow any instructions. 

  * ![err](http://demo.opennetadmin.com/images/silk/plugin_error.png) - Install dialog, click this to complete plugin installation
  * ![help](http://demo.opennetadmin.com/images/silk/help.png) - Help icon, takes you to the plugins online documentation (if one exists)
  * ![plugin](http://demo.opennetadmin.com/images/silk/plugin.png) - Activate or deactivate a plugin.  If the icon is green the plugin is active, if it is grey it is inactive.  Click to toggle.

## Available Plugins
The following is a list of plugins that I currently have in development.  Most are functional, others are not quite ready for prime time.  I'll try and release them as they become useful for general consumption.

<table><tr><th>Name</th><th>Description</th></tr>
<tr><td>[plugins/ona_nmap_scans](plugin-ona-nmap-scans)</td><td>Perform nmap based network audits and compare the results to data in ONA</td></tr>
<tr><td><a href=http://github.com/opennetadmin/rack_maint>rack_maint</a></td><td>Track device location in physical racks</td></tr>
<tr><td>[[plugins/puppet_facts]]</td><td>Gather puppet facts from puppetmaster servers and store those facts with the hosts in ONA</td></tr>
<tr><td>[[plugins/puppet_external_nodes]]</td><td>define external node attributes for hosts in ONA.  Allows puppet to use ONA as an external nodes source instead of using nodes.pp</td></tr>
<tr><td><a href=http://github.com/opennetadmin/build_isc_dhcp>build_isc_dhcp</a></td><td> Build ISC DHCP server configuration from data in ONA</td></tr>
<tr><td><a href=http://github.com/opennetadmin/build_tinydns>build_tinydns</a></td><td> Build Tinydns (djbdns) server configuration from data in ONA</td></tr>
<tr><td>[[plugins/cisco_cfg_audit]]</td><td> Using Cisco configuration archives stored in ONA by the cfg_archive plugin, audit NAT and IP interface data against data stored in ONA </td></tr>
<tr><td>[[plugins/dns_ip_toggle]]</td><td> If you constantly change DNS A records between two different IP addresses (say you are upgrading a service) this gives you a quick toggle button between two IP addresses for the specified A record</td></tr>
<tr><td>[[plugins/nessus_scan]]</td><td> Based on a flag in ONA, generate a list of subnets and/or IP addresses to perform a nessus scan on.  Then link to the nessus results within the ONA GUI. </td></tr>
<tr><td>[[plugins/ona_recent_additions]]</td><td> Shows a quick box on the dashboard with the last 5 subnets, hosts, DNS names that were added.</td></tr>
<tr><td>[[plugins/rpt_check_last_response]]</td><td> Provides a quick query report to show hosts that have not responded since the specified date.  Requires last_response data from sources such as the [[plugins/ona_nmap_scans]] plugin</td></tr>
<tr><td>[[plugins/cfg_archive]]</td><td> A process similar to Rancid that connects to network devices and gets their configuration to archive in ONA.  Currently supports Cisco and Juniper devices. </td></tr>
<tr><td>[[plugins/cisco_ucs_stats]]</td><td> Will provide a Dashboard box showing the status of all your Cisco UCS chassis and the blades inside.  You can easily get info on hardware status, memory, serial numbers etc</td></tr>  
<tr><td>[[plugins/nagios_stats]]</td><td> Provides a dashboard box that displays warning and critical alerts for your hosts.  Provides other details about he alerts as well.  Provides a box on the display host as well showing all services and their status</td></tr>
<tr><td>[[plugins/nikto_scan]]</td><td> Based on a flag in ONA, generate a list of subnets and/or IP addresses to perform a nikto scan on.  Then link to the nikto results within the ONA GUI.</td></tr>
<tr><td>[[plugins/openvmps]]</td><td> Provide VQP responses to the openvmps server based on data in ONA.  Using openVMPS external program methods you can have the VMPS server ask ONA directly for responses</td></tr>
<tr><td>[[plugins/whois]]</td><td> Provide a dashboard box for searching whois databases and a report based on your DNS domains and when they will expire.</td></tr>
</table>
