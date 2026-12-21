---
title: Apache Tomcat security advisories
description: Security information for Apache Tomcat
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Tomcat? Send your report to the [Apache Tomcat Security Team](mailto:security@tomcat.apache.org?subject=Tomcat).

You can read more about the security policy on:

- [Apache Tomcat security model](https://tomcat.apache.org/security-model.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## TLS-mode cluster accepts unauthenticated channel messages over UDP ## { #CVE-2026-140028 }

CVE-2026-140028 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140028) [\[CVE json\]](./CVE-2026-140028.cve.json) [\[OSV json\]](./CVE-2026-140028.osv.json)



_Last updated: 2026-12-15T17:06:12.251Z_

### Affected

* Apache Tomcat from 11.0.28 through 11.0.29
* Apache Tomcat at 10.1.62
* Apache Tomcat at 9.0.124


### Description

<p>Improper enforcement of message integrity during transmission in a communication channel vulnerability in Apache Tomcat allowed unencrypted cluster messages to be processed when TLS encryption and multicast membership was configured.</p><p>This issue affects Apache Tomcat: from 11.0.28 through 11.0.29, 10.1.62, 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/qgqsmm0hrdg9mlz15mw934r7db201py8


### Credits
* Rongen Wang and Haobo Huang of NitroHex Security LLC (finder)


## Trailing slash on WebDAV PUT/DELETE/PROPPATCH bypasses exact-path and extension constraints ## { #CVE-2026-138046 }

CVE-2026-138046 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138046) [\[CVE json\]](./CVE-2026-138046.cve.json)

_Last updated: 2026-12-15T17:51:15.164Z_

### Affected

* Apache Tomcat from 11.0.1 through 11.0.29
* Apache Tomcat from 10.1.32 through 10.1.62
* Apache Tomcat from 9.0.97 through 9.0.124
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Authentication bypass using an alternate path or channel vulnerability in Apache Tomcat processing requests with a&nbsp;trailing slash on WebDAV PUT/DELETE/PROPPATCH bypasses exact-path and extension constraints.</p><p>This issue affects Apache Tomcat: from 11.0.1 through 11.0.29, from 10.1.32 through 10.1.62, from 9.0.97 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/rmkwp7pmbqxsl9ocp031g36c4f2ktnvw


### Credits
* OpenSec Intelligence (finder)


## HTTP/2 streams reset while queued for execution are never dequeued ## { #CVE-2026-137918 }

CVE-2026-137918 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137918) [\[CVE json\]](./CVE-2026-137918.cve.json)

_Last updated: 2026-12-15T17:54:12.987Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0-M14 through 9.0.124
* Apache Tomcat from 8.5.9 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Missing release of memory after effective lifetime vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0-M14 through 9.0.124, from 8.5.9 through 8.5.100.</p><p>Users are recommended to upgrade to version 11.0.30. 10.1.63, 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/7tz0h068kck2brfmjf8zlhwcxnoyp16y


### Credits
* OpenSec Intelligence (finder)


## Context path normalization cubic CPU consumption ## { #CVE-2026-137599 }

CVE-2026-137599 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137599) [\[CVE json\]](./CVE-2026-137599.cve.json) [\[OSV json\]](./CVE-2026-137599.osv.json)



_Last updated: 2026-12-15T17:53:13.736Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.58 through 7.0.109


### Description

<p>Inefficient Algorithmic Complexity vulnerability in Apache Tomact when normalizing the context path after a call to AsyncContext.dispatch() could trigger a DoS.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124,.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected:&nbsp;from 8.5.0 through 8.5.100, from 7.0.58 through 7.0.109.&nbsp;<span>Older unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/9sxgll3gpmxs94dt11cznt8vl9n7wbt4


## AsyncContext.dispatch() connection leak ## { #CVE-2026-137115 }

CVE-2026-137115 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137115) [\[CVE json\]](./CVE-2026-137115.cve.json) [\[OSV json\]](./CVE-2026-137115.osv.json)



_Last updated: 2026-12-15T17:52:10.661Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M22 through 9.0.124
* Apache Tomcat from 8.5.16 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Missing release of memory after effective lifetime vulnerability in Apache Tomcat caused by incorrect processing of the request URL during an asynchronous dispatch.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M22 through 9.0.124.</p><p><span>The following versions were EOL at the time the CVE was created but are 
known to be affected:</span>&nbsp;from 8.5.16 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;Older unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/bjbjxfxwvkmxo5x6yctn3234x6bnkwpk


## HTTP/2 stream close during async processing can lead to request/response mix-up ## { #CVE-2026-136989 }

CVE-2026-136989 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136989) [\[CVE json\]](./CVE-2026-136989.cve.json) [\[OSV json\]](./CVE-2026-136989.osv.json)



_Last updated: 2026-12-15T17:00:01.056Z_

### Affected

* Apache Tomcat from 11.0.0-M23 through 11.0.29
* Apache Tomcat from 10.1.27 through 10.1.62
* Apache Tomcat from 9.0.92 through 9.0.124


### Description

<p>Incorrect object recycling and re-use vulnerability in Apache Tomcat when an&nbsp;HTTP/2 stream is closed during async processing can lead to request/response mix-up.</p><p>This issue affects Apache Tomcat: from 11.0.0-M23 through 11.0.29, from 10.1.27 through 10.1.62, from 9.0.92 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/gwthv2l8fj3k6d47nxyyqvpsscstxhch


### Credits
* Mike Read (GitHub: Michael-JRead) (finder)


## WebSocket permessage-deflate LZ77 window de-sync ## { #CVE-2026-136824 }

CVE-2026-136824 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136824) [\[CVE json\]](./CVE-2026-136824.cve.json) [\[OSV json\]](./CVE-2026-136824.osv.json)



_Last updated: 2026-12-15T17:01:13.821Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.56 through 7.0.109


### Description

<p>(Incomplete Internal State Distinction) vulnerability in Apache Tomcat when processing WebSocket messages using permessage-deflate and a message is received for which the application has not configured a handler.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.56 through 7.0.109.&nbsp;Older unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/9h2rs79qtfkqwj4sbxw5fph06rq7wljq


### Credits
* Mike Read (GitHub: Michael-JRead) (finder)


## HTTP request smuggling due to processing of bare LF ## { #CVE-2026-136767 }

CVE-2026-136767 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136767) [\[CVE json\]](./CVE-2026-136767.cve.json)

_Last updated: 2026-12-15T16:56:03.162Z_

### Affected

* Apache Tomcat from 11.0.0-M20 through 11.0.29
* Apache Tomcat from 10.1.24 through 10.1.62
* Apache Tomcat from 9.0.89 through 9.0.124
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Inconsistent interpretation of HTTP requests ('HTTP Request/Response smuggling') vulnerability in Apache Tomcat due to processing a bare LF.</p><p>This issue affects Apache Tomcat: from 11.0.0-M20 through 11.0.29, from 10.1.24 through 10.1.62, from 9.0.89 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63, 90.125, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/wdnj1fkyhhsocj5y1723xfskk0o39qyo


### Credits
* Mike Read (GitHub: Michael-JRead) (finder)


## WebDAV special paths not fully protected for COPY or MOVE ## { #CVE-2026-136450 }

CVE-2026-136450 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136450) [\[CVE json\]](./CVE-2026-136450.cve.json) [\[OSV json\]](./CVE-2026-136450.osv.json)



_Last updated: 2026-12-15T16:57:31.949Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Insertion of sensitive information into Externally-Accessible file or directory vulnerability in Apache Tomcat due to missing checks in WebDAV COPY and MOVE.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;<span>Older unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/hort7k4p3bmcg8c9tdrt946pcv9mt53c


### Credits
* Calif.io in collaboration with Anthropic (finder)


## Remote*Valve invalidAuthenticationWhenDeny no longer triggers authentication ## { #CVE-2026-135902 }

CVE-2026-135902 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135902) [\[CVE json\]](./CVE-2026-135902.cve.json)

_Last updated: 2026-12-15T16:58:46.359Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M5 through 10.1.62
* Apache Tomcat from 8.5.71 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected
* Apache Tomcat from 9.0.0.M1 through 9.0.124


### Description

<p>Incorrect implementation of authentication algorithm vulnerability in Apache Tomcat allowed authentication bypass when invalidAuthenticationWhenDeny was configured on a request filter valve.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M5 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected:
from 8.5.71 through 8.5.100.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/towho7hhzlo7r3k758jt3cdvwm1h4r7p


### Credits
* kkobugits (finder)


## AJP request smuggling ## { #CVE-2026-135329 }

CVE-2026-135329 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135329) [\[CVE json\]](./CVE-2026-135329.cve.json) [\[OSV json\]](./CVE-2026-135329.osv.json)



_Last updated: 2026-12-15T16:54:01.810Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.55 through 7.0.109


### Description

<p>Inconsistent interpretation of HTTP requests ('HTTP Request/Response smuggling') vulnerability in Apache Tomcat's AJP connector.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.2.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.55 through 7.0.109. Older unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/hlkg9dzkl2vj8tjlcm7c61bykpfk77r2


### Credits
* kkobugits (finder)


## AJP response mix-up ## { #CVE-2026-135281 }

CVE-2026-135281 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135281) [\[CVE json\]](./CVE-2026-135281.cve.json)

_Last updated: 2026-12-15T16:52:33.097Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Buffer under-read vulnerability in Apache Tomcat meant that a large non-blocking write could result in the response body being split between the current request and the next request received on that connection leading most likely to failure of the second request and possibly leakage of data from the first response to the second.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:&nbsp;</span>from 8.5.0 through 8.5.100.&nbsp;<span>Older unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 and 9.0.125, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/y54j4rdgj7gknsz5jh8r9kkjc758vyqd


### Credits
* Rizwan Bedekar, https://github.com/r-bedekar (finder)


## No timeout while waiting for h2c connection preface leads to DoS ## { #CVE-2026-135103 }

CVE-2026-135103 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135103) [\[CVE json\]](./CVE-2026-135103.cve.json)

_Last updated: 2026-12-15T16:50:24.238Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.20 through 9.0.124
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Tomcat during parsing of h2c connection preface can lead to a DoS.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.20 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/m3zfvg73h3s9sofy50mgzrm7kk0jtyld


## HTTP/2 stream error during async processing leaks the StreamProcessor leading to DoS ## { #CVE-2026-133868 }

CVE-2026-133868 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133868) [\[CVE json\]](./CVE-2026-133868.cve.json)

_Last updated: 2026-12-15T16:46:20.522Z_

### Affected

* Apache Tomcat from 11.0.0-M26 through 11.0.29
* Apache Tomcat from 10.1.30 through 10.1.62
* Apache Tomcat from 9.0.95 through 9.0.124
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Missing release of memory after effective lifetime vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M26 through 11.0.29, from 10.1.30 through 10.1.62, 9.0.95 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125 which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/ds5j824dswo71f7cqcwjy9ydrtd4hc02


### Credits
* kkobugits (finder)


## Cluster TLS-PSK configured to use TLS 1.3 does not validate peer ## { #CVE-2026-133325 }

CVE-2026-133325 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133325) [\[CVE json\]](./CVE-2026-133325.cve.json) [\[OSV json\]](./CVE-2026-133325.osv.json)



_Last updated: 2026-11-20T19:13:32.187Z_

### Affected

* Apache Tomcat from 11.0.28 through 11.0.29
* Apache Tomcat at 10.1.62
* Apache Tomcat at 9.0.124


### Description

<p>Key exchange without entity authentication vulnerability in Apache Tomcat allowed an unauthenticated node to join a cluster when the cluster was secured with TLS 1.3 and TLS-PSK.</p><p>This issue affects Apache Tomcat: 11.0.28-11.0.29, 10.1.62, 9.0.124.</p><p>Users are recommended to switch to TLS 1.2 and TLS-PSK or upgrade to version 11.0.30, 10.1.63 or 9.0.125 (when released), which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/b53dmjwf81667pw1r27zxx8s6hw71bdn


### Credits
* Mike Read (GitHub: Michael-JRead) (finder)


## HTTP/2 sendfile write timeout leaves the connection open ## { #CVE-2026-132614 }

CVE-2026-132614 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132614) [\[CVE json\]](./CVE-2026-132614.cve.json)

_Last updated: 2026-12-15T16:49:06.100Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.19 through 9.0.124
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Missing release of resource after effective lifetime vulnerability in Apache Tomcat enables DoS via connection exhaustion when HTTP/2 sendfile is used.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.19 through 9.0.124.&nbsp;</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/fxp0qgv78d2ww3xj7l9ynjjycycx7s0y


### Credits
* kkobugits (GitHub: https://github.com/kkobugits) (finder)


## ExpiresFilter removes existing Cache-Control: private header ## { #CVE-2026-121649 }

CVE-2026-121649 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-121649) [\[CVE json\]](./CVE-2026-121649.cve.json) [\[OSV json\]](./CVE-2026-121649.osv.json)



_Last updated: 2026-11-19T21:39:39.649Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.0.M1 through 9.0.123
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.1 through 7.0.109


### Description

<p>Use of cache containing sensitive information vulnerability in Apache Tomcat's ExpiresFilter caused by the filter removing cache-control header fields set by the authentication layer.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.0.M1 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.1 through 7.0.109.&nbsp;<span>Older unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/dtgwcln115k2tdjj2kxctlwq3584qgj8


### Credits
* Charlie Eriksen @ Aikido Security (finder)


## LockOutRealm bypass via leading and/or trailing space ## { #CVE-2026-118580 }

CVE-2026-118580 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118580) [\[CVE json\]](./CVE-2026-118580.cve.json) [\[OSV json\]](./CVE-2026-118580.osv.json)



_Last updated: 2026-12-15T16:44:18.092Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.29
* Apache Tomcat from 10.1.0-M1 through 10.1.62
* Apache Tomcat from 9.0.0.M1 through 9.0.124
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Improper neutralization of whitespace vulnerability in Apache Tomcat allowed the LockoutRealm to be bypassed.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;<span>Older unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125 which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/xbrmv3lpwjkc3tfyvr7b22zqztxnpfz6


### Credits
* Mike Read (GitHub: Michael-JRead) (finder)


## CGIServlet drops chunked POST body and can hang worker thread ## { #CVE-2026-118436 }

CVE-2026-118436 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118436) [\[CVE json\]](./CVE-2026-118436.cve.json) [\[OSV json\]](./CVE-2026-118436.osv.json)



_Last updated: 2026-11-19T21:37:14.667Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.0.M1 through 9.0.123
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Allocation of resources without limits or throttling vulnerability in Apache Tomcat in the CGI Servlet when handling POST bodies can result in a DoS for some inputs.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.0.M1 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/0jkz4td743358k468vrgp3vwl028rmdc


## Memory leak on HTTP upgrade leads to DoS ## { #CVE-2026-118233 }

CVE-2026-118233 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118233) [\[CVE json\]](./CVE-2026-118233.cve.json)

_Last updated: 2026-11-19T21:36:32.944Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.41 through 9.0.123
* Apache Tomcat from 8.5.61 through 8.5.100
* Apache Tomcat before 8.5.61 unaffected


### Description

<p>Allocation of resources without limits or throttling vulnerability in Apache Tomcat during HTTP upgrade in some circumstances lead to possible DoS.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.41 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.61 through 8.5.100.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/3olz7x0b179fph4t4zdvslo1p5brghq3


## RewriteValve [F]/[G]/[R] rule matches do not stop processing ## { #CVE-2026-118028 }

CVE-2026-118028 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118028) [\[CVE json\]](./CVE-2026-118028.cve.json)

_Last updated: 2026-11-19T21:29:50.536Z_

### Affected

* Apache Tomcat from 11.0.0-M18 through 11.0.27
* Apache Tomcat from 10.1.20 through 10.1.61
* Apache Tomcat from 9.0.87 through 9.0.123
* Apache Tomcat at 8.5.100
* Apache Tomcat before 8.5.100 unaffected


### Description

<p>Execution After Redirect (EAR) vulnerability in Apache Tomcat in RedirectValve affecting flags [F], [G] and [R].</p><p>This issue affects Apache Tomcat: from 11.0.0-M18 through 11.0.27, from 10.1.20 through 10.1.61, from 9.0.87 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span>&nbsp;8.5.100.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62, 9.0.124, which fixes the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/jkny14sj62px2hswp7fjk1s5889m5d5r


### Credits
* Yuval Saggie and Mor Weinberger (powered by Echo Frontier) (finder)


## Fix for CVE-2026-25854 was incomplete ## { #CVE-2026-117517 }

CVE-2026-117517 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117517) [\[CVE json\]](./CVE-2026-117517.cve.json) [\[OSV json\]](./CVE-2026-117517.osv.json)



_Last updated: 2026-11-19T21:28:53.736Z_

### Affected

* Apache Tomcat from 11.0.19 through 11.0.27
* Apache Tomcat from 10.1.53 through 10.1.61
* Apache Tomcat from 9.0.116 through 9.0.123


### Description

<p>The fix for CVE-2026-25854 was incomplete.</p><p>This issue affects Apache Tomcat: from 11.0.19 through 11.0.27, from 10.1.53 through 10.1.61, from 9.0.116 through 9.0.123.</p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/jshmkv50msc5lgwwqzt2b98w3t2n2v7w


### Credits
* Yanbing Chen at Zhejiang Sci-Tech University (cyb@zstu.edu.cn) (finder)


## HTTP/2 checks frame type before size leads to DoS ## { #CVE-2026-116830 }

CVE-2026-116830 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116830) [\[CVE json\]](./CVE-2026-116830.cve.json) [\[OSV json\]](./CVE-2026-116830.osv.json)



_Last updated: 2026-11-19T21:27:37.933Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.20 through 9.0.123


### Description

<p>Missing release of resource after effective lifetime vulnerability in Apache Tomcat's HTTP/2 initial connection handling leads to DoS.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.20 through 9.0.123.</p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/dsnks241sjb4fl3v3kl86fg24m1yspk6


