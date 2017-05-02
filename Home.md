This wiki will help us document `psadmin-io-util`. Find the lisT of utilities in the sidebar. Feel free to contribute!

# Instructions
Steps to deploy `psadmin-io-util` to a PeopleSoft environment. Further configuration will be needed to use each utility. Please review each utility's wiki page for further details.

## Requirements
* git installed
* Environment variables set
* Access to `PS_PIA_HOME` for compile dependencies 

## PowerShell
Simply copy and paste this into your Git Shell to setup. Edit variables as needed.
```
# setup psadmin-io-util

# check git
git --version

# set environment variables
$Env:PS_CUST_HOME="e:\psoft\pt\ps_cust_home"
$Env:PS_PIA_HOME="$Env:PS_CFG_HOME\webserv\peoplesoft" 
$Env:WL_HOME="e:\psoft\pt\bea\wlserver"
$Env:UTIL_DIR="$Env:PS_CUST_HOME\sdk\psadmin-io-util"

$Env:WLSADMIN="system"
$Env:WLSPASS="Passw0rd"
$Env:WLSCONN="t3://localhost:8000"

# clone repo
[Void][System.IO.Directory]::CreateDirectory("$Env:PS_CUST_HOME\sdk")
git clone https://github.com/psadmin-io/psadmin-io-util.git $Env:UTIL_DIR

# compile
. $Env:UTIL_DIR\setup\util-compile.ps1

# done

```
## Bash
```
TODO
```