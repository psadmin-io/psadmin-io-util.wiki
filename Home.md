This wiki will help us document `psadmin-io-util`. Feel free to contribute.

# Utilities
* [[Disable PS_TOKEN]]
* [[SRID in Access Log]]

# Instructions
## Deploy
Steps to deploy `psadmin-io-util` to a PeopleSoft environment. Further configuration will be needed to use each utility. Please review each utility's wiki page for further details.

```
# install git
# set environment variables
# $Env:PS_CUST_HOME="e:\psoft\pt\ps_cust_home"
# clone repo
[Void][System.IO.Directory]::CreateDirectory("$Env:PS_CUST_HOME\sdk")
git clone https://github.com/psadmin-io/psadmin-io-util.git $Env:PS_CUST_HOME\sdk\psadmin-io-util
# compile
## set weblogic env
## add classpath
## compile 
## create elf jar
```