## Memory leak with OWB integration leads to DoS ## { #CVE-2026-116600 }

CVE-2026-116600 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116600) [\[CVE json\]](./CVE-2026-116600.cve.json) [\[OSV json\]](./CVE-2026-116600.osv.json)



_Last updated: 2026-11-19T21:26:25.576Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.22 through 9.0.123
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.43 through 7.0.109


### Description

<p>Missing release of memory after effective lifetime vulnerability in Apache Tomcat via WebSocket.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.22 through 9.0.123</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.43 through 7.0.109<span>.&nbsp;</span><span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.0.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/3rmv2290wywfhosv5okqmbqc2m1nxjtl


## Jakarta Authentication secureResponse AuthException sends unprotected HTTP 200 response ## { #CVE-2026-116561 }

CVE-2026-116561 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116561) [\[CVE json\]](./CVE-2026-116561.cve.json) [\[OSV json\]](./CVE-2026-116561.osv.json)



_Last updated: 2026-11-19T21:25:25.711Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.0.M1 through 9.0.123
* Apache Tomcat from 8.5.0 through 8.5.100


### Description

<p>Improper cleanup on thrown exception vulnerability in Apache Tomcat meant that an HTTP 200 response was sent rather than an HTTP 500 response after a AuthException was thrown during Jakarta Authentication secureResponse().</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.0.M1 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.0.62 or 9.0.124, which fix the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/9y0d1yx9k8ghhp6j74glfwytttf9ck2t


### Credits
* Moritz Theile (finder)


## Incorrect security-role-ref with RequestDispatcher.forward() ## { #CVE-2026-106012 }

CVE-2026-106012 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-106012) [\[CVE json\]](./CVE-2026-106012.cve.json) [\[OSV json\]](./CVE-2026-106012.osv.json)



_Last updated: 2026-11-19T21:24:16.639Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.0.M1 through 9.0.123
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Incorrect Authorization vulnerability in Apache Tomcat could occur during a request dispatch if the request depended on a security-role-ref provided by the dispatch target.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.0.M1 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124, which fixes the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/psblmhrl81jkcphf65pp3v5m1lpnyld6


### Credits
* Moritz Theile (finder)


## AJP response mix-up ## { #CVE-2026-103119 }

CVE-2026-103119 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103119) [\[CVE json\]](./CVE-2026-103119.cve.json) [\[OSV json\]](./CVE-2026-103119.osv.json)



_Last updated: 2026-10-20T13:54:21.051Z_

### Affected

* Apache Tomcat from 11.0.0-M25 through 11.0.26


### Description

<p>Buffer under-read vulnerability in Apache Tomcat meant that a large non-blocking write could result in the response body being split between the current request and the next request received on that connection leading most likely to failure of the second request and possibly leakage of data from the first response to the second.</p><p>This issue affects Apache Tomcat: from 11.0.0-M25 through 11.0.26.</p><p>Users are recommended to upgrade to version 11.0.27, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/sk2cg4k077fwcqbm6tqz2n700nq06h80


### Credits
* Tuomo Hänninen (finder)


## HTTP/2 request/response mix-up after error during async processing ## { #CVE-2026-101356 }

CVE-2026-101356 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101356) [\[CVE json\]](./CVE-2026-101356.cve.json) [\[OSV json\]](./CVE-2026-101356.osv.json)



_Last updated: 2026-10-20T13:46:56.958Z_

### Affected

* Apache Tomcat from 11.0.22 through 11.0.26
* Apache Tomcat from 10.1.55 through 10.1.60
* Apache Tomcat from 9.0.118 through 9.0.122


### Description

<p>Incorrect object recycling and re-use vulnerability in Apache Tomcat affecting HTTP/2 processing of asynchronous servlets can trigger request and/or response mix-up between users.</p><p>This issue affects Apache Tomcat: from 11.0.22 through 11.0.26, from 10.1.55 through 10.1.60, from 9.0.118 through 9.0.122.</p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61 or 9.0.123, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d1xjt7bbjqw7y7n5mcb4fm815hpfgc27


## JNDIRealm bind credential validation fails open for non-GSSAPI SASL mechanisms ## { #CVE-2026-101296 }

CVE-2026-101296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101296) [\[CVE json\]](./CVE-2026-101296.cve.json) [\[OSV json\]](./CVE-2026-101296.osv.json)



_Last updated: 2026-10-21T06:31:51.744Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.26
* Apache Tomcat from 10.1.0-M1 through 10.1.60
* Apache Tomcat from 9.0.0.M1 through 9.0.122
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>A missing critical step in authentication vulnerability in Apache Tomcat when the JNDI realm was configured with with a non GSSAPI SASL authentication mechanism&nbsp;<span>allowed attackers to authenticate without providing the correct password.</span></p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.26, from 10.1.0-M1 through 10.1.60, from 9.0.0.M1 through 9.0.122.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61 or 9.0.123, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/bl52b9go9ckoov8x4v3dt6rkm573cygd


### Credits
* Sai Sreewathsa Kovalluri, Shon Babu, and Kannan K of Innspark Solutions Private Limited (finder)


## Multiple vulnerabilities in EncryptInterceptor ## { #CVE-2026-95517 }

CVE-2026-95517 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-95517) [\[CVE json\]](./CVE-2026-95517.cve.json) [\[OSV json\]](./CVE-2026-95517.osv.json)



_Last updated: 2026-11-19T21:23:20.683Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.27
* Apache Tomcat from 10.1.0-M1 through 10.1.61
* Apache Tomcat from 9.0.13 through 9.0.123
* Apache Tomcat from 8.5.38 through 8.5.100
* Apache Tomcat from 7.0.100 through 7.0.109


### Description

<p>Reliance on obfuscation or encryption of Security-Relevant inputs without integrity checking, Improper validation of integrity check value, Cleartext transmission of sensitive information vulnerability in the EncryptInterceptor of Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.27, from 10.1.0-M1 through 10.1.61, from 9.0.13 through 9.0.123.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.38 through 8.5.100, from 7.0.100 through 7.0.109.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.29, 10.1.62 or 9.0.124 and switch to TLS-PSK to encrypt cluster communication, which fixes the issue.<br>Note: Tomcat 11.0.28 was not released</p>

### References
* https://lists.apache.org/thread.html/xfm33r26trsr90v71wr9hcpv0gvt6l9m


### Credits
* Han Sang-Kyung (GitHub: HAN-BAMBO) (finder)


## Absolute domain name bypass of strict SNI validation ## { #CVE-2026-94232 }

CVE-2026-94232 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-94232) [\[CVE json\]](./CVE-2026-94232.cve.json) [\[OSV json\]](./CVE-2026-94232.osv.json)



_Last updated: 2026-12-15T16:42:52.664Z_

### Affected

* Apache Tomcat from 11.0.25 through 11.0.29
* Apache Tomcat from 10.1.58 through 10.1.62
* Apache Tomcat from 9.0.121 through 9.0.124


### Description

<p>Improper input validation vulnerability in Apache Tomcat due to incomplete fix for CVE-2026-65637.</p><p>This issue affects Apache Tomcat: from 11.0.25 through 11.0.29, from 10.1.58 through 10.1.62, from 9.0.121 through 9.0.124.</p><p>Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.<br></p>

### References
* https://lists.apache.org/thread.html/w09fr7bl10hbmd08x0vw5xhvcn3y5khg


### Credits
* Opr4 (finder)
* Mike Read (GitHub: Michael-JRead) (finder)


## Possible TLS 1.3 connection failures ## { #CVE-2026-93446 }

CVE-2026-93446 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-93446) [\[CVE json\]](./CVE-2026-93446.cve.json) [\[OSV json\]](./CVE-2026-93446.osv.json)



_Last updated: 2026-10-20T13:44:41.706Z_

### Affected

* Apache Tomcat from 11.0.0-M21 through 11.0.26
* Apache Tomcat from 10.1.25 through 10.1.60
* Apache Tomcat from 9.0.90 through 9.0.122


### Description

<p>Incomplete cleanup vulnerability in Apache Tomcat could cause TLS 1.3 connections to fail intermittently.</p><p>This issue affects Apache Tomcat: from 11.0.0-M21 through 11.0.26, from 10.1.25 through 10.1.60, from 9.0.90 through 9.0.122.</p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61 or 9.0.123, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/zh87okr5qspv4byzfpy2w6dqrokrnxzw


### Credits
* FHMTT (https://github.com/FHMTT) (finder)


## HTTP/2 trailer header cross-contamination ## { #CVE-2026-88041 }

CVE-2026-88041 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-88041) [\[CVE json\]](./CVE-2026-88041.cve.json) [\[OSV json\]](./CVE-2026-88041.osv.json)



_Last updated: 2026-10-20T13:43:38.220Z_

### Affected

* Apache Tomcat from 11.0.0-M23 through 11.0.26
* Apache Tomcat from 10.1.27 through 10.1.60
* Apache Tomcat from 9.0.92 through 9.0.122


### Description

<p>Incomplete cleanup vulnerability in Apache Tomcat allowed an trailer information from a previous request to leak into a subsequent request.</p><p>This issue affects Apache Tomcat: from 11.0.0-M23 through 11.0.26, from 10.1.27 through 10.1.60, from 9.0.92 through 9.0.122.</p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61 or 9.0.123, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/dnmm9l3byytg3l66nk1jrqfrl7jty7n1


### Credits
* Wentao He (finder)


## WebSocket message smuggling with per-message-deflate ## { #CVE-2026-87022 }

CVE-2026-87022 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-87022) [\[CVE json\]](./CVE-2026-87022.cve.json) [\[OSV json\]](./CVE-2026-87022.osv.json)



_Last updated: 2026-09-23T11:33:00.361Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M1 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.56 through 7.0.109


### Description

<p>Improper handling of length parameter inconsistency vulnerability in Apache Tomcat allows WebSocket message smuggling when per-message-deflate is used.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0.M1 through 9.0.121.</p><p><span>The following versions were EOS at the time the CVE was created but are known to be affected:</span><span>&nbsp;</span>from 8.5.0 through 8.5.100, from 7.0.56 through 7.0.109.&nbsp;<span>Other unsupported versions may also be affected.</span></p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.1.22, which fix the issue.</p>

### References
* https://lists.apache.org/thread/ypvlkjqsq0480fnk9jm6h9qllddwlw4w


### Credits
* krsecurity(kongr) (finder)


## Regression in fix for CVE-2026-41293 can trigger request header mix-up ## { #CVE-2026-86350 }

CVE-2026-86350 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86350) [\[CVE json\]](./CVE-2026-86350.cve.json) [\[OSV json\]](./CVE-2026-86350.osv.json)



_Last updated: 2026-09-23T11:31:41.878Z_

### Affected

* Apache Tomcat from 11.0.22 through 11.0.25
* Apache Tomcat from 10.1.55 through 10.1.59
* Apache Tomcat from 9.0.118 through 9.0.121


### Description

<p>Inconsistent interpretation of HTTP/2 requests ('HTTP Request/Response smuggling') vulnerability in Apache Tomcat caused by a&nbsp;regression in fix for CVE-2026-41293 can trigger request header mix-up.</p><p>This issue affects Apache Tomcat: from 11.0.22 through 11.0.25, from 10.1.55 through 10.1.59, from 9.0.118 through 9.0.121.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/mss45z99lcdd5dtpgcn45dy82f3toswc


### Credits
* Jeppe Weikop (finder)


## Fix for CVE-2026-34500 was incomplete. OCSP checks sometimes soft-fail with FFM even when soft-fail is disabled ## { #CVE-2026-86248 }

CVE-2026-86248 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86248) [\[CVE json\]](./CVE-2026-86248.cve.json) [\[OSV json\]](./CVE-2026-86248.osv.json)



_Last updated: 2026-09-23T11:29:42.006Z_

### Affected

* Apache Tomcat from 11.0.0-M14 through 11.0.25
* Apache Tomcat from 10.1.22 through 10.1.59
* Apache Tomcat from 9.0.92 through 9.0.121


### Description

<p>CLIENT_CERT authentication does not fail as expected for some scenarios when soft fail is disabled vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M14 through 11.0.25, from 10.1.22 through 10.1.59, from 9.0.92 through 9.0.121.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/nmkmjp9l53y8h3oc4n8fc0bkw9dv15sk


### Credits
* Mike Read (github.com/Michael-JRead) (finder)


## Client certificate requirements can be down-graded ## { #CVE-2026-86247 }

CVE-2026-86247 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86247) [\[CVE json\]](./CVE-2026-86247.cve.json) [\[OSV json\]](./CVE-2026-86247.osv.json)



_Last updated: 2026-09-23T12:32:05.207Z_

### Affected

* Apache Tomcat Native from 2.0.0 through 2.0.15
* Apache Tomcat Native from 1.3.0 through 1.3.8


### Description

<p>Race condition within a thread vulnerability in Apache Tomcat Native allowed client certificate verification requirements to be down-graded for some configurations.</p><p>This issue affects Apache Tomcat Native: from 2.0.0 through 2.0.15, from 1.3.0 through 1.3.8. Unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 2.0.16 or 1.3.9, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/obsson6zhvfg0wsp2bx602l61ltj87r1


## Insecure OpenSSL options enabled ## { #CVE-2026-86246 }

CVE-2026-86246 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86246) [\[CVE json\]](./CVE-2026-86246.cve.json) [\[OSV json\]](./CVE-2026-86246.osv.json)



_Last updated: 2026-09-23T12:26:49.763Z_

### Affected

* Apache Tomcat Native from 2.0.0 through 2.0.15
* Apache Tomcat Native from 1.3.0 through 1.3.8


### Description

<p>Initialization of a resource with an insecure default vulnerability in Apache Tomcat Native enabled insecure options&nbsp;by default  including ALLOW_CLIENT_RENEGOTIATION, NO_EXTENDED_MASTER_SECRET, IGNORE_UNEXPECTED_EOF and ALLOW_NO_DHE_KEX.</p><p>This issue affects Apache Tomcat Native: from 2.0.0 through 2.0.15, from 1.3.0 through 1.3.8. Earlier unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 2.0.16 or 1.3.9, which fix the issue.</p>

### References
* https://lists.apache.org/thread/dgyvfwb24nbk45ptvlhdyhdhl5o7k5ol


## DoS via TLS handshake ## { #CVE-2026-86243 }

CVE-2026-86243 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86243) [\[CVE json\]](./CVE-2026-86243.cve.json) [\[OSV json\]](./CVE-2026-86243.osv.json)



_Last updated: 2026-09-23T12:25:22.657Z_

### Affected

* Apache Tomcat Native from 2.0.0 through 2.0.15
* Apache Tomcat Native from 1.3.0 through 1.3.8


### Description

<p>Buffer over-read vulnerability in Apache Tomcat Native during the TLS handshake permits a malicious user to trigger a DoS via a JVM crash.</p><p>This issue affects Apache Tomcat Native: from 2.0.0 through 2.0.15, from 1.3.0 through 1.3.8. Earlier, unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 1.3.9 or 2.0.16, which fix the issue.</p>

### References
* https://lists.apache.org/thread/8p4jf02w54m22x0cwpq2x53w3ov8o557


## TOCTOU when setting specific permissions for Unix Domain Sockets - Fix for CVE-2026-65183 did not address APR connector ## { #CVE-2026-80353 }

CVE-2026-80353 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80353) [\[CVE json\]](./CVE-2026-80353.cve.json) [\[OSV json\]](./CVE-2026-80353.osv.json)



_Last updated: 2026-10-20T13:42:11.311Z_

### Affected

* Apache Tomcat from 9.0.47 through 9.0.122


### Description

<p>Time-of-check time-of-use (TOCTOU) race condition vulnerability in Apache Tomcat&nbsp;<span>when creating unix domain sockets for the APR/Native connector allows an unauthorised local user to access the unix domain socket. The fix for CVE-2026-65183 only addressed the NIO connector. It did not address the same issue in the APR/Native connector.</span></p><p>This issue affects Apache Tomcat: from 9.0.47 through 9.0.122.</p><p>Users are recommended to upgrade to version 9.0.123, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/tr0q87qwvs80p9hc53tkwpzvnx0ywftr


### Credits
* h1ei1 (finder)


## WebSocket DoS due to lost asynchronous write timeout ## { #CVE-2026-79677 }

CVE-2026-79677 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79677) [\[CVE json\]](./CVE-2026-79677.cve.json)

_Last updated: 2026-09-23T11:28:09.788Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M1 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.43 through 7.0.109
* Apache Tomcat before 7.0.43 unaffected


### Description

<p>Missing release of resource after effective lifetime, Comparison using wrong factors vulnerability in Apache Tomcat allows a denial of service as a result of lost time outs for asynchronous WebSocket writes.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0.M1 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are known to be affected: from 8.5.0 through 8.5.100, from 7.0.43 through 7.0.109.&nbsp;Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/bzwps6ck4szf2hmksbbon3syyl9qnkv8


## HTTP/2 DoS via malformed request ## { #CVE-2026-78437 }

CVE-2026-78437 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78437) [\[CVE json\]](./CVE-2026-78437.cve.json)

_Last updated: 2026-09-23T11:26:34.360Z_

### Affected

* Apache Tomcat from 11.0.19 through 11.0.25
* Apache Tomcat from 10.1.53 through 10.1.59
* Apache Tomcat from 9.0.116 through 9.0.121
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Incomplete cleanup vulnerability in Apache Tomcat allows a malformed request to potentially (depends on timing) cause one request from another user to fail.</p><p>This issue affects Apache Tomcat: from 11.0.19 through 11.0.25, from 10.1.53 through 10.1.59, from 9.0.116 through 9.0.121.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/qkmsos3s8chn5053qr466rzwv6sk5gjg


## AJP DoS via missing request body ## { #CVE-2026-78383 }

CVE-2026-78383 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78383) [\[CVE json\]](./CVE-2026-78383.cve.json) [\[OSV json\]](./CVE-2026-78383.osv.json)



