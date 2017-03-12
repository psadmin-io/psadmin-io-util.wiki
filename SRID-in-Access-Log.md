This utility places the SRID in the access log, which is used for log correlation. It relies on a filter to attach data to the `ServletRequest` and then extracts it via a `customELFLogger`.

# Setup
## PowerShell
Simply copy and paste this into your Git Shell to setup
```
# validate environment variables
$Env:DPK_BASE="e:\psoft"
$Env:PS_CUST_HOME="$Env:DPK_BASE\pt\ps_cust_home"
$Env:PS_PIA_HOME="$Env:PS_CFG_HOME\webserv\peoplesoft" 
$Env:UTIL_DIR="$Env:PS_CUST_HOME\sdk\psadmin-io-util"
$Env:WL_HOME="$Env:DPK_BASE\pt\bea\wlserver"
$Env:WLSADMIN="system"
$Env:WLSPASS="Passw0rd"
$Env:WLSCONN="t3://localhost:8000"
#$Env:ELF_FIELDS="date time cs-method cs-uri sc-status cs-username cs(user-agent) s-ip c-ip time-taken bytes x-SRIDLogField"
$Env:ELF_FIELDS="date time cs-method cs-uri sc-status x-SRIDLogField"

. $Env:UTIL_DIR\setup\srid-setup.ps1

# done

```