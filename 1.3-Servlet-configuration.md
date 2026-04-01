# Servlet Configuration

## Properties File

**/data/georeports-data/config.properties**

Defines settings for running the servlet

```ini
url.connectTimeout=40000
url.readTimeout=40000
url.reachableMethod=HEAD
init.executorThreadPoolSize=10
init.janitorCleanupDelayMinutes=10
init.janitorCleanupPeriodMinutes=10
file.tempFileLifeMinutes=20
fonts.msttcorefonts=/usr/share/fonts/truetype/msttcorefonts/

```
## url settings
Settings used when determining if a URL is reachable.

### url.connectTimeout
A timeout value, in milliseconds, used when opening a communications link to the resource referenced by a URL Connection.

### url.readTimeout
Sets the read timeout to a specified timeout, in milliseconds, when reading from a URL Connection.

### url.reachableMethod
Set the method for the URL request.

> [Home](../README.md)