_Last updated: 2026-09-23T11:23:22.592Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M1 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Allocation of resources without limits or throttling vulnerability in Apache Tomcat allows an unauthenticated AJP request to pin an AJP processing thread leading to denial of service.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0.M1 through 9.0.121.</p><p><span>The following versions were EOL at the time the CVE was created but are known to be affected: from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other unsupported versions may also be affected.</span></p><p><span>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</span></p>

### References
* https://lists.apache.org/thread/tyqcqk99g7ghgk22641vf67vghcyswnw


## DoS via busy wait during WebSocket close ## { #CVE-2026-77791 }

CVE-2026-77791 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77791) [\[CVE json\]](./CVE-2026-77791.cve.json)

_Last updated: 2026-09-23T11:21:10.244Z_

### Affected

* Apache Tomcat from 11.0.0-M5 through 11.0.25
* Apache Tomcat from 10.1.8 through 10.1.59
* Apache Tomcat from 9.0.74 through 9.0.121
* Apache Tomcat from 8.5.88 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Tomcat during sending of WebSocket close message enabled a DoS attack.</p><p>This issue affects Apache Tomcat: from 11.0.0-M5 through 11.0.25, from 10.1.8 through 10.1.59, from 9.0.74 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.88 through 8.5.100. Other unsupported versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/mb1pjjooqytrl6hbvbt3rw1lqwlon4cz


## Stale HPACK emitter injects trailers into recycled pooled Request ## { #CVE-2026-77762 }

CVE-2026-77762 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77762) [\[CVE json\]](./CVE-2026-77762.cve.json)

_Last updated: 2026-09-30T14:50:00.335Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.39 through 9.0.121
* Apache Tomcat from 8.5.59 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Concurrent Execution using Shared Resource with Improper Synchronization ('Race Condition') vulnerability in Apache Tomcat allows an attacker to inject trailer fields into another HTTP/2 request.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.39 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.59 through 8.5.100. Other unsupported versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60, 9.0.122, which fix&nbsp;the issue.</p>

### References
* https://lists.apache.org/thread/y5r9fvjo7ol24mkoyoc0st8bqrfyqcyn


## Transfer-Encoding honored for HTTP/1.0 requests ## { #CVE-2026-77756 }

CVE-2026-77756 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77756) [\[CVE json\]](./CVE-2026-77756.cve.json)

_Last updated: 2026-09-23T11:18:08.824Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.47 through 9.0.121
* Apache Tomcat from 8.5.67 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Inconsistent Interpretation of HTTP Requests ('HTTP Request/Response Smuggling') vulnerability in Apache Tomcat caused by processing the transfer-encoding header for an HTTP/1.0 request may allow an attacker to cause one request from another user to fail when Tomcat is located behind a reverse proxy.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.47 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.67 through 8.5.100. Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/bl5b6rxqh3vb2k9bj2794vhor7o6xl3z


## Bypass of security constraints for WebSocket endpoints ## { #CVE-2026-76183 }

CVE-2026-76183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-76183) [\[CVE json\]](./CVE-2026-76183.cve.json)

_Last updated: 2026-09-30T14:54:20.446Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M1 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.43 through 7.0.109
* Apache Tomcat before 7.0.43 unaffected


### Description

<p>Authentication Bypass by Alternate Name vulnerability in Apache Tomcat allowed the security constraints for any WebSocket endpoint to be bypassed.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0.M1 through 9.0.121.</p><p>The following versions were EOS at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.43 through 7.0.109. Other unsupported versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60 or 9.0.122, which fix the issue.</p>

### References
* https://lists.apache.org/thread/45mxk8nj2q8pkhct6lfxkvtm2jpywrsp


### Credits
* Zhang Yilin (finder)


## Cross-context authentication mix-up with Jakarta Authentication configured ## { #CVE-2026-75973 }

CVE-2026-75973 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75973) [\[CVE json\]](./CVE-2026-75973.cve.json)

_Last updated: 2026-09-23T11:14:11.138Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M4 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Improper Authentication vulnerability in Apache Tomcat. When Jakarta Authentication was configured with SimpleAuthConfigProvider as the default provider and multiple web application used that provider, the realm for the first web application to authenticate a request would be used for all web applications.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0.M4 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100. Other unsupported versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.26, 10.1.60, 9.0.122, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/njjcdkkzqyzx4n3ffc4ffjmyh5mpl1gr


### Credits
* 0xCc.zhang (finder)


## Jasper JSTL <c:redirect> plug-in implementation omits page abort (SKIP_PAGE) ## { #CVE-2026-74049 }

CVE-2026-74049 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-74049) [\[CVE json\]](./CVE-2026-74049.cve.json) [\[OSV json\]](./CVE-2026-74049.osv.json)



_Last updated: 2026-10-20T13:37:48.844Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.26
* Apache Tomcat from 10.1.0-M1 through 10.1.60
* Apache Tomcat from 9.0.0.M1 through 9.0.122
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109


### Description

<p>Execution After Redirect (EAR) vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.26, from 10.1.0-M1 through 10.1.60, from 9.0.0.M1 through 9.0.122.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other unsupported versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61, 9.0.123, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/lolc9wo4tzjog2tnwctv93hz9gjcdnc6


### Credits
* 0xCc.zhang (finder)


## OpenSSL-FFM FIPS failure does not prevent start-up ## { #CVE-2026-74048 }

CVE-2026-74048 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-74048) [\[CVE json\]](./CVE-2026-74048.cve.json) [\[OSV json\]](./CVE-2026-74048.osv.json)



_Last updated: 2026-10-20T13:36:44.418Z_

### Affected

* Apache Tomcat from 11.0.0-M14 through 11.0.26
* Apache Tomcat from 10.1.22 through 10.1.60
* Apache Tomcat from 9.0.92 through 9.0.122


### Description

<p>Not Failing Securely ('Failing Open') vulnerability in Apache Tomcat. If the&nbsp;OpenSSLLifecycleListener is configured to use FIPS mode but FIPS activation fails, Tomcat logs and error but continues to use JSSE in non-FIPS mode with the provided configuration.</p><p>This issue affects Apache Tomcat: from 11.0.0-M14 through 11.0.26, from 10.1.22 through 10.1.60, from 9.0.92 through 9.0.122.</p><p>Users are recommended to upgrade to version 11.0.27, 10.1.61 or 9.0.123, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/v5ry0sx1c7x1wr5mx4cddj3p3mv1ho6m


### Credits
* 0xCc.zhang (finder)


## OpenSSL and OpenSSL-FFM TLS implementations ignore CRLs when certificate uses a keystore ## { #CVE-2026-73581 }

CVE-2026-73581 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73581) [\[CVE json\]](./CVE-2026-73581.cve.json)

_Last updated: 2026-10-29T10:01:31.500Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.25
* Apache Tomcat from 10.1.0-M1 through 10.1.59
* Apache Tomcat from 9.0.0.M1 through 9.0.121
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat before 8.5.0 unaffected


### Description

<p>Improper Check for Certificate Revocation vulnerability in Apache Tomcat. Both the OpenSSL and OpenSSL-FFM TLS implementations ignore CRLs when certificate uses a keystore.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.25, from 10.1.0-M1 through 10.1.59, from 9.0.0-M1 through 9.0.121.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100.&nbsp;Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.26, 10.1.59, 9.0.122, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/r0dj3h1pbn4wv96fhsfrnz3t6874t6do


### Credits
* Arpit Jain (GitHub handle: arpitjain099) (finder)


## Authenticated WebSocket session survives end of HTTP session ## { #CVE-2026-73180 }

CVE-2026-73180 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73180) [\[CVE json\]](./CVE-2026-73180.cve.json)

_Last updated: 2026-08-25T22:02:05.424Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.43 through 7.0.109
* Apache Tomcat before 7.0.43 unaffected


### Description

<p>Insufficient Session Expiration vulnerability in Apache Tomcat meant that if the session ID for an authenticated HTTP session was changed after a WebSocket connection had been established under that authenticated HTTP session, the WebSokcet session would not be closed as required by the Jakarta WebSocket specification when the HTTP session ended.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.43 through 7.0.109.&nbsp;Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/3j15vztszpyqss253mjq5v1kp7s6hooq


### Credits
* 0xCc.zhang (finder)


## DoS via allocation leak in HTTP/2 backlog tracking when a stream is reset ## { #CVE-2026-68763 }

CVE-2026-68763 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68763) [\[CVE json\]](./CVE-2026-68763.cve.json)

_Last updated: 2026-08-25T22:00:46.348Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.39 through 9.0.120
* Apache Tomcat from 8.5.59 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Tomcat&nbsp;via an allocation leak in the HTTP/2 backlog tracking when a stream is reset</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.39 through 9.0.120.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.59 through 8.5.100.&nbsp;Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/tv51ty39ppv41v04hdtkp9dp7tg02nzl


### Credits
* Zhen Kong (finder)


## Principal lookup can fail open in some cases ## { #CVE-2026-68569 }

CVE-2026-68569 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68569) [\[CVE json\]](./CVE-2026-68569.cve.json)

_Last updated: 2026-09-21T11:06:10.114Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Improper Authentication vulnerability in Apache Tomcat meant that in some circumstances (e.g. CLIENT-CERT, SPNEGO) that a user would be authenticated even if the user did not exist in the DataSourceRealm.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120.</p><p></p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other unsupported versions may also be affected.</p><p></p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/8robqo76q0osxgw0b5lcwgz0hcf9h4zc


## Redirect after FORM auth may bypass method specific constraints ## { #CVE-2026-68525 }

CVE-2026-68525 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68525) [\[CVE json\]](./CVE-2026-68525.cve.json)

_Last updated: 2026-08-25T21:57:41.237Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Incorrect Authorization vulnerability in Apache Tomcat's FORM authentication process allows the bypassing of a security constraint that limits user has access to a resource POST but not GET.</p><p></p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120.</p><p></p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other unsupported versions may also be affected.</p><p></p><p></p><p></p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/x1y2lfsgzxwzc456f8954vbvgn03zhd7


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## Servlet role references can bypass declarative role constraints ## { #CVE-2026-66422 }

CVE-2026-66422 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66422) [\[CVE json\]](./CVE-2026-66422.cve.json)

_Last updated: 2026-08-25T21:55:30.486Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.25 through 9.0.120
* Apache Tomcat from 8.5.46 through 8.5.100
* Apache Tomcat from 7.0.97 through 7.0.109
* Apache Tomcat before 7.0.97 unaffected


### Description

<p>Improper Authorization vulnerability in Apache Tomcat cause by security-role-ref definitions being incorrectly used as role aliases within the Realm in additional to the correct usage with Request.isUserInRole().</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.25 through 9.0.120.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.46 through 8.5.100, from 7.0.97 through 7.0.109. Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/j5plylz1b2vhqvbkqn7k58nygxhcpk73


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## DoS via WebSocket chat example ## { #CVE-2026-66299 }

CVE-2026-66299 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66299) [\[CVE json\]](./CVE-2026-66299.cve.json)

_Last updated: 2026-07-28T14:29:15.948Z_

### Affected

* Apache Tomcat from 11.0.0-M20 through 11.0.24
* Apache Tomcat from 10.1.24 through 10.1.57
* Apache Tomcat from 9.0.89 through 9.0.120
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Tomcat's WebSocket chat example.</p><p>This issue affects Apache Tomcat: from 11.0.0-M20 through 11.0.24, from 10.1.24 through 10.1.57, from 9.0.89 through 9.0.120. Users who have followed the security guidance to remove the examples web application are not affected by this issue.</p><p>Users are recommended to remove the examples web application or to upgrade to version 11.0.25, 10.1.58 or 9.0.121 (when released), which fix the issue.</p>

### References
* https://lists.apache.org/thread/8owczcc1o8qw1rxmg9gvfk4w2jnh4l5k


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## RewriteValve [N] restarts at the second rule and may bypass access control ## { #CVE-2026-65927 }

CVE-2026-65927 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65927) [\[CVE json\]](./CVE-2026-65927.cve.json)

_Last updated: 2026-08-25T21:53:14.011Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109 unaffected
* Apache Tomcat before 7.0.0 unaffected


### Description

<p>Off-by-one Error vulnerability in Apache Tomcat impacting the [N] flag on the rewrite valves causes rewrite processing to restart at the second rule rather than the first rule.</p><p></p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: from 8.5.0 through 8.5.100. Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121 which fix the issue.</p><p></p>

### References
* https://lists.apache.org/thread/st1dx1zyn5y7ny2s0sscmh6lrv3worr4


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## Limited replay attack possible with DIGEST authentication ## { #CVE-2026-65905 }

CVE-2026-65905 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65905) [\[CVE json\]](./CVE-2026-65905.cve.json) [\[OSV json\]](./CVE-2026-65905.osv.json)



_Last updated: 2026-08-25T21:51:52.441Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.30 through 7.0.109


### Description

<p>Authentication Bypass by Capture-replay vulnerability in Apache Tomcat's DIGEST authenticator. If, before windowSize requests have been made, a client makes a DIGEST 
authenticated request with a nonceCount on the upper boundary of the 
replay window then that request is replayable once only while the 
associated nonceCount remains within the replay window.</p><p>&nbsp;
<br>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected:&nbsp;from 8.5.0 through 8.5.100, from 7.0.30 through 7.0.109. Other unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/9v114xlpgbzrrbzz5vf9f6r2q4wnxwwj


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## HTTP/2 no-authority bypass of strict SNI validation - CVE-2026-32990 fix incomplete ## { #CVE-2026-65637 }

CVE-2026-65637 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65637) [\[CVE json\]](./CVE-2026-65637.cve.json) [\[OSV json\]](./CVE-2026-65637.osv.json)



_Last updated: 2026-08-25T21:50:07.962Z_

### Affected

* Apache Tomcat from 11.0.20 through 11.0.24
* Apache Tomcat from 10.1.53 through 10.1.57
* Apache Tomcat from 9.0.115 through 9.0.120


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat due to incomplete fix for CVE-2026-32990.</p><p>This issue affects Apache Tomcat: from 11.0.20 through 11.0.24, from 10.1.53 through 10.1.57, from 9.0.115 through 9.0.120.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58 or 9.0.121, which fix the issue.</p>

### References
* https://lists.apache.org/thread/djog953z1ohsyt25bdvhfzbmsy22vgcj


### Credits
* Parag Ambildhuke (https://github.com/paragxa) (finder)


## TOCTOU when setting specific permissions for Unix Domain Sockets ## { #CVE-2026-65183 }

CVE-2026-65183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65183) [\[CVE json\]](./CVE-2026-65183.cve.json)

_Last updated: 2026-08-25T21:47:14.963Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.42 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100 unaffected
* Apache Tomcat from 7.0.0 through 7.0.109 unaffected


### Description

<p>Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability in Apache Tomcat when creating unix domain sockets allows an unauthorised local user to access the unix domain socket.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.42 through 9.0.120.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58, 9.0.121, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/748o4st6d5dk6n3l7tgzo5yl68gg05c0


## Bypass longest prefix security constraint ## { #CVE-2026-65182 }

CVE-2026-65182 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65182) [\[CVE json\]](./CVE-2026-65182.cve.json)

_Last updated: 2026-08-25T21:45:47.425Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.24
* Apache Tomcat from 10.1.0-M1 through 10.1.57
* Apache Tomcat from 9.0.0.M1 through 9.0.120
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Improper Access Control, Incorrect Authorization vulnerability in Apache Tomcat leads to security constraint bypass if a constraint for a longer path is specified before a more restrictive constraint for a shorter sub-path.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.24, from 10.1.0-M1 through 10.1.57, from 9.0.0.M1 through 9.0.120, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.25, 10.1.58, 9.0.121, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/joosxvzc9b49ttj8lj0jw9mqt0ml767m


### Credits
* 4ra1n, pyn3rd and unam4 (finder)


## EncryptInterceptor requirements not clearly documented ## { #CVE-2026-59084 }

CVE-2026-59084 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59084) [\[CVE json\]](./CVE-2026-59084.cve.json) [\[OSV json\]](./CVE-2026-59084.osv.json)



_Last updated: 2026-07-14T08:24:29.946Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.23
* Apache Tomcat from 10.1.0-M1 through 10.1.56
* Apache Tomcat from 9.0.13 through 9.0.119
* Apache Tomcat from 8.5.38 through 8.5.100
* Apache Tomcat from 7.0.100 through 7.0.109


### Description

<p>Insufficient Technical Documentation vulnerability in Apache Tomcat since the requirements to securely configure the EncryptInterceptor were not clearly documented.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.23, from 10.1.0-M1 through 10.1.56, from 9.0.13 through 9.0.119, from 8.5.38 through 8.5.100, from 7.0.100 through 7.0.109.&nbsp;Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.24, 10.1.57 or 9.0.120 which fix the issue.</p>

### References
* https://lists.apache.org/thread/7w9746ootcxo0gvx26xjpw80l31f1qw7


### Credits
* NDIx (reporter)


## Incorrect URL decoding in RewriteValve may allow security control bypass ## { #CVE-2026-59083 }

CVE-2026-59083 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59083) [\[CVE json\]](./CVE-2026-59083.cve.json)

_Last updated: 2026-07-14T08:13:32.606Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.23
* Apache Tomcat from 10.1.0-M1 through 10.1.56
* Apache Tomcat from 9.0.0.M1 through 9.0.119
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat before 8.0.0 unaffected


### Description

<p>Improper Handling of URL Encoding (Hex Encoding) vulnerability in Apache Tomcat's rewrite valve allowed security constraint bypass for some configurations.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.23, from 10.1.0-M1 through 10.1.56, from 9.0.0.M1 through 9.0.119, from 8.5.0 through 8.5.100.&nbsp;Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.24, 10.1.57 or 9.0.120, which fix the issue.</p>

### References
* https://lists.apache.org/thread/3g63zos2gkjo5vgnrk8kxmosv47w6wbq


## Authentication bypass with JNDIRealm and GSSAPI authenticated bind ## { #CVE-2026-55957 }

