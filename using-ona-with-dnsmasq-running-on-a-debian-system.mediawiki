== on debian server ==
there is more to do on the server later in the page.
<pre>
mkdir -p  /fbc/dns
</pre>

''fbc is a vulcan abbreviation for federated business computing'' ;-) 

==at the system running ona==
'''you'll need to change the IP address on the scp and ssh lines.'''

we run from /etc/cron.d/ona-local  every 2 minutes

<pre>
#!/bin/bash
#
# if runnning from cli, this forces update to pfsense
# also needed if we change subnet info as hosts will be same.
#
tty > /dev/null && > /root/hosts-ona

#
# 1- make a new hosts file.
#
# added set -e as had dcm fail - due to a msql backup in prpgress. , then script created a bad hosts  at dns servers  2015-08-27 .
# so make sure we exit if this line fails!
#
set -e
/opt/ona/bin/dcm.pl -r ona_sql sql=simplehosts.sql|sed -e "s/\:/      /" -e "s/://g" > /root/hosts-ona.new


#
# 2- if new hosts file is different then the old one then update dns 
#
if  ! cmp -s /root/hosts-ona.new  /root/hosts-ona  ; then
        # save file for next compare
        /bin/cp -f  /root/hosts-ona.new /root/hosts-ona
        #
        # make host file to be used by dnsmasq        
        #
        # use sed eliminate header line
        #
        cat /root/hosts-ona | sed /"ip      fqdn"/d  > /root/hosts.extra

###  *** change the IP on the following lines ***
        tty  > /dev/null &&  echo " 10.1.10.8 "      
        scp /root/hosts.extra 10.1.10.8:/fbc/dns/
#
# the following script is below.
        ssh 10.1.10.8 /fbc/bin/hosts-create
</pre>