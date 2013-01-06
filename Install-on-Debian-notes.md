# ona using debian wheezy
these are notes from first install on 2012-12 using Wheezy.

feel free to delete all or parts and replace with something better.  if ona is to be used by many then easy rpm / deb / bsd   install and set up info is needed. this page should eventually make it easy to use ona on debian. I do not know how to look at code find bugs. i hope a few others can do that. if ona is secure and reliable then we should be able to install using rpm -i ona , aptitude install ona  etc.

the 1-st time using this wiki software .  please better format  this page

## install debs
`aptitude install  apache2 mysql-server mysql-client nmap php5 php5-mysql libapache2-mod-php5`

it is not certain that all the above are needed. got suggested debs from 'lamp debian' search.

## configure debs
TBD : running  this:
`/opt/ona/www/plugins/ona_nmap_scans/nmap_scan_cron -n 10.100.100.0/24`

caused ping and rsync to get  'out of buffers' error.  
TBD : get exact error message and how to reproduce.



## install ona
just followed  main ona install page.. but may put commands i used next time to use for copy and paste.

as I downloaded zip files to install ona this was needed :
'aptitude install unzip'

## configure / run  ona

this warning shows up every time /opt/ona/bin/dcm.pl is run : [ this was fixed in recent dcm.pl versions ].
`
++ /opt/ona/bin/dcm.pl -r host_add host=fbc44.fantinibakery.com type=2 ip=10.100.100.44 mac=00:1F:33:F2:99:BB

Use of qw(...) as parentheses is deprecated at /opt/ona/bin/dcm.pl line 249.

Use of qw(...) as parentheses is deprecated at /opt/ona/bin/dcm.pl line 304.
`

release 1.21 fixes that . this os from dcm.pl change log with in the file:
Changelog:
      07/05/2012 - v1.21 - Matt Pascoe
          - Fix deprication warnings about qw