CVE-2026-55957 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55957) [\[CVE json\]](./CVE-2026-55957.cve.json)

_Last updated: 2026-06-29T20:47:14.140Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.4
* Apache Tomcat from 10.1.0-M1 through 10.1.36
* Apache Tomcat from 9.0.0.M1 through 9.0.100
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Missing Critical Step in Authentication vulnerability in Apache Tomcat when the JNDIRealm was configured to authenticate binds using GSSAPI allowed attackers to authenticate without provided the correct password.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.4, from 10.1.0-M1 through 10.1.36, from 9.0.0.M1 through 9.0.100, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.5, 10.1.37 or 9.0.101, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/7fk339o5jvd4mcgsf0chbrn4o525ccjh


### Credits
* Ilan Toyter (finder)


## Security constraints for default servlet ignored method ## { #CVE-2026-55956 }

CVE-2026-55956 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55956) [\[CVE json\]](./CVE-2026-55956.cve.json)

_Last updated: 2026-06-29T20:46:06.844Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M1 through 10.1.55
* Apache Tomcat from 9.0.0.M1 through 9.0.118
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Improper Authorization vulnerability in Apache Tomcat leads to security constraints specified for the default servlet ignoring any method or method omission configured as part of the constraint.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M1 through 10.1.55, from 9.0.0.M1 through 9.0.118, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56 or 9.0.119, which fix the issue.</p>

### References
* https://lists.apache.org/thread/dcjdcnnnww9hhdm016hr0l7hpw1bzjfp


### Credits
* j0hndo (dohyun4466@gmail.com) (finder)


## EncryptInterceptor not protected against replay attacks ## { #CVE-2026-55955 }

CVE-2026-55955 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55955) [\[CVE json\]](./CVE-2026-55955.cve.json) [\[OSV json\]](./CVE-2026-55955.osv.json)



_Last updated: 2026-06-29T20:44:43.001Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M1 through 10.1.55
* Apache Tomcat from 9.0.13 through 9.0.118
* Apache Tomcat from 8.5.38 through 8.5.100
* Apache Tomcat from 7.0.100 through 7.0.109


### Description

<p>Improper Authentication vulnerability in Apache Tomcat allowed a replay attack against the EncryptionInterceptor in the cluster component.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M1 through 10.1.55, from 9.0.13 through 9.0.18, from 8.5.38 through 8.5.100, from 7.0.100 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56, 9.0.119, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/g4p5sf45p3f9r011pwqs9r54yd64s106


## Logged effective web.xml is incomplete ## { #CVE-2026-55276 }

CVE-2026-55276 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55276) [\[CVE json\]](./CVE-2026-55276.cve.json)

_Last updated: 2026-06-29T20:42:28.486Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M1 through 10.1.55
* Apache Tomcat from 9.0.0.M1 through 9.0.118
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat before 8.0.0 unaffected


### Description

<p>Always-Incorrect Control Flow Implementation vulnerability in Apache Tomcat meant that special roles and empty authorisation constraints were not included when the effective web.xml was logged.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M1 through 10.1.55, from 9.0.0.M1 through 9.0.118, from 8.5.0 through 8.5.100.&nbsp;Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56 or 9.0.119 which fixes the issue.</p>

### References
* https://lists.apache.org/thread/jy09xjlzn6r2qwvqoph8vcmf959yq68v


## Invalid CRL configuration doesn't trigger failure for FFM Connector ## { #CVE-2026-53434 }

CVE-2026-53434 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53434) [\[CVE json\]](./CVE-2026-53434.cve.json)

_Last updated: 2026-06-29T20:41:05.689Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M7 through 10.1.55
* Apache Tomcat from 9.0.83 through 9.0.118
* Apache Tomcat through 9.0.82 unaffected


### Description

<p>Detection of Error Condition Without Action vulnerability in Apache Tomcat when configuring CRLs for a FFM based connector.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M7 through 10.1.55, from 9.0.83 through 9.0.118.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56 or 9.0.119, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/x510lbq0sfrd1qyo7q3r1mpllgpdcosk


## Bad ornext processing in RewriteValve ## { #CVE-2026-53404 }

CVE-2026-53404 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53404) [\[CVE json\]](./CVE-2026-53404.cve.json)

_Last updated: 2026-06-29T20:39:47.505Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M1 through 10.1.55
* Apache Tomcat from 9.0.0.M1 through 9.0.118
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat before 8.0.0 unaffected


### Description

<p>Always-Incorrect Control Flow Implementation vulnerability in Apache Tomcat's rewrite valve meant that if the first condition in an OR chain matched, subsequent non-OR conditions were skipped.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M1 through 10.1.55, from 9.0.0.M1 through 9.0.118, from 8.5.0 through 8.5.100. Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56 or 9.0.119, which fix the issue.</p>

### References
* https://lists.apache.org/thread/rdhpghgfskrdmw9hqzjgjrtw538smpmz


## XSS in number guess example ## { #CVE-2026-50229 }

CVE-2026-50229 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50229) [\[CVE json\]](./CVE-2026-50229.cve.json)

_Last updated: 2026-06-29T20:37:28.560Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.22
* Apache Tomcat from 10.1.0-M1 through 10.1.55
* Apache Tomcat from 9.0.0.M1 through 9.0.118
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in the number guess example for Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.22, from 10.1.0-M1 through 10.1.55, from 9.0.0.M1 through 9.0.118, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Other versions that have reached end of support may also be affected.</p><p>Users are recommended to upgrade to version 11.0.23, 10.1.56 or 9.0.119, which fix the issue.</p>

### References
* https://lists.apache.org/thread/wlt2no8bw45zl1w8byop4zfqphldf5j0


### Credits
* Erichen, Institute of Computing Technology, Chinese Academy of Sciences (finder)
* Yashar Shahinzadeh (finder)
* Amirmohammad Safari (finder)


## Security constraints not correctly applied ## { #CVE-2026-43515 }

CVE-2026-43515 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43515) [\[CVE json\]](./CVE-2026-43515.cve.json)

_Last updated: 2026-06-04T09:57:52.473Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>Improper Authorization vulnerability when multiple method constraints define an HTTP method for the same extension in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.22, 10.1.55 or 9.0.118 which fix the issue.</p>

### References
* https://lists.apache.org/thread/746nxfxod0wsocxtmv8pb8nkgmwpc6bb


## AJP secret compared in non-constant time ## { #CVE-2026-43514 }

CVE-2026-43514 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43514) [\[CVE json\]](./CVE-2026-43514.cve.json)

_Last updated: 2026-05-12T15:32:17.251Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.00 unknown


### Description

<p>Observable Timing Discrepancy <span style="background-color: rgb(255, 255, 255);">vulnerability&nbsp;</span>when comparing AJP secret in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.<br>Older unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.22, 10.1.55 or 9.0.118 which fix the issue.</p>

### References
* https://lists.apache.org/thread/2k654v5cq123npfsd1b2kk1y30owqb1m


## LockOutRealm treats user names as case-sensitive ## { #CVE-2026-43513 }

CVE-2026-43513 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43513) [\[CVE json\]](./CVE-2026-43513.cve.json)

_Last updated: 2026-05-12T15:26:30.429Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.00 unknown


### Description

<p>Improper Handling of Case Sensitivity vulnerability in LockOutRealm in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.<br>Older unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.22, 10.1.55 or 9.0.118 which fix the issue.</p>

### References
* https://lists.apache.org/thread/ytjcgldshj73lcnd1sh95od5hrghwogp


## Digest authenticator will authenticate any unknown user ## { #CVE-2026-43512 }

CVE-2026-43512 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43512) [\[CVE json\]](./CVE-2026-43512.cve.json)

_Last updated: 2026-05-12T15:24:13.584Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown


### Description

<p>DEPRECATED: Authentication Bypass Issues vulnerability in digest authentication in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117, from 8.5.0 through 8.5.100, from before 7.0.0.<br>Older unsupported versions any also be affect</p><p>Users are recommended to upgrade to version 11.0.22, 10.1.55 or 9.0.118 which fix the issue.</p>

### References
* https://lists.apache.org/thread/7x09x7o12solvclslw3sz0288xc8wx73


## WebSocket authentication header exposure ## { #CVE-2026-42498 }

CVE-2026-42498 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42498) [\[CVE json\]](./CVE-2026-42498.cve.json) [\[OSV json\]](./CVE-2026-42498.osv.json)



_Last updated: 2026-05-12T15:18:02.449Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.2 through 9.0.117
* Apache Tomcat from 8.5.24 through 8.5.100
* Apache Tomcat from 7.0.83 through 7.0.109


### Description

<p>Exposure of HTTP Authentication Header to unexpected hosts during WebSocket authentication vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.2 through 9.0.117, from 8.5.24 through 8.5.100, from 7.0.83 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.22, 10.1.55 or 9.0.118, which fix the issue.</p>

### References
* https://lists.apache.org/thread/n61zwf75jrv09rz90j4jssncm244bwdb


### Credits
* lokerxx (finder)


## HTTP/2 request headers not validated ## { #CVE-2026-41293 }

CVE-2026-41293 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41293) [\[CVE json\]](./CVE-2026-41293.cve.json) [\[OSV json\]](./CVE-2026-41293.osv.json)



_Last updated: 2026-05-12T15:19:39.777Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 10.0.0-M1 through 10.0.27
* Apache Tomcat from 8.5.0 through 8.5.100


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117, from 10.0.0-M1 through 10.0.27.<br>Older, end of support versions may also be affected.</p><p>Users are recommended to upgrade to version [FIXED_VERSION], which fixes the issue.</p>

### References
* https://lists.apache.org/thread/qwg0q16z7xkb2qrr853wdll5531mvl1r


### Credits
* Dawit Jeong (@dawitngoliath) (finder)


## Unbounded read in WebDAV LOCK and PROPFIND handling ## { #CVE-2026-41284 }

CVE-2026-41284 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41284) [\[CVE json\]](./CVE-2026-41284.cve.json) [\[OSV json\]](./CVE-2026-41284.osv.json)



_Last updated: 2026-05-12T15:15:06.069Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.21
* Apache Tomcat from 10.1.0-M1 through 10.1.54
* Apache Tomcat from 9.0.0.M1 through 9.0.117
* Apache Tomcat from 10.0.0-M1 through 10.0.27
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 4.0 through 7.0.109


### Description

<p>Allocation of Resources Without Limits or Throttling vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.21, from 10.1.0-M1 through 10.1.54, from 9.0.0.M1 through 9.0.117.<br>Older, unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version [FIXED_VERSION], which fixes the issue.</p>

### References
* https://lists.apache.org/thread/2nvqjr7ovjmvx2vbhb7s61ycd5msc8qc


### Credits
* Dariusz Gońda (finder)


## OCSP checks sometimes soft-fail with FFM even when soft-fail is disabled ## { #CVE-2026-34500 }

CVE-2026-34500 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34500) [\[CVE json\]](./CVE-2026-34500.cve.json) [\[OSV json\]](./CVE-2026-34500.osv.json)



_Last updated: 2026-04-09T19:51:26.249Z_

### Affected

* Apache Tomcat from 11.0.0-M14 through 11.0.20
* Apache Tomcat from 10.1.22 through 10.1.53
* Apache Tomcat from 9.0.92 through 9.0.116


### Description

<p>CLIENT_CERT authentication does not fail as expected for some scenarios when soft fail is disabled and FFM is used in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M14 through 11.0.20, from 10.1.22 through 10.1.53, from 9.0.92 through 9.0.116.</p><p>Users are recommended to upgrade to version 11.0.21, 10.1.54 or 9.0.117, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/7rcl4zdxryc8hy3htyfyxkbqpxjtfdl2


### Credits
* Haruki Oyama (Waseda University) (finder)


## Cloud membership for clustering component exposed the Kubernetes bearer token ## { #CVE-2026-34487 }

CVE-2026-34487 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34487) [\[CVE json\]](./CVE-2026-34487.cve.json) [\[OSV json\]](./CVE-2026-34487.osv.json)



_Last updated: 2026-04-09T19:50:53.750Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.20
* Apache Tomcat from 10.1.0-M1 through 10.1.53
* Apache Tomcat from 9.0.13 through 9.0.116


### Description

<p>Insertion of Sensitive Information into Log File vulnerability in the cloud membership for clustering component of Apache Tomcat exposed the Kubernetes bearer token.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.20, from 10.1.0-M1 through 10.1.53, from 9.0.13 through 9.0.116.</p><p>Users are recommended to upgrade to version 11.0.21, 10.1.54 or 9.0.117, which fix the issue.</p>

### References
* https://lists.apache.org/thread/4xpkwolpkrj8v5xzp5nyovtlqp3y850h


### Credits
* Bartlomiej Dmitruk, striga.ai (finder)


## Fix for CVE-2026-29146 allowed bypass of EncryptInterceptor ## { #CVE-2026-34486 }

CVE-2026-34486 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34486) [\[CVE json\]](./CVE-2026-34486.cve.json) [\[OSV json\]](./CVE-2026-34486.osv.json)



_Last updated: 2026-04-09T19:50:23.342Z_

### Affected

* Apache Tomcat at 11.0.20
* Apache Tomcat at 10.1.53
* Apache Tomcat at 9.0.116


### Description

<p>Missing Encryption of Sensitive Data vulnerability in Apache Tomcat due to the&nbsp;fix for CVE-2026-29146 allowing the bypass of the EncryptInterceptor.</p><p>This issue affects Apache Tomcat: 11.0.20, 10.1.53, 9.0.116.</p><p>Users are recommended to upgrade to version 11.0.21, 10.1.54 or 9.0.117, which fix the issue.</p>

### References
* https://lists.apache.org/thread/9510k5p5zdvt9pkkgtyp85mvwxo2qrly


### Credits
* Bartlomiej Dmitruk at striga.ai (finder)


## Incomplete escaping of JSON access logs ## { #CVE-2026-34483 }

CVE-2026-34483 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34483) [\[CVE json\]](./CVE-2026-34483.cve.json)

_Last updated: 2026-04-09T19:49:51.643Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.20
* Apache Tomcat from 10.1.0-M1 through 10.1.53
* Apache Tomcat from 9.0.40 through 9.0.116
* Apache Tomcat from 8.5.84 through 8.5.100
* Apache Tomcat through 8.5.83 unaffected


### Description

<p>Improper Encoding or Escaping of Output vulnerability in the JsonAccessLogValve component of Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.20, from 10.1.0-M1 through 10.1.53, from 9.0.40 through 9.0.116.</p><p>Users are recommended to upgrade to version 11.0.21, 10.1.54 or 9.0.117 , which fix the issue.</p>

### References
* https://lists.apache.org/thread/j1w7304yonlr8vo1tkb5nfs7od1y228b


### Credits
* Bartlomiej Dmitruk, striga.ai (finder)


## Fix for CVE-2025-66614 is incomplete ## { #CVE-2026-32990 }

CVE-2026-32990 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-32990) [\[CVE json\]](./CVE-2026-32990.cve.json) [\[OSV json\]](./CVE-2026-32990.osv.json)



_Last updated: 2026-04-09T19:49:26.655Z_

### Affected

* Apache Tomcat from 11.0.15 through 11.0.19
* Apache Tomcat from 10.1.50 through 10.1.52
* Apache Tomcat from 9.0.113 through 9.0.115


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat due to an incomplete fix of CVE-2025-66614.</p><p>This issue affects Apache Tomcat: from 11.0.15 through 11.0.19, from 10.1.50 through 10.1.52, from 9.0.113 through 9.0.115.</p><p>Users are recommended to upgrade to version 11.0.20, 10.1.53 or 9.0.116, which fix the issue.</p>

### References
* https://lists.apache.org/thread/1nl9zqft0ksqlhlkd3j4obyjz1ghoyn7


### Credits
* zhengg (finder)


## EncryptInterceptor vulnerable to padding oracle attack by default ## { #CVE-2026-29146 }

CVE-2026-29146 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-29146) [\[CVE json\]](./CVE-2026-29146.cve.json) [\[OSV json\]](./CVE-2026-29146.osv.json)



_Last updated: 2026-04-09T19:48:55.475Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.18
* Apache Tomcat from 10.0.0-M1 through 10.1.52
* Apache Tomcat from 9.0.13 through 9.0.115
* Apache Tomcat from 8.5.38 through 8.5.100
* Apache Tomcat from 7.0.100 through 7.0.109


### Description

<p>Padding Oracle vulnerability in Apache Tomcat's EncryptInterceptor with default configuration.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.18, from 10.0.0-M1 through 10.1.52, from 9.0.13 through 9..115, from 8.5.38 through 8.5.100, from 7.0.100 through 7.0.109.</p><p>Users are recommended to upgrade to version 11.0.19, 10.1.53 and 9.0.116, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/lzt04z2pb3dc5tk85obn80xygw3z1p0w


### Credits
* Uri Katz and Avi Lumelsky (Oligo Security) (finder)


## OCSP checks sometimes soft-fail even when soft-fail is disabled ## { #CVE-2026-29145 }

CVE-2026-29145 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-29145) [\[CVE json\]](./CVE-2026-29145.cve.json)

_Last updated: 2026-04-09T19:48:12.636Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.18
* Apache Tomcat from 10.1.0-M7 through 10.1.52
* Apache Tomcat from 9.0.83 through 9.0.115
* Apache Tomcat through 8.5.100 unaffected
* Apache Tomcat Native from 1.1.23 through 1.1.34
* Apache Tomcat Native from 1.2.0 through 1.2.39
* Apache Tomcat Native from 1.3.0 through 1.3.6
* Apache Tomcat Native from 2.0.0 through 2.0.13


### Description

<p>CLIENT_CERT authentication does not fail as expected for some scenarios when soft fail is disabled vulnerability in Apache Tomcat, Apache Tomcat Native.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.18, from 10.1.0-M7 through 10.1.52, from 9.0.83 through 9.0.115; Apache Tomcat Native: from 1.1.23 through 1.1.34, from 1.2.0 through 1.2.39, from 1.3.0 through 1.3.6, from 2.0.0 through 2.0.13.</p><p>Users are recommended to upgrade to version Tomcat Native 1.3.7 or 2.0.14 and Tomcat 11.0.20, 10.1.53 and 9.0.116, which fix the issue.</p>

