on pfsense we use dnsmasq for dns on our lan.


this has been working for a few years .

more detail and better formatting to follow.


on pfsense: click Services: DNS forwarder

Advanced: enter:
addn-hosts=/etc/hosts.extra


at the system running ona:

`
#!/bin/bash
# rebuild-dhcp-dns

#
# if runnning from cli, this forces a dhcp restart. needed if we change subnet info as hosts will be same.
#
tty > /dev/null && > /root/hosts-ona

#
# 1- make a new hosts file.
#
# added set -e as had dcm fail, then script proceded and bad hosts w/o fbc* at dns servers  2015-08-27
set -e
/opt/ona/bin/dcm.pl -r ona_sql sql=simplehosts.sql|sed -e "s/\:/      /" -e "s/://g" > /root/hosts-ona.new


#
# 2- if new hosts file is different then the old one then update dns and dhcp.
#
if  ! cmp -s /root/hosts-ona.new  /root/hosts-ona  ; then
        # save file for next compare
        /bin/cp -f  /root/hosts-ona.new /root/hosts-ona
        #
        # make host file to be used by dnsmasq or hosts-create
        #
        # the sed eliminates header line
        #
        cat /root/hosts-ona | sed /"ip      fqdn"/d  > /root/hosts.extra

        tty  > /dev/null &&  echo "  pfsense "
## ** change the scp/ssh target to your pfsense address 
        scp /root/hosts.extra  10.1.0.2:/etc/
        ssh 10.1.0.2  /usr/local/sbin/pfSsh.php playback svc restart dnsmasq


fi

`