This utility places the SRID in the access log, which is used for log correlation. It relies on a filter to attach data to the `ServletRequest` and then extracts it via a `customELFLogger`.

# Deploy
```
# deploy psadmin-io-util
# add filter to web.xml
# turn on access log, extended logging, add SRID log field to format string
```