### References
* https://lists.apache.org/thread/yz5fxmhd2j43wgqykssdo7kltws57jfz


### Credits
* gregk4sec (https://github.com/gregk4sec) (finder)


## TLS cipher order is not preserved ## { #CVE-2026-29129 }

CVE-2026-29129 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-29129) [\[CVE json\]](./CVE-2026-29129.cve.json) [\[OSV json\]](./CVE-2026-29129.osv.json)



_Last updated: 2026-04-09T19:47:40.805Z_

### Affected

* Apache Tomcat from 11.0.16 through 11.0.18
* Apache Tomcat from 10.1.51 through 10.1.52
* Apache Tomcat from 9.0.114 through 9.0.115


### Description

<p>Configured cipher preference order not preserved vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.16 through 11.0.18, from 10.1.51 through 10.1.52, from 9.0.114 through 9.0.115.</p><p>Users are recommended to upgrade to version 11.0.20, 10.1.53 or 9.0.116, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r4h1t6f8xhxsxfm6c2z5cprolsosho3f


## Occasionally open redirect ## { #CVE-2026-25854 }

CVE-2026-25854 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25854) [\[CVE json\]](./CVE-2026-25854.cve.json)

_Last updated: 2026-04-09T19:47:07.298Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.18
* Apache Tomcat from 10.1.0-M1 through 10.1.52
* Apache Tomcat from 9.0.0.M23 through 9.0.115
* Apache Tomcat from 8.5.30 through 8.5.100
* Apache Tomcat through 7.0.109 unaffected


### Description

<p>Occasional URL redirection to untrusted Site ('Open Redirect') vulnerability in Apache Tomcat via the LoadBalancerDrainingValve.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.18, from 10.1.0-M1 through 10.1.52, from 9.0.0.M23 through 9.0.115, from 8.5.30 through 8.5.100.<br>Other, unsupported versions may also be affected</p><p>Users are recommended to upgrade to version 11.0.20, 10.1.53 or 9.0.116, which fix the issue.</p>

### References
* https://lists.apache.org/thread/ghct3b6o74bp2vm7q875s1zh0dqrz3h0


### Credits
* gregk4sec (https://github.com/gregk4sec) (finder)


## Request smuggling via invalid chunk extension ## { #CVE-2026-24880 }

CVE-2026-24880 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-24880) [\[CVE json\]](./CVE-2026-24880.cve.json)

_Last updated: 2026-04-09T19:46:23.955Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.18
* Apache Tomcat from 10.1.0-M1 through 10.1.52
* Apache Tomcat from 9.0.0.M1 through 9.0.115
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 7.0.0 through 7.0.109
* Apache Tomcat before 7.0.0 unknown
* Apache Tomcat from 8.0.0-RC1 through 8.0.53 unknown


### Description

<p>Inconsistent Interpretation of HTTP Requests ('HTTP Request/Response Smuggling') vulnerability in Apache Tomcat via invalid chunk extension.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.18, from 10.1.0-M1 through 10.1.52, from 9.0.0.M1 through 9.0.115, from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109.<br>Other, unsupported versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.20, 10.1.52 or 9.0.116, which fix the issue.</p>

### References
* https://lists.apache.org/thread/2c682qnlg2tv4o5knlggqbl9yc2gb5sn


### Credits
* Xclow3n (finder)


## OCSP revocation bypass ## { #CVE-2026-24734 }

CVE-2026-24734 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-24734) [\[CVE json\]](./CVE-2026-24734.cve.json)

_Last updated: 2026-02-17T18:53:09.659Z_

### Affected

* Apache Tomcat Native from 1.1.23 through 1.1.34
* Apache Tomcat Native from 1.2.0 through 1.2.39
* Apache Tomcat Native from 1.3.0 through 1.3.4
* Apache Tomcat Native from 2.0.0 through 2.0.11
* Apache Tomcat from 11.0.0-M1 through 11.0.17
* Apache Tomcat from 10.1.0-M7 through 10.1.51
* Apache Tomcat from 9.0.83 through 9.0.114
* Apache Tomcat through 8.5.100 unaffected


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat Native, Apache Tomcat.</p><p>When using an OCSP responder, Tomcat Native (and Tomcat's FFM port of the Tomcat Native code) did not complete verification or freshness checks on the OCSP response which could allow certificate revocation to be bypassed.</p><p>This issue affects Apache Tomcat Native:&nbsp; from 1.3.0 through 1.3.4, from 2.0.0 through 2.0.11; Apache Tomcat: from 11.0.0-M1 through 11.0.17, from 10.1.0-M7 through 10.1.51, from 9.0.83 through 9.0.114.<br></p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: <span style="background-color: rgb(255, 255, 255);">from 1.1.23 through 1.1.34, from 1.2.0 through 1.2.39.&nbsp;Older EOL versions are not affected.</span></p><p>Apache Tomcat Native users are recommended to upgrade to versions 1.3.5 or later or 2.0.12 or later, which fix the issue.</p>Apache Tomcat users are recommended to upgrade to versions 11.0.18 or later, 10.1.52 or later or 9.0.115 or later which fix the issue.<br>

### References
* https://lists.apache.org/thread/292dlmx3fz1888v6v16221kpozq56gml


### Credits
* Joshua Rogers (@MegaManSec) (finder)


## Security constraint bypass with HTTP/0.9 ## { #CVE-2026-24733 }

CVE-2026-24733 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-24733) [\[CVE json\]](./CVE-2026-24733.cve.json) [\[OSV json\]](./CVE-2026-24733.osv.json)



_Last updated: 2026-02-17T18:50:40.418Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.14
* Apache Tomcat from 10.1.0-M1 through 10.1.49
* Apache Tomcat from 9.0.0.M1 through 9.0.112
* Apache Tomcat through 8.5.100


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat.<br></p><p>Tomcat did not limit HTTP/0.9 requests to the GET method. If a security 
constraint was configured to allow HEAD requests to a URI but deny GET 
requests, the user could bypass that constraint on GET requests by 
sending a (specification invalid) HEAD request using HTTP/0.9.<br></p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.14, from 10.1.0-M1 through 10.1.49, from 9.0.0.M1 through 9.0.112.<br></p><p>Older, EOL versions are also affected.</p><p>Users are recommended to upgrade to version 11.0.15 or later, 10.1.50 or later or 9.0.113 or later, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/6xk3t65qpn1myp618krtfotbjn1qt90f


## Client certificate verification bypass due to virtual host mapping ## { #CVE-2025-66614 }

CVE-2025-66614 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-66614) [\[CVE json\]](./CVE-2025-66614.cve.json)

_Last updated: 2026-03-24T09:46:30.194Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.14
* Apache Tomcat from 10.1.0-M1 through 10.1.49
* Apache Tomcat from 9.0.0-M1 through 9.0.112
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat before 8.5.0 unaffected


### Description

<p>Improper Input Validation vulnerability.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.14, from 10.1.0-M1 through 10.1.49, from 9.0.0-M1 through 9.0.112.</p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100. Older EOL versions are not affected.<br><p>Tomcat did not validate that the host name provided via the SNI 
extension was the same as the host name provided in the HTTP host header 
field. If Tomcat was configured with more than one virtual host and the 
TLS configuration for one of those hosts did not require client 
certificate authentication but another one did, it was possible for a 
client to bypass the client certificate authentication by sending 
different host names in the SNI extension and the HTTP host header field.
<br>
<br>The vulnerability only applies if client certificate authentication is 
only enforced at the Connector. It does not apply if client certificate 
authentication is enforced at the web application.<br></p><p>Users are recommended to upgrade to version 11.0.15 or later, 10.1.50 or later or 9.0.113 or later, which fix the issue.</p>

### References
* https://lists.apache.org/thread/vw6lxtlh2qbqwpb61wd3sv1flm2nttw7


### Credits
* Sven Hebrok, Willi Hensch, Felix Cramer, Tim Leonhard Storm, Maximilian Radoy, and Juraj Somorovsky from Paderborn University (finder)


## Delayed cleaning of multi-part upload temporary files may lead to DoS ## { #CVE-2025-61795 }

CVE-2025-61795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-61795) [\[CVE json\]](./CVE-2025-61795.cve.json)

_Last updated: 2025-10-29T11:37:37.868Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.11
* Apache Tomcat from 10.1.0-M1 through 10.1.46
* Apache Tomcat from 9.0.0.M1 through 9.0.109
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Resource Shutdown or Release vulnerability in Apache Tomcat.</p><div><p>If an error occurred (including exceeding limits) during the processing of a multipart upload, temporary copies of the uploaded parts written to disc were not cleaned up immediately but left for the garbage collection process to delete. Depending on JVM settings, application memory usage and application load, it was possible that space for the temporary copies of uploaded parts would be filled faster than GC cleared it, leading to a DoS.</p></div><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.11, from 10.1.0-M1 through 10.1.46, from 9.0.0.M1 through 9.0.109.</p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions may also be affected.<br><p>Users are recommended to upgrade to version 11.0.12 or later, 10.1.47 or later or 9.0.110 or later which fixes the issue.</p>

### References
* https://lists.apache.org/thread/wm9mx8brmx9g4zpywm06ryrtvd3160pp


### Credits
* sw0rd1ight (https://github.com/sw0rd1ight) (finder)


## console manipulation via escape sequences in log messages ## { #CVE-2025-55754 }

CVE-2025-55754 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-55754) [\[CVE json\]](./CVE-2025-55754.cve.json)

_Last updated: 2025-10-29T11:38:22.595Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.10
* Apache Tomcat from 10.1.0-M1 through 10.1.44
* Apache Tomcat from 9.0.40 through 9.0.108
* Apache Tomcat from 8.5.60 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Neutralization of Escape, Meta, or Control Sequences vulnerability in Apache Tomcat.</p><div><p>Tomcat did not escape ANSI escape sequences in log messages. If Tomcat was running in a console on a Windows operating system, and the console supported ANSI escape sequences, it was possible for an attacker to use a specially crafted URL to inject ANSI escape sequences to manipulate the console and the clipboard and attempt to trick an administrator into running an attacker controlled command. While no attack vector was found, it may have been possible to mount this attack on other operating systems.</p></div><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.10, from 10.1.0-M1 through 10.1.44, from 9.0.40 through 9.0.108.</p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.60 though 8.5.100. Other, older, EOL versions may also be affected.<br><p>Users are recommended to upgrade to version 11.0.11 or later, 10.1.45 or later or 9.0.109 or later, which fix the issue.</p>

### References
* https://lists.apache.org/thread/j7w54hqbkfcn0xb9xy0wnx8w5nymcbqd


### Credits
* Elysee Franchuk of MOBIA Technology Innovations (finder)


## Directory traversal via rewrite with possible RCE if PUT is enabled ## { #CVE-2025-55752 }

CVE-2025-55752 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-55752) [\[CVE json\]](./CVE-2025-55752.cve.json)

_Last updated: 2025-10-29T11:38:53.688Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.10
* Apache Tomcat from 10.1.0-M1 through 10.1.44
* Apache Tomcat from 9.0.0.M11 through 9.0.108
* Apache Tomcat from 8.5.6 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Relative Path Traversal vulnerability in Apache Tomcat.</p><div><p>The fix for bug 60013 introduced a regression where the       rewritten URL was normalized before it was decoded. This introduced the       possibility that, for rewrite rules that rewrite query parameters to the       URL, an attacker could manipulate the request URI to bypass security       constraints including the protection for /WEB-INF/ and /META-INF/. If PUT requests were also enabled then malicious files could be uploaded leading to remote code execution. PUT requests are normally limited to trusted users and it is considered unlikely that PUT requests would be enabled in conjunction with a rewrite that manipulated the URI.</p></div><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.10, from 10.1.0-M1 through 10.1.44, from 9.0.0.M11 through 9.0.108.</p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.6 though 8.5.100. Other, older, EOL versions may also be affected.<br><p>Users are recommended to upgrade to version 11.0.11 or later, 10.1.45 or later or 9.0.109 or later, which fix the issue.</p>

### References
* https://lists.apache.org/thread/n05kjcwyj1s45ovs8ll1qrrojhfb1tog


### Credits
* Chumy Tsai (github.com/Jimmy01240397) @ CyCraft Technology Intern (finder)


## session fixation via rewrite valve ## { #CVE-2025-55668 }

CVE-2025-55668 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-55668) [\[CVE json\]](./CVE-2025-55668.cve.json)

_Last updated: 2025-10-29T11:39:27.849Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.7
* Apache Tomcat from 10.1.0-M1 through 10.1.41
* Apache Tomcat from 9.0.0.M1 through 9.0.105
* Apache Tomcat from 8 before 9.0.0.M1 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Session Fixation vulnerability in Apache Tomcat via rewrite valve.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.7, from 10.1.0-M1 through 10.1.41, from 9.0.0.M1 through 9.0.105.<br>Older, EOL versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.8, 10.1.42 or 9.0.106, which fix the issue.</p>

### References
* https://lists.apache.org/thread/v6bknr96rl7l1qxkl1c03v0qdvbbqs47


### Credits
* Greg K (https://github.com/gregk4sec) (finder)


## DoS via excessive h2 streams at connection start ## { #CVE-2025-53506 }

CVE-2025-53506 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-53506) [\[CVE json\]](./CVE-2025-53506.cve.json)

_Last updated: 2025-10-29T11:40:57.934Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.8
* Apache Tomcat from 10.1.0-M1 through 10.1.42
* Apache Tomcat from 9.0.0.M1 through 9.0.106
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Tomcat if an HTTP/2 client did not acknowledge the initial settings frame that reduces the maximum permitted concurrent streams.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.8, from 10.1.0-M1 through 10.1.42, from 9.0.0.M1 through 9.0.106.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100.&nbsp;Other EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.9, 10.1.43 or 9.0.107, which fix the issue.</p>

### References
* https://lists.apache.org/thread/p09775q0rd185m6zz98krg0fp45j8kr0


### Credits
* Kanatoko (finder)


## DoS via integer overflow in multipart file upload ## { #CVE-2025-52520 }

CVE-2025-52520 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-52520) [\[CVE json\]](./CVE-2025-52520.cve.json)

_Last updated: 2025-10-29T11:41:28.130Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.8
* Apache Tomcat from 10.1.0-M1 through 10.1.42
* Apache Tomcat from 9.0.0.M1 through 9.0.106
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 6 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>For some unlikely configurations of multipart upload, an Integer Overflow vulnerability in Apache Tomcat could lead to a DoS via bypassing of size limits.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.8, from 10.1.0-M1 through 10.1.42, from 9.0.0.M1 through 9.0.106.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.9, 10.1.43 or 9.0.107, which fix the issue.</p>

### References
* https://lists.apache.org/thread/trqq01bbxw6c92zx69kx2mw2qgmfy0o5


### Credits
* Saravana Kumar (finder)


## APR/Native Connector crash leading to DoS ## { #CVE-2025-52434 }

CVE-2025-52434 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-52434) [\[CVE json\]](./CVE-2025-52434.cve.json)

_Last updated: 2025-10-29T11:42:49.909Z_

### Affected

* Apache Tomcat from 9.0.0.M1 through 9.0.106
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 5 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Concurrent Execution using Shared Resource with Improper Synchronization ('Race Condition') vulnerability in Apache Tomcat when using the APR/Native connector. This was particularly noticeable with client initiated closes of HTTP/2 connections.</p><p>This issue affects Apache Tomcat: from 9.0.0.M1 through 9.0.106.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 9.0.107, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/gxgh65004f25y8519coth6w7vchww030


### Credits
* Nacl (finder)
* 12SqweR (finder)
* WHOAMI (finder)
* yyzmoon (finder)


## Security constraint bypass for pre/post-resources ## { #CVE-2025-49125 }

CVE-2025-49125 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-49125) [\[CVE json\]](./CVE-2025-49125.cve.json)

_Last updated: 2025-10-29T11:43:27.486Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.7
* Apache Tomcat from 10.1.0-M1 through 10.1.41
* Apache Tomcat from 9.0.0.M1 through 9.0.105
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 8.0.0.RC1 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Authentication Bypass Using an Alternate Path or Channel vulnerability in Apache Tomcat.&nbsp; When using PreResources or PostResources mounted other than at the root of the web application, it was possible to access those resources via an unexpected path. That path was likely not to be protected by the same security constraints as the expected path, allowing those security constraints to be bypassed.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.7, from 10.1.0-M1 through 10.1.41, from 9.0.0.M1 through 9.0.105.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.8, 10.1.42 or 9.0.106, which fix the issue.</p>

### References
* https://lists.apache.org/thread/m66cytbfrty9k7dc4cg6tl1czhsnbywk


### Credits
* Greg K (https://github.com/gregk4sec) (finder)


## exe side-loading via icalcs.exe in Tomcat installer for Windows ## { #CVE-2025-49124 }

CVE-2025-49124 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-49124) [\[CVE json\]](./CVE-2025-49124.cve.json)

_Last updated: 2025-10-29T11:44:21.737Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.7
* Apache Tomcat from 10.1.0 through 10.1.41
* Apache Tomcat from 9.0.23 through 9.0.105
* Apache Tomcat from 8.5.44 through 8.5.100
* Apache Tomcat from 7.0.95 through 7.0.109
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Untrusted Search Path vulnerability in Apache Tomcat installer for Windows. During installation, the Tomcat installer for Windows used icacls.exe without specifying a full path.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.7, from 10.1.0 through 10.1.41, from 9.0.23 through 9.0.105.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 through 8.5.100 and 7.0.95 through 7.0.109.&nbsp;Other EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.8, 10.1.42 or 9.0.106, which fix the issue.</p>

