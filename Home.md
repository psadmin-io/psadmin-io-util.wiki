This wiki will help us document `psadmin-io-util`. Find the lise of utilities in the sidebar. Feel free to contribute!

# Instructions
Steps to deploy `psadmin-io-util` to a PeopleSoft environment. Further configuration will be needed to use each utility. Please review each utility's wiki page for further details.

## Requirements
* git installed
* Environment variables set
* Access to `PS_PIA_HOME` for compile dependencies 

## PowerShell
```
# Installing psadmin-io-util
# Simply copy and paste this into your Git Shell to install

# check git
git --version

# set environment variables
# TODO - require these to be set vs. defaults?
$Env:DPK_BASE="e:\psoft"
$Env:PS_CUST_HOME="$Env:DPK_BASE\pt\ps_cust_home"
$Env:PS_PIA_HOME="$Env:PS_CFG_HOME\webserv\peoplesoft" 
$Env:WL_HOME="$Env:DPK_BASE\pt\bea\wlserver"
$Env:UTIL_DIR="$Env:PS_CUST_HOME\sdk\psadmin-io-util"

# clone repo
[Void][System.IO.Directory]::CreateDirectory("$Env:PS_CUST_HOME\sdk")
git clone https://github.com/psadmin-io/psadmin-io-util.git $Env:UTIL_DIR

# compile
$Env:UTIL_DIR\setup\util-compile.ps1

# utilities
#$Env:UTIL_DIR\setup\srid-setup.ps1 
#$Env:UTIL_DIR\setup\ps-eat-cookies-setup.ps1 

# done

```
## Bash
```
TODO
```