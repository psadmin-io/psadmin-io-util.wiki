This utility places the SRID in the access log, which is used for log correlation. It relies on a filter to attach data to the `ServletRequest` and then extracts it via a `customELFLogger`.

# Setup
## PowerShell
Simply copy and paste this into your Git Shell to install
```
# setup srid in access log
$Env:DPK_BASE="e:\psoft"
$Env:PS_CUST_HOME="$Env:DPK_BASE\pt\ps_cust_home"
$Env:UTIL_DIR="$Env:PS_CUST_HOME\sdk\psadmin-io-util"

$Env:UTIL_DIR\setup\srid-setup.ps1
```