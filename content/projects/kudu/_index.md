---
title: Apache Kudu security advisories
description: Security information for Apache Kudu
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Kudu? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Kudu).

You can read more about the security policy on:

- [Apache Kudu security model](https://github.com/apache/kudu/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Deprecated range predicate OOB read. ## { #CVE-2026-132129 }

CVE-2026-132129 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132129) [\[CVE json\]](./CVE-2026-132129.cve.json) [\[OSV json\]](./CVE-2026-132129.osv.json)



_Last updated: 2026-11-30T14:05:17.857Z_

### Affected

* Apache Kudu before 1.17.2
* Apache Kudu from 1.18.0 before 1.18.2


### Description

Passing a different column type while using deprecated range predicates, allow OOB read of any memory address. Users should update to 1.17.2 or 1.18.2<br>

### References
* https://lists.apache.org/thread/lnj6xlwvwno6zrqxocsyszsfdxd76fm2


### Credits
* mythos security scan. (finder)
