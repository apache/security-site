---
title: Apache Pekko security advisories
description: Security information for Apache Pekko
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Pekko? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Pekko).

You can read more about the security policy on:

- [Apache Pekko security model](https://pekko.apache.org/docs/pekko/current/security/index.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## HTTP Request Smuggling via Chunked Transfer-Encoding Processing ## { #CVE-2026-152014 }

CVE-2026-152014 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152014) [\[CVE json\]](./CVE-2026-152014.cve.json) [\[OSV json\]](./CVE-2026-152014.osv.json)



_Last updated: 2026-12-16T17:02:48.833Z_

### Affected

* Apache Pekko from 1.0.0 before 1.4.2
* Apache Pekko from 1.0.0 before 1.4.2
* Apache Pekko from 1.0.0 before 1.4.2


### Description

Inconsistent Interpretation of HTTP Requests ('HTTP Request/Response Smuggling') in the HTTP/1.1 message parser (pekko-http-core) in Apache Pekko HTTP before 1.4.2, and 2.0.0-M1, allows a remote unauthenticated attacker to smuggle an HTTP request past a front-end proxy via a chunked request body whose chunk-size line contains a space or tab between the hex digits (for example "5 0"), which Pekko HTTP did not reject and instead read as a single chunk size (0x50, 80 bytes) by skipping the whitespace.<br><br>Users are recommended to upgrade to version 1.4.2 or above, which fixes this issue. Pekko 2.x full releases are not affected (2.0.0-M1 is affected).<br><br>Users who cannot upgrade should configure their front-end proxy to re-frame chunked request bodies rather than forwarding them unchanged, or use HTTP/2 between the proxy and Pekko HTTP.<br>

### References
* https://github.com/apache/pekko-http/pull/1290
* https://lists.apache.org/thread.html/b7gnrp5hzv9dpz9oj41syopq6vl2xbk9


### Credits
* MopMonk-AI (finder)


## HTTP Request Smuggling via HTTP/1.1 Request Processing ## { #CVE-2026-152008 }

CVE-2026-152008 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152008) [\[CVE json\]](./CVE-2026-152008.cve.json) [\[OSV json\]](./CVE-2026-152008.osv.json)



_Last updated: 2026-12-16T17:02:02.226Z_

### Affected

* Apache Pekko from 1.0.0 before 1.4.2
* Apache Pekko from 1.0.0 before 1.4.2
* Apache Pekko from 1.0.0 before 1.4.2


### Description

Inconsistent Interpretation of HTTP Requests ('HTTP Request/Response Smuggling') in the HTTP/1.1 message parser (pekko-http-core) in Apache Pekko HTTP before 1.4.2, and 2.0.0-M1, allows a remote unauthenticated attacker to smuggle a second HTTP request past a front-end proxy via a request containing both a Content-Length header and a malformed Transfer-Encoding header value (for example ",chunked"), which Pekko HTTP did not reject and instead framed by Content-Length.<br><br><div>Users are recommended to upgrade to version 1.4.2 or above, which fixes this issue. Pekko 2.x full releases are not affected (2.0.0-M1 is affected).<div><br></div></div><div>Users who cannot upgrade should configure their front-end proxy to reject requests that contain both Content-Length and Transfer-Encoding headers, or use HTTP/2 between the proxy and Pekko HTTP.<br></div>

### References
* https://github.com/apache/pekko-http/pull/1291
* https://lists.apache.org/thread.html/gf5q0s8n0nwm7gqo5nk5glxc582d9wdp


### Credits
* MopMonk-AI (finder)


## management API basic authentication is not effective ## { #CVE-2025-46548 }

CVE-2025-46548 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-46548) [\[CVE json\]](./CVE-2025-46548.cve.json) [\[OSV json\]](./CVE-2025-46548.osv.json)



_Last updated: 2025-06-11T17:44:21.510Z_

### Affected

* Apache Pekko Management from 1.0.0 before 1.1.1
* Apache Pekko Management from 1.0.0 before 1.1.1
* Apache Pekko Management from 1.0.0 before 1.1.1
* Akka Management before 1.6.1
* Akka Management before 1.6.1
* Akka Management before 1.6.1


### Description

<div>If you enable Basic Authentication in Pekko Management using the Java DSL, the authenticator may not be properly applied.<br></div><div>Users that rely on authentication instead of making sure the Management API ports are only available to trusted users are recommended to upgrade to version 1.1.1, which fixes this issue.</div><div><br></div><div>Akka was affected by the same issue and has released the fix in version 1.6.1.</div>

### References
* https://github.com/apache/pekko-management/pull/418
* https://github.com/akka/akka-management/pull/1385
* https://lists.apache.org/thread/tnd84hj9w0ggjcft6cp12q67d5jzhp66


### Credits
* Per-Ivar Bakke of GE Vernova (finder)