### References
* https://lists.apache.org/thread/lnow7tt2j6hb9kcpkggx32ht6o90vqzv


### Credits
* T. Doğa Gelişli https://linkedin.com/in/tdogagelisli/ (finder)


## h2 DoS - Made You Reset ## { #CVE-2025-48989 }

CVE-2025-48989 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-48989) [\[CVE json\]](./CVE-2025-48989.cve.json)

_Last updated: 2025-10-29T11:45:00.142Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.9
* Apache Tomcat from 10.1.0-M1 through 10.1.43
* Apache Tomcat from 9.0.0.M1 through 9.0.107
* Apache Tomcat from 8.5.0 through 8.5.100 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Resource Shutdown or Release vulnerability in Apache Tomcat made Tomcat vulnerable to the made you reset attack.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.9, from 10.1.0-M1 through 10.1.43 and from 9.0.0.M1 through 9.0.107. Older, EOL versions may also be affected.</p><p>Users are recommended to upgrade to one of versions 11.0.10, 10.1.44 or 9.0.108 which fix the issue.</p>

### References
* https://lists.apache.org/thread/9ydfg0xr0tchmglcprhxgwhj0hfwxlyf


### Credits
* Gal Bar Nahum, Anat Bremler-Barr, and Yaniv Harel of Tel Aviv University (finder)


## FileUpload large number of parts with headers DoS ## { #CVE-2025-48988 }

CVE-2025-48988 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-48988) [\[CVE json\]](./CVE-2025-48988.cve.json)

_Last updated: 2025-10-29T11:45:34.776Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.7
* Apache Tomcat from 10.1.0-M1 through 10.1.41
* Apache Tomcat from 9.0.0.M1 through 9.0.105
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 6 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Allocation of Resources Without Limits or Throttling vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.7, from 10.1.0-M1 through 10.1.41, from 9.0.0.M1 through 9.0.105.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.8, 10.1.42 or 9.0.106, which fix the issue.</p>

### References
* https://lists.apache.org/thread/nzkqsok8t42qofgqfmck536mtyzygp18


### Credits
* TERASOLUNA Framework Security Team of NTT DATA Group Corporation (finder)


## Security constraint bypass for CGI scripts ## { #CVE-2025-46701 }

CVE-2025-46701 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-46701) [\[CVE json\]](./CVE-2025-46701.cve.json)

_Last updated: 2025-10-29T11:46:00.351Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.6
* Apache Tomcat from 10.1.0-M1 through 10.1.40
* Apache Tomcat from 9.0.0.M1 through 9.0.104
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Handling of Case Sensitivity vulnerability in Apache Tomcat's GCI servlet allows security constraint bypass of security constraints that apply to the pathInfo component of a URI mapped to the CGI servlet.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.6, from 10.1.0-M1 through 10.1.40, from 9.0.0.M1 through 9.0.104.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.7, 10.1.41 or 9.0.105, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/xhqqk9w5q45srcdqhogdk04lhdscv30j


### Credits
* Greg K (https://github.com/gregk4sec) (finder)


## Bypass of rules in Rewrite Valve ## { #CVE-2025-31651 }

CVE-2025-31651 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-31651) [\[CVE json\]](./CVE-2025-31651.cve.json)

_Last updated: 2025-10-29T11:46:25.018Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.5
* Apache Tomcat from 10.1.0-M1 through 10.1.39
* Apache Tomcat from 9.0.0.M1 through 9.0.102
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 8.0.0.RC1 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Neutralization of Escape, Meta, or Control Sequences vulnerability in Apache Tomcat.&nbsp;For a subset of unlikely rewrite rule configurations, it was possible 
for a specially crafted request to bypass some rewrite rules. If those 
rewrite rules effectively enforced security constraints, those 
constraints could be bypassed.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.5, from 10.1.0-M1 through 10.1.39, from 9.0.0.M1 through 9.0.102.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version [FIXED_VERSION], which fixes the issue.</p>

### References
* https://lists.apache.org/list.html?announce@tomcat.apache.org


### Credits
* COSCO Shipping Lines DIC (finder)


## DoS via malformed HTTP/2 PRIORITY_UPDATE frame ## { #CVE-2025-31650 }

CVE-2025-31650 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-31650) [\[CVE json\]](./CVE-2025-31650.cve.json) [\[OSV json\]](./CVE-2025-31650.osv.json)



_Last updated: 2025-08-08T11:42:59.031Z_

### Affected

* Apache Tomcat from 9.0.76 through 9.0.102
* Apache Tomcat from 10.1.10 through 10.1.39
* Apache Tomcat from 11.0.0-M2 through 11.0.5
* Apache Tomcat from 8.5.90 through 8.5.100


### Description

<p>Improper Input Validation vulnerability in Apache Tomcat. Incorrect error handling for some invalid HTTP priority headers resulted in incomplete clean-up of the failed request which created a memory leak. A large number of such requests could trigger an OutOfMemoryException resulting in a denial of service.</p><p>This issue affects Apache Tomcat: from 9.0.76 through 9.0.102, from 10.1.10 through 10.1.39, from 11.0.0-M2 through 11.0.5.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.90 though 8.5.100.<br></p><p>Users are recommended to upgrade to version 9.0.104, 10.1.40 or 11.0.6 which fix the issue.</p>

### References
* https://lists.apache.org/thread/j6zzk0y3yym9pzfzkq5vcyxzz0yzh826


## Potential RCE and/or information disclosure and/or information corruption with partial PUT ## { #CVE-2025-24813 }

CVE-2025-24813 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-24813) [\[CVE json\]](./CVE-2025-24813.cve.json)

_Last updated: 2025-10-29T11:49:42.250Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.2
* Apache Tomcat from 10.1.0-M1 through 10.1.34
* Apache Tomcat from 9.0.0.M1 through 9.0.98
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Path Equivalence: 'file.Name' (Internal Dot) leading to&nbsp;<span style="background-color: var(--wht);">Remote Code Execution and/or Information disclosure&nbsp;</span><span style="background-color: var(--wht);">and/or malicious content added to uploaded files via write enabled&nbsp;</span><span style="background-color: var(--wht);">Default Servlet</span>&nbsp;in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.2, from 10.1.0-M1 through 10.1.34, from 9.0.0.M1 through 9.0.98.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><div><p>If all of the following were true, a malicious user was able to view       security sensitive files and/or inject content into those files:<br>-&nbsp;<span style="background-color: var(--wht);">writes enabled for the default servlet (disabled by default)<br></span><span style="background-color: var(--wht);">- support for partial PUT (enabled by default)<br></span><span style="background-color: var(--wht);">- a target URL for security sensitive uploads that was a sub-directory of&nbsp;</span><span style="background-color: var(--wht);">a target URL for public uploads<br>-&nbsp;</span><span style="background-color: var(--wht);">attacker knowledge of the names of security sensitive files being&nbsp;</span><span style="background-color: var(--wht);">uploaded<br>-&nbsp;</span><span style="background-color: var(--wht);">the security sensitive files also being uploaded via partial PUT</span></p><p><span style="background-color: var(--wht);">If all of the following were true, a malicious user was able to</span>       perform remote code execution:<br><span style="background-color: var(--wht);">- writes enabled for the default servlet (disabled by default)<br>-&nbsp;</span><span style="background-color: var(--wht);">support for partial PUT (enabled by default)<br>-&nbsp;</span><span style="background-color: var(--wht);">application was using Tomcat's file based session persistence with the&nbsp;</span><span style="background-color: var(--wht);">default storage location<br>-&nbsp;</span><span style="background-color: var(--wht);">application included a library that may be leveraged in a&nbsp;</span><span style="background-color: var(--wht);">deserialization attack</span></p><p><span style="background-color: var(--wht);">Users are recommended to upgrade to version 11.0.3, 10.1.35 or 9.0.99, which fixes the issue.</span></p></div>

### References
* https://lists.apache.org/thread/j5fkjv2k477os90nczf2v9l61fb0kkgq


### Credits
* COSCO Shipping Lines DIC (finder)
* sw0rd1ight (https://github.com/sw0rd1ight) (finder)


## RCE due to TOCTOU issue in JSP compilation - CVE-2024-50379 mitigation was incomplete ## { #CVE-2024-56337 }

CVE-2024-56337 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56337) [\[CVE json\]](./CVE-2024-56337.cve.json)

_Last updated: 2025-10-29T11:52:34.749Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.1
* Apache Tomcat from 10.1.0-M1 through 10.1.33
* Apache Tomcat from 9.0.0.M1 through 9.0.97
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.1, from 10.1.0-M1 through 10.1.33, from 9.0.0.M1 through 9.0.97.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>The mitigation for CVE-2024-50379 was incomplete.</p><p>Users running Tomcat on a case insensitive file system with the default servlet write enabled (readonly initialisation 
parameter set to the non-default value of false) may need additional configuration to fully mitigate CVE-2024-50379 depending on which version of Java they are using with Tomcat:<br>- running on Java 8 or Java 11: the system property&nbsp;sun.io.useCanonCaches must be explicitly set to false (it defaults to true)<br>- running on Java 17: the&nbsp;system property sun.io.useCanonCaches, if set, must be set to false&nbsp;(it defaults to false)<br>- running on Java 21 onwards: no further configuration is required&nbsp;(the system property and the problematic cache have been removed)</p><p><span style="background-color: var(--wht);">Tomcat 11.0.3, 10.1.35 and 9.0.99 onwards will include checks that&nbsp;sun.io.useCanonCaches is set appropriately before allowing the default servlet to be write enabled on a case insensitive file system. Tomcat will also set&nbsp;sun.io.useCanonCaches to false by default where it can.</span></p>

### References
* https://www.cve.org/CVERecord?id=CVE-2024-50379
* https://lists.apache.org/thread/b2b9qrgjrz1kvo4ym8y2wkfdvwoq6qbp


### Credits
* This vulnerability was first reported by Nacl, WHOAMI, Yemoli and Ruozhi. (finder)
* This vulnerability was independently reported with a very helpful PoC by dawu@knownsec 404 team and Sunflower@knownsec 404 team (finder)


## DoS in examples web application ## { #CVE-2024-54677 }

CVE-2024-54677 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-54677) [\[CVE json\]](./CVE-2024-54677.cve.json)

_Last updated: 2025-10-29T11:50:12.395Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.1
* Apache Tomcat from 10.1.0-M1 through 10.1.33
* Apache Tomcat from 9.0.0.M1 through 9.0.97
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Uncontrolled Resource Consumption vulnerability in the examples web application provided with Apache Tomcat leads to denial of service.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.1, from 10.1.0-M1 through 10.1.33, from 9.0.0.M1 through 9.9.97.<br>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions 
may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.2, 10.1.34 or 9.0.98, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/tdtbbxpg5trdwc2wnopcth9ccvdftq2n


## Incorrect JSP tag recycling leads to XSS ## { #CVE-2024-52318 }

CVE-2024-52318 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-52318) [\[CVE json\]](./CVE-2024-52318.cve.json) [\[OSV json\]](./CVE-2024-52318.osv.json)



_Last updated: 2024-11-18T12:21:44.105Z_

### Affected

* Apache Tomcat at 11.0.0
* Apache Tomcat at 10.1.31
* Apache Tomcat at 9.0.96


### Description

<p>Incorrect object recycling and reuse vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: 11.0.0, 10.1.31, 9.0.96.</p><p>Users are recommended to upgrade to version 11.0.1, 10.1.32 or 9.0.97, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/co243cw1nlh6p521c5265cm839wkqdp9


## Request/response mix-up with HTTP/2 ## { #CVE-2024-52317 }

CVE-2024-52317 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-52317) [\[CVE json\]](./CVE-2024-52317.cve.json) [\[OSV json\]](./CVE-2024-52317.osv.json)



_Last updated: 2024-11-18T11:37:01.194Z_

### Affected

* Apache Tomcat from 11.0.0-M23 through 11.0.0-M26
* Apache Tomcat from 10.1.27 through 10.1.30
* Apache Tomcat from 9.0.92 through 9.0.95


### Description

<p>Incorrect object re-cycling and re-use vulnerability in Apache Tomcat.&nbsp;Incorrect recycling of the request and response used by HTTP/2 requests 
could lead to request and/or response mix-up between users.</p><p>This issue affects Apache Tomcat: from 11.0.0-M23 through 11.0.0-M26, from 10.1.27 through 10.1.30, from 9.0.92 through 9.0.95.</p><p>Users are recommended to upgrade to version 11.0.0, 10.1.31 or 9.0.96, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/ty376mrxy1mmxtw3ogo53nc9l3co3dfs


## Authentication bypass when using Jakarta Authentication API ## { #CVE-2024-52316 }

CVE-2024-52316 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-52316) [\[CVE json\]](./CVE-2024-52316.cve.json)

_Last updated: 2025-10-29T11:51:21.348Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M26
* Apache Tomcat from 10.1.0-M1 through 10.1.30
* Apache Tomcat from 9.0.0-M1 through 9.0.95
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Unchecked Error Condition vulnerability in Apache Tomcat. If Tomcat is configured to use a custom Jakarta Authentication (formerly JASPIC)&nbsp;ServerAuthContext component which may throw an exception during the authentication process without explicitly setting an HTTP status to indicate failure, the authentication may not fail, allowing the user to bypass the authentication process. There are no known Jakarta&nbsp;Authentication components that behave in this way.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M26, from 10.1.0-M1 through 10.1.30, from 9.0.0-M1 through 9.0.95.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100.&nbsp;Other EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.0, 10.1.31 or 9.0.96, which fix the issue.</p>

### References
* https://lists.apache.org/thread/lopzlqh91jj9n334g02om08sbysdb928


## RCE due to TOCTOU issue in JSP compilation ## { #CVE-2024-50379 }

CVE-2024-50379 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-50379) [\[CVE json\]](./CVE-2024-50379.cve.json)

_Last updated: 2025-10-29T11:51:38.009Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.1
* Apache Tomcat from 10.1.0-M1 through 10.1.33
* Apache Tomcat from 9.0.0.M1 through 9.0.97
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability during JSP compilation in Apache Tomcat permits an RCE on case insensitive file systems when the default servlet is enabled for write (non-default configuration).</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.1, from 10.1.0-M1 through 10.1.33, from 9.0.0.M1 through 9.0.97.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100. Other, older, EOL versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.2, 10.1.34 or 9.0.98, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/y6lj6q1xnp822g6ro70tn19sgtjmr80r


### Credits
* Nacl, WHOAMI, Yemoli and Ruozhi (finder)


## mod_jk: local users can view and modify configuration ## { #CVE-2024-46544 }

CVE-2024-46544 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-46544) [\[CVE json\]](./CVE-2024-46544.cve.json) [\[OSV json\]](./CVE-2024-46544.osv.json)



_Last updated: 2024-09-23T10:51:17.287Z_

### Affected

* Apache Tomcat Connectors from 1.2.9-beta through 1.2.49


### Description

<p>Incorrect Default Permissions vulnerability in Apache Tomcat Connectors allows local users to view and modify shared memory containing mod_jk configuration which may lead to information disclosure and/or denial of service.</p><p>This issue affects Apache Tomcat Connectors: from 1.2.9-beta through 1.2.49. Only mod_jk on Unix like systems is affected. Neither the ISAPI redirector nor mod_jk on Windows is affected.<br></p><p>Users are recommended to upgrade to version 1.2.50, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/q1gp7cc38hs1r8gj8gfnopwznd5fpr4d


## Denial of Service ## { #CVE-2024-38286 }

CVE-2024-38286 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-38286) [\[CVE json\]](./CVE-2024-38286.cve.json)

_Last updated: 2025-10-29T11:54:52.747Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M20
* Apache Tomcat from 10.1.0-M1 through 10.1.24
* Apache Tomcat from 9.0.13 through 9.0.89
* Apache Tomcat from 8.5.35 through 8.5.100
* Apache Tomcat from 7.0.92 through 7.0.109
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Allocation of Resources Without Limits or Throttling vulnerability in Apache Tomcat.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M20, from 10.1.0-M1 through 10.1.24, from 9.0.13 through 9.0.89.<br></p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.35 through 8.5.100 and 7.0.92 through 7.0.109.&nbsp;Other EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.0-M21, 10.1.25, or 9.0.90, which fixes the issue.</p><p></p><div>Apache Tomcat, under certain configurations on any platform, allows an attacker to cause an OutOfMemoryError by abusing the TLS handshake process.<br></div><br><p></p>

### References
* https://lists.apache.org/thread/wms60cvbsz3fpbz9psxtfx8r41jl6d4s


### Credits
* Ozaki, North Grid Corporation (reporter)


## HTTP/2 excess header handling DoS ## { #CVE-2024-34750 }

CVE-2024-34750 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-34750) [\[CVE json\]](./CVE-2024-34750.cve.json)

_Last updated: 2025-10-29T11:55:37.796Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M20
* Apache Tomcat from 10.1.0-M1 through 10.1.24
* Apache Tomcat from 9.0.0-M1 through 9.0.89
* Apache Tomcat from 8.5.0 through 8.5.100
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<p>Improper Handling of Exceptional Conditions, Uncontrolled Resource Consumption vulnerability in Apache Tomcat. When processing an HTTP/2 stream, Tomcat did not handle some cases of excessive HTTP headers correctly. This led to a miscounting of active HTTP/2 streams which in turn led to the use of an incorrect infinite timeout which allowed connections to remain open which should have been closed.</p><p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M20, from 10.1.0-M1 through 10.1.24, from 9.0.0-M1 through 9.0.89.</p><p>The following versions were EOL at the time the CVE was created but are 
known to be affected: 8.5.0 though 8.5.100.&nbsp;Other EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.0-M21, 10.1.25 or 9.0.90, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/4kqf0bc9gxymjc2x7v3p7dvplnl77y8l


### Credits
* devme4f from VNPT-VCI (finder)


## HTTP/2 header handling DoS ## { #CVE-2024-24549 }

