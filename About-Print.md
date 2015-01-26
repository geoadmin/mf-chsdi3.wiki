# Introduction
The print engine used on mf-chsidi3 is mapfish print v2. The current developing version is v3

# Implementation
## Current Settings
Settings for print are defined in 

https://github.com/geoadmin/mf-chsdi3/blob/master/print/config.yaml

## Rebuilding your server config

`$ ./buildout/bin/buildout -c buildout_<user>.cfg install print-config print-war`

## Status and Restart for frozen java servlet
/!\ Only by Super User /!\ 

`$ sudo /etc/init.d/tomcat-tomcat1 status`

`$ sudo /etc/init.d/tomcat-tomcat1 restart`

# References

Mapfish doc v2

http://www.mapfish.org/doc/print/

YAML

http://www.yaml.org/

Mapfish printmodule wiki v1 (outdated)

http://trac.mapfish.org/trac/mapfish/wiki/PrintModuleDoc

Mapfish doc actual (v3)

http://mapfish.github.io/mapfish-print-doc/#/overview

Mapfish code v2

https://github.com/alediator/mapfish-print

Mapfish code actual (v3)

https://github.com/mapfish/mapfish-print
