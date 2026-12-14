---
title: Apache Unomi security advisories
description: Security information for Apache Unomi
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Unomi? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Unomi).

You can read more about the security policy on:

- [Apache Unomi security model](https://github.com/apache/unomi/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Public context personalization sanitizer does not apply filtered contents ## { #CVE-2026-126634 }

CVE-2026-126634 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-126634) [\[CVE json\]](./CVE-2026-126634.cve.json) [\[OSV json\]](./CVE-2026-126634.osv.json)



_Last updated: 2026-11-30T10:58:20.403Z_

### Affected

* Apache Unomi from 1.5.2 before 3.1.0
* Apache Unomi from 4.0.0-rc1 before 4.0.0


### Description

<p>Incomplete List of Disallowed Inputs vulnerability in Apache Unomi.</p><p>This issue affects Apache Unomi: from 1.5.2 before 3.1.0, from 4.0.0-rc1 before 4.0.0.</p><p>Users are recommended to upgrade to version 3.1.0 or 4.0.0, which fix this issue.</p>

### References
* https://github.com/apache/unomi/pull/876
* https://github.com/apache/unomi/pull/890
* https://unomi.apache.org/security/cve-2026-126634.txt
* https://lists.apache.org/thread/7pl4cqk88hw6m3b7t7jgv3c978v3jmtn


### Credits
* MopMonk (finder)


## GraphQL WebSocket upgrade can complete without authentication ## { #CVE-2026-126628 }

CVE-2026-126628 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-126628) [\[CVE json\]](./CVE-2026-126628.cve.json) [\[OSV json\]](./CVE-2026-126628.osv.json)



_Last updated: 2026-11-30T10:58:01.250Z_

### Affected

* Apache Unomi from 2.0.0 before 3.1.0
* Apache Unomi from 4.0.0-rc1 before 4.0.0


### Description

<p>Missing Authentication for Critical Function vulnerability in Apache Unomi.</p><p>This issue affects Apache Unomi: from 2.0.0 before 3.1.0, from 4.0.0-rc1 before 4.0.0. Only deployments with GraphQL enabled are affected; GraphQL is disabled by default.</p><p>Users are recommended to upgrade to version 3.1.0 or 4.0.0, which fix this issue.</p>

### References
* https://github.com/apache/unomi/pull/843
* https://github.com/apache/unomi/pull/844
* https://unomi.apache.org/security/cve-2026-126628.txt
* https://github.com/meifukun
* https://lists.apache.org/thread/vt7z0ghyg6ohfwj995dgp6r0c9683bpm


### Credits
* meifukun (finder)
* n0mi1k (finder)


## Apache Unomi log injection ## { #CVE-2021-31164 }

CVE-2021-31164 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-31164) [\[CVE json\]](./CVE-2021-31164.cve.json) [\[OSV json\]](./CVE-2021-31164.osv.json)



_Last updated: 2021-05-04T06:40:34.093Z_

### Affected

* Apache Unomi from Apache Unomi before 1.5.5


### Description

Apache Unomi prior to version 1.5.5 allows CRLF log injection because of the lack of escaping in the log statements.


### References
* http://unomi.apache.org/security/cve-2021-31164


## Remote Code Execution in Apache Unomi ## { #CVE-2020-13942 }

CVE-2020-13942 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-13942) [\[CVE json\]](./CVE-2020-13942.cve.json) [\[OSV json\]](./CVE-2020-13942.osv.json)



_Last updated: 2020-11-24T17:55:44.282Z_

### Affected

* Apache Unomi from unspecified before 1.5.2


### Description

It is possible to inject malicious OGNL or MVEL scripts into the /context.json public endpoint. This was partially fixed in 1.5.1 but a new attack vector was found. In Apache Unomi version 1.5.2 scripts are now completely filtered from the input. It is highly recommended to upgrade to the latest available version of the 1.5.x release to fix this problem.

### References
* http://unomi.apache.org./security/cve-2020-13942.txt