CVE-2024-24549 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-24549) [\[CVE json\]](./CVE-2024-24549.cve.json)

_Last updated: 2025-10-29T11:56:21.050Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M16
* Apache Tomcat from 10.1.0-M1 through 10.1.18
* Apache Tomcat from 9.0.0-M1 through 9.0.85
* Apache Tomcat from 8.5.0 through 8.5.98
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Denial of Service due to improper input validation vulnerability for HTTP/2 requests in Apache Tomcat. When processing an HTTP/2 request, if the request exceeded any of the configured limits for headers, the associated HTTP/2 stream was not reset until after all of the headers had been processed.<p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M16, from 10.1.0-M1 through 10.1.18, from 9.0.0-M1 through 9.0.85, from 8.5.0 through 8.5.98.&nbsp;Other, older, EOL versions may also be affected.</p><p>Users are recommended to upgrade to version 11.0.0-M17, 10.1.19, 9.0.86 or 8.5.99 which fix the issue.</p>

### References
* https://lists.apache.org/thread/4c50rmomhbbsdgfjsgwlb51xdwfjdcvg


### Credits
* Bartek Nowotarski (finder)


## WebSocket DoS with incomplete closing handshake ## { #CVE-2024-23672 }

CVE-2024-23672 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-23672) [\[CVE json\]](./CVE-2024-23672.cve.json)

_Last updated: 2025-10-29T11:57:07.493Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M16
* Apache Tomcat from 10.1.0-M1 through 10.1.18
* Apache Tomcat from 9.0.0-M1 through 9.0.85
* Apache Tomcat from 8.5.0 through 8.5.98
* Apache Tomcat from 7 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Denial of Service via incomplete cleanup vulnerability in Apache Tomcat. It was possible for WebSocket clients to keep WebSocket connections open leading to increased resource consumption.<p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M16, from 10.1.0-M1 through 10.1.18, from 9.0.0-M1 through 9.0.85, from 8.5.0 through 8.5.98.</p><p>Older, EOL versions may also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.0-M17, 10.1.19, 9.0.86 or 8.5.99 which fix the issue.</p>

### References
* https://lists.apache.org/thread/cmpswfx6tj4s7x0nxxosvfqs11lvdx2f


## Leaking of unrelated request bodies in default error page ## { #CVE-2024-21733 }

CVE-2024-21733 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-21733) [\[CVE json\]](./CVE-2024-21733.cve.json)

_Last updated: 2025-10-29T11:59:57.792Z_

### Affected

* Apache Tomcat from 8.5.7 through 8.5.63
* Apache Tomcat from 9.0.0-M11 through 9.0.43
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Generation of Error Message Containing Sensitive Information vulnerability in Apache Tomcat.<p>This issue affects Apache Tomcat: from 8.5.7 through 8.5.63, from 9.0.0-M11 through 9.0.43.&nbsp;Other, EOL versions may also be affected.</p><p>Users are recommended to upgrade to version 8.5.64 onwards or 9.0.44 onwards, which contain a fix for the issue.</p>

### References
* https://lists.apache.org/thread/h9bjqdd0odj6lhs2o96qgowcc6hb0cfz


### Credits
* xer0dayz from company Sn1perSecurity LLC (finder)


## HTTP request smuggling via malformed trailer headers ## { #CVE-2023-46589 }

CVE-2023-46589 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-46589) [\[CVE json\]](./CVE-2023-46589.cve.json)

_Last updated: 2025-10-29T12:00:21.984Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M10
* Apache Tomcat from 10.1.0-M1 through 10.1.15
* Apache Tomcat from 9.0.0-M1 through 9.0.82
* Apache Tomcat from 8.5.0 through 8.5.95
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Improper Input Validation vulnerability in Apache Tomcat.<p>Tomcat <span style="background-color: rgb(255, 255, 255);">from 11.0.0-M1 through 11.0.0-M10, from 10.1.0-M1 through 10.1.15, from 9.0.0-M1 through 9.0.82 and from 8.5.0 through 8.5.95</span> did not correctly parse HTTP trailer headers. A trailer header that exceeded the header size limit could cause Tomcat to treat a single 
request as multiple requests leading to the possibility of request 
smuggling when behind a reverse proxy.<br></p><p>Older, EOL versions may also be affected.<br></p><p><span style="background-color: var(--wht);">Users are recommended to upgrade to version 11.0.0-M11&nbsp;onwards, 10.1.16 onwards, 9.0.83 onwards or 8.5.96 onwards, which fix the issue.</span></p><br>

### References
* https://lists.apache.org/thread/0rqq6ktozqc42ro8hhxdmmdjm1k1tpxr
* https://www.openwall.com/lists/oss-security/2023/11/28/2


### Credits
* Norihito Aimoto (OSSTech Corporation) (finder)


## Trailer header parsing too lenient ## { #CVE-2023-45648 }

CVE-2023-45648 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-45648) [\[CVE json\]](./CVE-2023-45648.cve.json)

_Last updated: 2025-10-29T12:00:45.261Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M11
* Apache Tomcat from 10.1.0-M1 through 10.1.13
* Apache Tomcat from 9.0.0-M1 through 9.0.81
* Apache Tomcat from 8.5.0 through 8.5.93
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Improper Input Validation vulnerability in Apache Tomcat.<p>Tomcat&nbsp;<span style="background-color: rgb(255, 255, 255);">from 11.0.0-M1 through 11.0.0-M11, from 10.1.0-M1 through 10.1.13, from 9.0.0-M1 through 9.0.81 and from 8.5.0 through 8.5.93</span> did not correctly parse HTTP trailer headers. A specially 
crafted, invalid trailer header could cause Tomcat to treat a single 
request as multiple requests leading to the possibility of request 
smuggling when behind a reverse proxy.</p><p>Older, EOL versions may also be affected.<br></p><p><span style="background-color: var(--wht);">Users are recommended to upgrade to version 11.0.0-M12 onwards, 10.1.14 onwards, 9.0.81 onwards or 8.5.94 onwards, which fix the issue.</span><br></p>

### References
* https://lists.apache.org/thread/2pv8yz1pyp088tsxfb7ogltk9msk0jdp


### Credits
* Keran Mu and Jianjun Chen from Tsinghua University and Zhongguancun Laboratory (finder)


## Failure during request clean-up leads to sensitive data leaking to subsequent requests ## { #CVE-2023-42795 }

CVE-2023-42795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42795) [\[CVE json\]](./CVE-2023-42795.cve.json)

_Last updated: 2025-10-29T12:02:56.986Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M11
* Apache Tomcat from 10.1.0-M1 through 10.1.13
* Apache Tomcat from 9.0.0-M1 through 9.0.80
* Apache Tomcat from 8.5.0 through 8.5.93
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Incomplete Cleanup vulnerability in Apache Tomcat.<p>When recycling various internal objects in Apache Tomcat from 11.0.0-M1 through 11.0.0-M11, from 10.1.0-M1 through 10.1.13, from 9.0.0-M1 through 9.0.80 and from 8.5.0 through 8.5.93, an error could 
cause Tomcat to skip some parts of the recycling process leading to 
information leaking from the current request/response to the next.<br>Older, EOL versions may&nbsp;also be affected.<br></p><p>Users are recommended to upgrade to version 11.0.0-M12 onwards, 10.1.14 onwards, 9.0.81 onwards or 8.5.94 onwards, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/065jfyo583490r9j2v73nhpyxdob56lw


## FileUpload: DoS due to accumulation of temporary files on Windows ## { #CVE-2023-42794 }

CVE-2023-42794 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42794) [\[CVE json\]](./CVE-2023-42794.cve.json)

_Last updated: 2025-10-29T12:04:08.371Z_

### Affected

* Apache Tomcat from 9.0.70 through 9.0.80
* Apache Tomcat from 8.5.85 through 8.5.93
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

Incomplete Cleanup vulnerability in Apache Tomcat.<br><br>The internal fork of Commons FileUpload packaged with Apache Tomcat 9.0.70 through 9.0.80 and 8.5.85 through 8.5.93 included an unreleased, 
in progress refactoring that exposed a potential denial of service on 
Windows if a web application opened a stream for an uploaded file but 
failed to close the stream. The file would never be deleted from disk 
creating the possibility of an eventual denial of service due to the 
disk being full.
<br><p><span style="background-color: var(--wht);">Other, EOL versions may also be affected.<br></span></p><p><span style="background-color: var(--wht);">Users are recommended to upgrade to version 9.0.81 onwards or 8.5.94 onwards, which fixes the issue.</span><br></p>

### References
* https://lists.apache.org/thread/vvbr2ms7lockj1hlhz5q3wmxb2mwcw82


### Credits
* Mohammad Khedmatgozar (cellbox) (finder)


## Unexpected use of first declared worker in mod_jk for unmapped request ## { #CVE-2023-41081 }

CVE-2023-41081 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-41081) [\[CVE json\]](./CVE-2023-41081.cve.json) [\[OSV json\]](./CVE-2023-41081.osv.json)



_Last updated: 2023-09-28T21:30:55.612Z_

### Affected

* Apache Tomcat Connectors from 1.2.0 through 1.2.48


### Description

<div><p>Important: Authentication Bypass CVE-2023-41081
<br>
</p><p>The mod_jk component of <span style="background-color: rgb(255, 255, 255);">Apache Tomcat Connectors&nbsp;</span>in some circumstances, such as when a configuration included&nbsp;"JkOptions +ForwardDirectories" but the configuration did not       provide explicit mounts for all possible proxied requests, mod_jk would       use an implicit mapping and map the request to the first defined worker.&nbsp;<span style="background-color: var(--wht);">Such an implicit mapping could result in the unintended exposure of the&nbsp;</span><span style="background-color: var(--wht);">status worker and/or bypass security constraints configured in httpd. As&nbsp;</span><span style="background-color: var(--wht);">of JK 1.2.49, the implicit mapping functionality has been removed and all&nbsp;</span><span style="background-color: var(--wht);">mappings must now be via explicit configuration.&nbsp;</span><span style="background-color: var(--wht);">Only mod_jk is affected&nbsp;</span><span style="background-color: var(--wht);">by this issue. The ISAPI redirector is not affected.</span></p></div><p>This issue affects Apache Tomcat Connectors <span style="background-color: rgb(255, 255, 255);">(mod_jk only)</span>: from 1.2.0 through 1.2.48.</p><p>Users are recommended to upgrade to version 1.2.49, which fixes the issue.</p><h2>History<br></h2><h2></h2><p>2023-09-13 Original advisory
<br>2023-09-28 Updated summary<br></p>

### References
* https://lists.apache.org/thread/rd1r26w7271jyqgzr4492tooyt583d8b
* https://www.openwall.com/lists/oss-security/2023/09/13/2
* https://lists.debian.org/debian-lts-announce/2023/09/msg00027.html


### Credits
* Karl von Randow (finder)


## Open redirect with FORM authentication ## { #CVE-2023-41080 }

CVE-2023-41080 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-41080) [\[CVE json\]](./CVE-2023-41080.cve.json)

_Last updated: 2025-10-29T12:04:38.029Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M10
* Apache Tomcat from 10.1.0-M1 through 10.0.12
* Apache Tomcat from 9.0.0-M1 through 9.0.79
* Apache Tomcat from 8.5.0 through 8.5.92
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

URL Redirection to Untrusted Site ('Open Redirect') vulnerability in FORM authentication feature Apache Tomcat.<p>This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.0-M10, from 10.1.0-M1 through 10.0.12, from 9.0.0-M1 through 9.0.79 and from 8.5.0 through 8.5.92.<br>Older, EOL versions may&nbsp;also be affected.<br></p>The vulnerability is limited to the ROOT (default) web application.

### References
* https://lists.apache.org/thread/71wvwprtx2j2m54fovq9zr7gbm2wow2f


### Credits
* This vulnerability was reported responsibly to the Tomcat security team by Yiheng Cao. (finder)


## AJP response header mix-up ## { #CVE-2023-34981 }

CVE-2023-34981 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-34981) [\[CVE json\]](./CVE-2023-34981.cve.json) [\[OSV json\]](./CVE-2023-34981.osv.json)



_Last updated: 2023-06-21T10:26:13.887Z_

### Affected

* Apache Tomcat at 11.0.0-M5
* Apache Tomcat at 10.1.8
* Apache Tomcat at 9.0.74
* Apache Tomcat at 8.5.88


### Description

A regression in the fix for bug 66512 in Apache Tomcat 11.0.0-M5, 10.1.8, 9.0.74 and 8.5.88 meant that, if a response did not include any HTTP headers no AJP SEND_HEADERS messare woudl be sent for the response which in turn meant that at least one AJP proxy (mod_proxy_ajp) would use the response headers from the previous request leading to an information leak.

### References
* https://lists.apache.org/thread/j1ksjh9m9gx1q60rtk1sbzmxhvj5h5qz


### Credits
* Hidenobu Hayashi and Yuichiro Fukubayashi of M3, Inc. (finder)


## Fix for CVE-2023-24998 is incomplete ## { #CVE-2023-28709 }

CVE-2023-28709 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28709) [\[CVE json\]](./CVE-2023-28709.cve.json) [\[OSV json\]](./CVE-2023-28709.osv.json)



_Last updated: 2023-05-22T10:09:00.405Z_

### Affected

* Apache Tomcat from 11.0.0-M2 through 11.0.0-M4
* Apache Tomcat from 10.1.5 through 10.1.7
* Apache Tomcat from 9.0.71 through 9.0.73
* Apache Tomcat from 8.5.85 through 8.5.87


### Description

<div><p>The fix for CVE-2023-24998 was incomplete for Apache Tomcat 11.0.0-M2 to 11.0.0-M4, 10.1.5 to 10.1.7, 9.0.71 to 9.0.73 and 8.5.85 to 8.5.87. If non-default HTTP       connector settings were used such that the maxParameterCount&nbsp;could be reached using query string parameters and a request was       submitted that supplied exactly maxParameterCount parameters&nbsp;<span style="background-color: var(--wht);">in the query string, the limit for uploaded request parts could be&nbsp;</span><span style="background-color: var(--wht);">bypassed with the potential for a denial of service to occur.</span></p></div><br>

### References
* https://lists.apache.org/thread/7wvxonzwb7k9hx9jt3q33cmy7j97jo3j


### Credits
* Chenwei Jiang, Chenfeng Nie and Yue Yang from the Huawei Nebula Security Lab (finder)


## JSESSIONID Cookie missing secure attribute in some configurations ## { #CVE-2023-28708 }

CVE-2023-28708 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28708) [\[CVE json\]](./CVE-2023-28708.cve.json)

_Last updated: 2025-10-29T12:07:08.322Z_

### Affected

* Apache Tomcat from 11.0.0-M1 through 11.0.0-M2
* Apache Tomcat from 10.1.0-M1 through 10.1.5
* Apache Tomcat from 9.0.0-M1 through 9.0.71
* Apache Tomcat from 8.5.0 through 8.5.85
* Apache Tomcat from 3 before 8.5.0 unknown
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

<div>
<div>
<p>When using the RemoteIpFilter with requests received from a    reverse proxy via HTTP that include the X-Forwarded-Proto    header set to https, session cookies created by Apache Tomcat 11.0.0-M1 to 11.0.0.-M2, 10.1.0-M1 to 10.1.5, 9.0.0-M1 to 9.0.71 and 8.5.0 to 8.5.85 did not&nbsp;include the secure attribute. This could result in the user agent&nbsp;<span style="background-color: var(--wht);">transmitting the session cookie over an insecure channel.<br><br>Older, EOL versions may also be affected.</span></p></div>
</div>

### References
* https://lists.apache.org/thread/hdksc59z3s7tm39x0pp33mtwdrt8qr67


## JsonErrorReportValve escaping ## { #CVE-2022-45143 }

CVE-2022-45143 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-45143) [\[CVE json\]](./CVE-2022-45143.cve.json)

_Last updated: 2025-10-29T11:35:28.968Z_

### Affected

* Apache Tomcat from 10.1.0-M1 through 10.1.1
* Apache Tomcat from 9.0.40 through 9.0.68
* Apache Tomcat at 8.5.83
* Apache Tomcat from 10.0.0-M1 through 10.0.27 unknown


### Description

The JsonErrorReportValve in Apache Tomcat 8.5.83, 9.0.40 to 9.0.68 and 10.1.0-M1 to 10.1.1 did not escape the type, message or description values. In some circumstances these are constructed from user provided data and it was therefore possible for users to supply values that invalidated or manipulated the JSON output.

### References
* https://lists.apache.org/thread/yqkd183xrw3wqvnpcg3osbcryq85fkzj


## Apache Tomcat request smuggling via malformed content-length ## { #CVE-2022-42252 }

CVE-2022-42252 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-42252) [\[CVE json\]](./CVE-2022-42252.cve.json) [\[OSV json\]](./CVE-2022-42252.osv.json)



_Last updated: 2022-11-18T12:36:02.907Z_

### Affected

* Apache Tomcat at Apache Tomcat 10.1.x 10.1.0-M1 to 10.1.0
* Apache Tomcat at Apache Tomcat 10.0.x 10.0.0-M1 to 10.0.26
* Apache Tomcat at Apache Tomcat 9.0.x 9.0.0-M1 to 9.0.67
* Apache Tomcat at Apache Tomcat 8.5.x 8.5.0 to 8.5.82


### Description

If Apache Tomcat 8.5.0 to 8.5.82, 9.0.0-M1 to 9.0.67, 10.0.0-M1 to 10.0.26 or 10.1.0-M1 to 10.1.0 was configured to ignore invalid HTTP headers via setting rejectIllegalHeader to false (the default for 8.5.x only), Tomcat did not reject a request containing an invalid Content-Length header making a request smuggling attack possible if Tomcat was located behind a reverse proxy that also failed to reject the request with the invalid header. 

### References
* https://lists.apache.org/thread/zzcxzvqfdqn515zfs3dxb7n8gty589sq


