---
title: Apache BuildStream security advisories
description: Security information for Apache BuildStream
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache BuildStream? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=BuildStream).

# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## symlink following via plugin API ## { #CVE-2026-111600 }

CVE-2026-111600 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111600) [\[CVE json\]](./CVE-2026-111600.cve.json) [\[OSV json\]](./CVE-2026-111600.osv.json)



_Last updated: 2026-11-24T11:41:28.657Z_

### Affected

* Apache BuildStream through 2.8.1


### Description

<p>UNIX symbolic link (symlink) following vulnerability in Apache BuildStream allows source plugins to inadvertently read or write files on the host, with the privileges of the user running BuildStream, via symlinks from malicious or compromised source archives or respositories, as part of source fetching.<br><br>The impact of this issue is mitigated by:</p><ul><li>BuildStream projects should only use trusted sources in their elements as otherwise the build output can also not be trusted</li><li>None of the source plugins in the buildstream, buildstream-plugins or buildstream-plugins-community repositories use the vulnerable&nbsp;`open_file`&nbsp;method</li></ul>This issue affects Apache BuildStream: through 2.8.1.<br><br>Users are recommended to upgrade to version 2.8.2, which fixes the issue.<p></p>

### References
* https://lists.apache.org/thread.html/ogklnxxl2toqx75o7y0ccqxmt8lxkf01


### Credits
* CyberLeo (reporter)


## path traversal via unvalidated CAS Directory ## { #CVE-2026-104813 }

CVE-2026-104813 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-104813) [\[CVE json\]](./CVE-2026-104813.cve.json) [\[OSV json\]](./CVE-2026-104813.osv.json)



_Last updated: 2026-11-24T11:41:00.616Z_

### Affected

* Apache BuildStream through 2.8.1


### Description

<p>Improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Apache BuildStream allows malicious or compromised artifact or execution servers to write files on the host, with the privileges of the user running BuildStream, as part of `bst artifact checkout`.<br><br>The impact of this issue is mitigated by:</p><ul><li>BuildStream projects should only use trusted servers for remote cache and remote execution as otherwise the build output can also not be trusted</li></ul>This issue affects Apache BuildStream: through 2.8.1.<br>Users are recommended to upgrade to version 2.8.2, which fixes the issue.<p></p>

### References
* https://lists.apache.org/thread.html/7l4mswynvvf3z9jp43kyky2zh23y98tt


### Credits
* MopMonk AI (finder)


## tar source extraction escape ## { #CVE-2026-82331 }

CVE-2026-82331 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82331) [\[CVE json\]](./CVE-2026-82331.cve.json) [\[OSV json\]](./CVE-2026-82331.osv.json)



_Last updated: 2026-10-05T12:06:14.531Z_

### Affected

* Apache BuildStream through 2.8.0


### Description

Improper link resolution before file access ('link following') vulnerability in the `tar` source plugin of Apache BuildStream running on Python &lt; 3.12 allows malicious source tarballs to write files on the host, with the privileges of the user running BuildStream, via symlinks as part of source fetching.<br><div>The impact of this issue is mitigated by:</div>* BuildStream projects should only use trusted sources in their elements as otherwise the build output can also not be trusted<br>* Tracking a source tarball pins its SHA256 hash, which prevents MITM attacks of users that are fetching an already tracked project<br>* When running on Python &gt;= 3.12, BuildStream &gt;= 2.3.0 already makes use of the Python `tarfile` filter functionality, which blocks the symlink escape<br><br>Users are recommended to upgrade to version 2.8.1, which fixes this issue.

### References
* https://lists.apache.org/thread/9b342631x7bvtyg0pq7zgywtl2cmy34v


### Credits
* Gjoko Krstic of Zero Science Lab (finder)
