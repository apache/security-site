---
title: Apache TinkerPop security advisories
description: Security information for Apache TinkerPop
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache TinkerPop? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=TinkerPop).

You can read more about the security policy on:

- [Apache TinkerPop security model](https://github.com/apache/tinkerpop/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Unsafe Deserialization in GraphSON and GraphBinary ## { #CVE-2026-134135 }

CVE-2026-134135 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134135) [\[CVE json\]](./CVE-2026-134135.cve.json) [\[OSV json\]](./CVE-2026-134135.osv.json)



_Last updated: 2026-12-01T09:50:46.754Z_

### Affected

* Apache TinkerPop: gremlin-server before 3.7.7
* Apache TinkerPop: gremlin-server from 3.8.0 before 3.8.2


### Description

<p>Deserialization of untrusted data vulnerability in Apache TinkerPop: gremlin-server, creating the potential for authenticated users to escalate privileges and execute arbitrary code.</p><p>This issue affects Apache TinkerPop: gremlin-server: before 3.7.7, from 3.8.0 before 3.8.2.</p><p>Users are recommended to upgrade to version 3.7.7 or 3.8.2, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/953819q1pjwf05wtrsdyjzrdcksc63bk


### Credits
* n0mi1k Security (finder)


## Potential DoS from Inefficient Regular Expression in gremlin-server script validation ## { #CVE-2026-134127 }

CVE-2026-134127 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134127) [\[CVE json\]](./CVE-2026-134127.cve.json) [\[OSV json\]](./CVE-2026-134127.osv.json)



_Last updated: 2026-12-03T11:16:09.806Z_

### Affected

* Apache TinkerPop: gremlin-server from 3.5.0 before 3.7.8
* Apache TinkerPop: gremlin-server from 3.8.0 before 3.8.3


### Description

<p>Inefficient regular expression complexity vulnerability in Apache TinkerPop: gremlin-server. This could be exploited by authenticated-users in a DoS attack. The offending regular expression is not reachable by unauthenticated users in a server with authentication enabled.</p><p>This issue affects Apache TinkerPop: gremlin-server: from 3.5.0 before 3.7.8, from 3.8.0 before 3.8.3.</p><p>Users are recommended to upgrade to version 3.7.8 or 3.8.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/p4mkdb9qtb3b2blh8xbj1o147p50wjsf


## Potential to Bypass Authorizer via HTTP Requests ## { #CVE-2026-134067 }

CVE-2026-134067 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134067) [\[CVE json\]](./CVE-2026-134067.cve.json) [\[OSV json\]](./CVE-2026-134067.osv.json)



_Last updated: 2026-12-03T11:15:54.532Z_

### Affected

* Apache TinkerPop: gremlin-server from 3.5.0 before 3.7.8
* Apache TinkerPop: gremlin-server from 3.8.0 before 3.8.3


### Description

<p>Unprotected alternate channel, Incorrect Authorization vulnerability in Apache TinkerPop: gremlin-server.</p><p>This issue affects Apache TinkerPop: gremlin-server: from 3.5.0 before 3.7.8, from 3.8.0 before 3.8.3, and allows an unauthenticated HTTP request to bypass configured authorization in the server. This vulnerability only applies to gremlin-server configurations which utilize&nbsp;AllowAllAuthenticator, or a custom Authorizer implementation which evaluates based on the contents of the gremlin traversal. All other configurations are unaffected.&nbsp;The websocket path is unaffected.</p><p>Users are recommended to upgrade to version 3.7.8 or 3.8.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/wkllkvx40r4kkvklhwtnmxq2m88xc1s7


### Credits
* MUTED CYBERSECURITY S.L. (finder)
* Huy Bùi (finder)


## DoS: Bypass of traversal evaluationTimeout in gremlin-server ## { #CVE-2026-133953 }

CVE-2026-133953 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133953) [\[CVE json\]](./CVE-2026-133953.cve.json) [\[OSV json\]](./CVE-2026-133953.osv.json)



_Last updated: 2026-12-03T11:11:14.854Z_

### Affected

* Apache TinkerPop: gremlin-server from 3.4.0 before 3.7.8
* Apache TinkerPop: gremlin-server from 3.8.0 before 3.8.3


### Description

<p>Missing release of resource after effective lifetime vulnerability in Apache TinkerPop: gremlin-server.</p><p>It is possible for certain traversals to continue running and consuming server resources beyond the configured evaluationTimeout, potentially supporting a DoS attack.</p><p>This issue affects Apache TinkerPop: gremlin-server: from 3.4.0 before 3.7.8, from 3.8.0 before 3.8.3.</p><p>Users are recommended to upgrade to version 3.7.8 or 3.8.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/sgf77g8fxnfz9vm9zrr7nhylvg9lmdbk


### Credits
* Alex Palinkash (finder)


## DoS: CWE-770 unbounded pre-allocation in the GraphBinary deserializer ## { #CVE-2026-74249 }

CVE-2026-74249 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-74249) [\[CVE json\]](./CVE-2026-74249.cve.json) [\[OSV json\]](./CVE-2026-74249.osv.json)



_Last updated: 2026-12-01T09:50:08.456Z_

### Affected

* Apache TinkerPop through 3.7.6
* Apache TinkerPop from 3.8.0 through 3.8.1


### Description

<p>Allocation of resources without limits or throttling vulnerability in Apache TinkerPop, which could be utilized in a DoS attack.</p><p>This issue affects GraphBinary serialization in gremlin-core: through 3.7.6, from 3.8.0 through 3.8.1.</p><p>Users are recommended to upgrade to version 3.7.7 or 3.8.2, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/bcwt21g7fjp9j2row6mh4g9s0c8f28nf


### Credits
* n0mi1k Security (finder)