### Credits
* Thanks to Sam Shahsavar who discovered this issue and reported it to the Apache Tomcat security team.


## XSS in examples web application ## { #CVE-2022-34305 }

CVE-2022-34305 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-34305) [\[CVE json\]](./CVE-2022-34305.cve.json) [\[OSV json\]](./CVE-2022-34305.osv.json)



_Last updated: 2022-06-23T10:22:24.067Z_

### Affected

* Apache Tomcat at Apache Tomcat 8.5 8.5.50 to 8.5.81
* Apache Tomcat at Apache Tomcat 9 9.0.30 to 9.0.64
* Apache Tomcat at Apache Tomcat 10.0 10.0.0-M1 to 10.0.22
* Apache Tomcat at Apache Tomcat 10.1 10.1.0-M1 to 10.1.0-M16


### Description

In Apache Tomcat 10.1.0-M1 to 10.1.0-M16, 10.0.0-M1 to 10.0.22, 9.0.30 to 9.0.64 and 8.5.50 to 8.5.81 the Form authentication example in the examples web application displayed user provided data without filtering, exposing a XSS vulnerability. 

### References
* https://lists.apache.org/thread/k04zk0nq6w57m72w5gb0r6z9ryhmvr4k


## EncryptInterceptor does not provide complete protection on insecure networks ## { #CVE-2022-29885 }

CVE-2022-29885 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-29885) [\[CVE json\]](./CVE-2022-29885.cve.json) [\[OSV json\]](./CVE-2022-29885.osv.json)



_Last updated: 2022-05-11T16:28:52.897Z_

### Affected

* Apache Tomcat at Apache Tomcat 10.1 10.1.0-M1 to 10.1.0-M14
* Apache Tomcat at Apache Tomcat 10 10.0.0-M1 to 10.0.20
* Apache Tomcat at Apache Tomcat 9 9.0.13 to 9.0.62
* Apache Tomcat at Apache Tomcat 8.5 8.5.38 to 8.5.78 


### Description

The documentation of Apache Tomcat 10.1.0-M1 to 10.1.0-M14, 10.0.0-M1 to 10.0.20, 9.0.13 to 9.0.62 and 8.5.38 to 8.5.78 for the EncryptInterceptor incorrectly stated it enabled Tomcat clustering to run over an untrusted network. This was not correct. While the EncryptInterceptor does provide confidentiality and integrity protection, it does not protect against all risks associated with running over any untrusted network, particularly DoS risks. 

### References
* https://lists.apache.org/thread/2b4qmhbcyqvc7dyfpjyx54c03x65vhcv


### Credits
* This issue was reported to the Apache Tomcat Security team by 4ra1n.


## Response mix-up with WebSocket concurrent send and close ## { #CVE-2022-25762 }

CVE-2022-25762 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-25762) [\[CVE json\]](./CVE-2022-25762.cve.json) [\[OSV json\]](./CVE-2022-25762.osv.json)



_Last updated: 2022-05-12T20:00:18.925Z_

### Affected

* Apache Tomcat at Apache Tomcat 9 9.0.0.M1 to 9.0.20
* Apache Tomcat at Apache Tomcat 8.5 8.5.0 to 8.5.75


### Description

If a web application sends a WebSocket message concurrently with the WebSocket connection closing when running on Apache Tomcat 8.5.0 to 8.5.75 or Apache Tomcat 9.0.0.M1 to 9.0.20, it is possible that the application will continue to use the socket after it has been closed. The error handling triggered in this case could cause the a pooled object to be placed in the pool twice. This could result in subsequent connections using the same object concurrently which could result in data being returned to the wrong use and/or other errors.

### References
* https://lists.apache.org/thread/6ckmjfb1k61dyzkto9vm2k5jvt4o7w7c


## Local privilege escalation with FileStore ## { #CVE-2022-23181 }

CVE-2022-23181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-23181) [\[CVE json\]](./CVE-2022-23181.cve.json) [\[OSV json\]](./CVE-2022-23181.osv.json)



_Last updated: 2022-01-26T11:25:59.878Z_

### Affected

* Apache Tomcat at Apache Tomcat 10.1 10.1.0-M1 to 10.1.0-M8
* Apache Tomcat at Apache Tomcat 10.0 10.0.0-M5 to 10.0.14
* Apache Tomcat at Apache Tomcat 9 9.0.35 to 9.0.56
* Apache Tomcat at Apache Tomcat 8 8.5.55 to 8.5.73


### Description

The fix for bug CVE-2020-9484 introduced a time of check, time of use vulnerability into Apache Tomcat 10.1.0-M1 to 10.1.0-M8, 10.0.0-M5 to 10.0.14, 9.0.35 to 9.0.56 and 8.5.55 to 8.5.73 that allowed a local attacker to perform actions with the privileges of the user that the Tomcat process is using. This issue is only exploitable when Tomcat is configured to persist sessions using the FileStore. 

### References
* https://lists.apache.org/thread/l8x62p3k19yfcb208jo4zrb83k5mfwg9


## Apache Tomcat: Information disclosure ## { #CVE-2021-43980 }

CVE-2021-43980 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-43980) [\[CVE json\]](./CVE-2021-43980.cve.json) [\[OSV json\]](./CVE-2021-43980.osv.json)



_Last updated: 2022-09-28T13:18:54.072Z_

### Affected

* Apache Tomcat at 10.1.0-M1 to 10.1.0-M12
* Apache Tomcat at 10.0.0-M1 to 10.0.18
* Apache Tomcat at 9.0.0-M1 to 9.0.60
* Apache Tomcat at 8.5.0 to 8.5.77


### Description

The simplified implementation of blocking reads and writes introduced in Tomcat 10 and back-ported to Tomcat 9.0.47 onwards exposed a long standing (but extremely hard to trigger) concurrency bug in Apache Tomcat 10.1.0 to 10.1.0-M12, 10.0.0-M1 to 10.0.18, 9.0.0-M1 to 9.0.60 and 8.5.0 to 8.5.77 that could cause client connections to share an Http11Processor instance resulting in responses, or part responses, to be received by the wrong client. 

### References
* https://lists.apache.org/thread/3jjqbsp6j88b198x5rmg99b1qr8ht3g3


### Credits
* Thanks to Adam Thomas, Richard Hernandez and Ryan Schmitt for discovering the issue and working with the Tomcat security team to identify the root cause and appropriate fix.


## DoS via memory leak with WebSocket connections ## { #CVE-2021-42340 }

CVE-2021-42340 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-42340) [\[CVE json\]](./CVE-2021-42340.cve.json) [\[OSV json\]](./CVE-2021-42340.osv.json)



_Last updated: 2021-10-14T14:26:25.345Z_

### Affected

* Apache Tomcat at Apache Tomcat 10 10.0.0-M10 to 10.0.11
* Apache Tomcat at Apache Tomcat 10 10.1.0-M1 to 10.1.0-M5
* Apache Tomcat at Apache Tomcat 9 9.0.40 to 9.0.53
* Apache Tomcat at Apache Tomcat 8 8.5.60 to 8.5.71


### Description

The fix for bug 63362 present in Apache Tomcat 10.1.0-M1 to 10.1.0-M5, 10.0.0-M1 to 10.0.11, 9.0.40 to 9.0.53 and 8.5.60 to 8.5.71 introduced a memory leak. The object introduced to collect metrics for HTTP upgrade connections was not released for WebSocket connections once the connection was closed. This created a memory leak that, over time, could lead to a denial of service via an OutOfMemoryError.

### References
* https://lists.apache.org/thread.html/r83a35be60f06aca2065f188ee542b9099695d57ced2e70e0885f905c%40%3Cannounce.tomcat.apache.org%3E


## Apache Tomcat DoS with unexpected TLS packet ## { #CVE-2021-41079 }

CVE-2021-41079 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-41079) [\[CVE json\]](./CVE-2021-41079.cve.json) [\[OSV json\]](./CVE-2021-41079.osv.json)



_Last updated: 2021-09-15T17:56:16.883Z_

### Affected

* Apache Tomcat at Apache Tomcat 8.5 8.5.0 to 8.5.63
* Apache Tomcat at Apache Tomcat 9 9.0.0-M1 to 9.0.43
* Apache Tomcat at Apache Tomcat 10 10.0.0-M1 to 10.0.2


### Description

Apache Tomcat 8.5.0 to 8.5.63, 9.0.0-M1 to 9.0.43 and 10.0.0-M1 to 10.0.2 did not properly validate incoming TLS packets. When Tomcat was configured to use NIO+OpenSSL or NIO2+OpenSSL for TLS, a specially crafted packet could be used to trigger an infinite loop resulting in a denial of service.

### References
* https://lists.apache.org/thread.html/rccdef0349fdf4fb73a4e4403095446d7fe6264e0a58e2df5c6799434%40%3Cannounce.tomcat.apache.org%3E


### Credits
* The Apache Tomcat security team would like to thank Thomas Wozenilek for originally reporting this issue and David Frankson of Infinite Campus for also providing a test case that reproduced the issue.


## Incorrect Transfer-Encoding handling with HTTP/1.0 ## { #CVE-2021-33037 }

CVE-2021-33037 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-33037) [\[CVE json\]](./CVE-2021-33037.cve.json) [\[OSV json\]](./CVE-2021-33037.osv.json)



_Last updated: 2021-07-12T13:31:58.821Z_

### Affected

* Apache Tomcat at Apache Tomcat 10 10.0.0-M1 to 10.0.6
* Apache Tomcat at Apache Tomcat 9 9.0.0.M1 to 9.0.46
* Apache Tomcat at Apache Tomcat 8 8.5.0 to 8.5.66


### Description

Apache Tomcat 10.0.0-M1 to 10.0.6, 9.0.0.M1 to 9.0.46 and 8.5.0 to 8.5.66 did not correctly parse the HTTP transfer-encoding request header in some circumstances leading to the possibility to request smuggling when used with a reverse proxy. Specifically:
- Tomcat incorrectly ignored the transfer encoding header if the client declared it would only accept an HTTP/1.0 response;
- Tomcat honoured the identify encoding; and
- Tomcat did not ensure that, if present, the chunked encoding was the final encoding.

### References
* https://lists.apache.org/thread.html/r612a79269b0d5e5780c62dfd34286a8037232fec0bc6f1a7e60c9381%40%3Cannounce.tomcat.apache.org%3E


### Credits
* The Apache Tomcat Security Team would like to thank Bahruz Jabiyev, Steven Sprecher and Kaan Onarlioglu of NEU seclab for identifying and reporting this issue.


## Auth weakness in JNDIRealm ## { #CVE-2021-30640 }

CVE-2021-30640 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-30640) [\[CVE json\]](./CVE-2021-30640.cve.json) [\[OSV json\]](./CVE-2021-30640.osv.json)



_Last updated: 2021-07-12T13:14:16.116Z_

### Affected

* Apache Tomcat at Apache Tomcat 10 10.0.0-M1 to 10.0.5
* Apache Tomcat at Apache Tomcat 9 9.0.0.M1 to 9.0.45
* Apache Tomcat at Apache Tomcat 8.5 8.5.0 to 8.5.65
* Apache Tomcat at Apache Tomcat 7 7.0.0 to 7.0.108


### Description

A vulnerability in the JNDI Realm of Apache Tomcat allows an attacker to authenticate using variations of a valid user name and/or to bypass some of the protection provided by the LockOut Realm.  This issue affects Apache Tomcat 10.0.0-M1 to 10.0.5; 9.0.0.M1 to 9.0.45; 8.5.0 to 8.5.65.

### References
* https://lists.apache.org/thread.html/r59f9ef03929d32120f91f4ea7e6e79edd5688d75d0a9b65fd26d1fe8%40%3Cannounce.tomcat.apache.org%3E


## DoS after non-blocking IO error ## { #CVE-2021-30639 }

CVE-2021-30639 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-30639) [\[CVE json\]](./CVE-2021-30639.cve.json) [\[OSV json\]](./CVE-2021-30639.osv.json)



_Last updated: 2021-07-12T13:20:34.738Z_

### Affected

* Apache Tomcat at Apache Tomcat 10 10.0.3 to 10.0.4
* Apache Tomcat at Apache Tomcat 9 9.0.44
* Apache Tomcat at Apache Tomcat 8.5 8.5.64


### Description

A vulnerability in Apache Tomcat allows an attacker to remotely trigger a denial of service. An error introduced as part of a change to improve error handling during non-blocking I/O meant that the error flag associated with the Request object was not reset between requests. This meant that once a non-blocking I/O error occurred, all future requests handled by that request object would fail. Users were able to trigger non-blocking I/O errors, e.g. by dropping a connection, thereby creating the possibility of triggering a DoS.
Applications that do not use non-blocking I/O are not exposed to this vulnerability. This issue affects Apache Tomcat 10.0.3 to 10.0.4; 9.0.44; 8.5.64.

### References
* https://lists.apache.org/thread.html/rd84fae1f474597bdf358f5bdc0a5c453c507bd527b83e8be6b5ea3f4%40%3Cannounce.tomcat.apache.org%3E


## Incomplete fix for CVE-2020-9484 ## { #CVE-2021-25329 }

CVE-2021-25329 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-25329) [\[CVE json\]](./CVE-2021-25329.cve.json) [\[OSV json\]](./CVE-2021-25329.osv.json)



_Last updated: 2021-03-01T12:01:51.094Z_

### Affected

* Apache Tomcat from Apache Tomcat 10 before 10.0.0
* Apache Tomcat from Apache Tomcat 9 before 9.0.41
* Apache Tomcat from Apache Tomcat 8.5 before 8.5.61
* Apache Tomcat from Apache Tomcat 7 before 7.0.107


### Description

The fix for CVE-2020-9484 was incomplete. When using Apache Tomcat 10.0.0-M1 to 10.0.0, 9.0.0.M1 to 9.0.41, 8.5.0 to 8.5.61 or 7.0.0. to 7.0.107 with a configuration edge case that was highly unlikely to be used, the Tomcat instance was still vulnerable to CVE-2020-9494. Note that both the previously published prerequisites for CVE-2020-9484 and the previously published mitigations for CVE-2020-9484 also apply to this issue.

### References
* https://lists.apache.org/thread.html/rfe62fbf9d4c314f166fe8c668e50e5d9dd882a99447f26f0367474bf%40%3Cannounce.tomcat.apache.org%3E


### Credits
* This issue was identified by Trung Pham of Viettel Cyber Security.


## Apache Tomcat h2c request mix-up ## { #CVE-2021-25122 }

CVE-2021-25122 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-25122) [\[CVE json\]](./CVE-2021-25122.cve.json) [\[OSV json\]](./CVE-2021-25122.osv.json)



_Last updated: 2021-03-01T11:12:28.219Z_

### Affected

* Apache Tomcat from Apache Tomcat 10 before 10.0.2
* Apache Tomcat from Apache Tomcat 9 before 9.0.42
* Apache Tomcat from Apache Tomcat 8.5 before 8.5.62


### Description

When responding to new h2c connection requests, Apache Tomcat versions 10.0.0-M1 to 10.0.0, 9.0.0.M1 to 9.0.41 and 8.5.0 to 8.5.61 could duplicate request headers and a limited amount of request body from one request to another meaning user A and user B could both see the results of user A's request.

### References
* https://lists.apache.org/thread.html/r7b95bc248603360501f18c8eb03bb6001ec0ee3296205b34b07105b7%40%3Cannounce.tomcat.apache.org%3E


## Apache Tomcat information disclosure ## { #CVE-2021-24122 }

CVE-2021-24122 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-24122) [\[CVE json\]](./CVE-2021-24122.cve.json) [\[OSV json\]](./CVE-2021-24122.osv.json)



_Last updated: 2021-01-14T14:26:04.037Z_

### Affected

* Apache Tomcat from Apache Tomcat 10 before 10.0.0-M10
* Apache Tomcat from Apache Tomcat 9 before 9.0.40
* Apache Tomcat from Apache Tomcat 8.5 before 8.5.60
* Apache Tomcat from Apache Tomcat 7 before 7.0.106


### Description

When serving resources from a network location using the NTFS file system, Apache Tomcat versions 10.0.0-M1 to 10.0.0-M9, 9.0.0.M1 to 9.0.39, 8.5.0 to 8.5.59 and 7.0.0 to 7.0.106 were susceptible to JSP source code disclosure in some configurations. The root cause was the unexpected behaviour of the JRE API File.getCanonicalPath() which in turn was caused by the inconsistent behaviour of the Windows API (FindFirstFileW) in some circumstances.

### References
* https://lists.apache.org/thread.html/r1595889b083e05986f42b944dc43060d6b083022260b6ea64d2cec52%40%3Cannounce.tomcat.apache.org%3E


### Credits
* This issue was identified by Ilja Brander.


## Apache Tomcat: Request header mix-up between HTTP/2 streams ## { #CVE-2020-17527 }

CVE-2020-17527 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17527) [\[CVE json\]](./CVE-2020-17527.cve.json) [\[OSV json\]](./CVE-2020-17527.osv.json)



_Last updated: 2020-12-03T18:25:33.380Z_

### Affected

* Apache Tomcat at Apache Tomcat 10 10.0.0-M1 to 10.0.0-M9
* Apache Tomcat at Apache Tomcat 9 9.0.0-M1 to 9.0.39
* Apache Tomcat at Apache Tomcat 8.5 8.5.0 to 8.5.59


### Description

While investigating bug 64830 it was discovered that Apache Tomcat 10.0.0-M1 to 10.0.0-M9, 9.0.0-M1 to 9.0.39 and 8.5.0 to 8.5.59 could re-use an HTTP request header value from the previous stream received on an HTTP/2 connection for the request associated with the subsequent stream. While this would most likely lead to an error and the closure of the HTTP/2 connection, it is possible that information could leak between requests.

### References
* https://lists.apache.org/thread.html/rce5ac9a40173651d540babce59f6f3825f12c6d4e886ba00823b11e5%40%3Cannounce.tomcat.apache.org%3E
