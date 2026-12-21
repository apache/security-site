---
title: Apache Iggy (Incubating) security advisories
description: Security information for Apache Iggy (Incubating)
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Iggy (Incubating)? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Iggy%20%28Incubating%29).

You can read more about the security policy on:

- [Apache Iggy (Incubating) security model](https://github.com/apache/iggy/blob/master/SECURITY.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Go TCP client creates personal access tokens that outlive the requested expiry ## { #CVE-2026-132079 }

CVE-2026-132079 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132079) [\[CVE json\]](./CVE-2026-132079.cve.json) [\[OSV json\]](./CVE-2026-132079.osv.json)



_Last updated: 2026-11-18T11:57:47.095Z_

### Affected

* Apache Iggy Go SDK from 0.5.0 before 0.10.0


### Description

<div>Insufficient Session Expiration vulnerability in the Apache Iggy Go SDK. The TCP client method CreatePersonalAccessToken wrote the 32-bit expiry into the upper half of the 64-bit expiry field that the server reads. The server read a nonzero expiry as 2^32 times the requested value. A token created through the Go TCP client therefore stayed valid about four billion times longer than the caller asked for.</div><div>This issue affects Apache Iggy Go SDK: from 0.5.0 before 0.10.0.</div><div>Users are recommended to upgrade to version 0.10.0, which fixes the issue. Tokens that an earlier version created keep their long expiry on the server. Delete those tokens and create new ones.</div>

### References
* https://github.com/apache/iggy/pull/4615
* https://lists.apache.org/thread/16fhwkppm51x1vqr3kxo551qx2w5zpkg


### Credits
* Goutam Adwant (finder)


## Log snapshot exposes the generated root password ## { #CVE-2026-118493 }

CVE-2026-118493 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118493) [\[CVE json\]](./CVE-2026-118493.cve.json) [\[OSV json\]](./CVE-2026-118493.osv.json)



_Last updated: 2026-11-18T11:54:47.844Z_

### Affected

* Apache Iggy from 0.9.0 before 0.10.0


### Description

<div>Insertion of Sensitive Information into Log File vulnerability in the Apache Iggy server. If Apache Iggy 0.9.0 started without IGGY_ROOT_USERNAME and IGGY_ROOT_PASSWORD, it generated a root password and wrote it to the server log file, which is enabled by default. The system snapshot command (GetSnapshot on the binary transports and POST /snapshot on HTTP) let a user with only the read_servers permission download the server log files. That user could read the generated root password and log in as root.</div><div>This issue affects Apache Iggy: 0.9.0.</div><div>Users are recommended to upgrade to version 0.10.0, which fixes the issue. Version 0.10.0 never generates a root password, and the snapshot requires the manage_servers permission. If a 0.9.0 server generated its root password, change that password.</div>

### References
* https://github.com/apache/iggy/pull/4585
* https://lists.apache.org/thread/zcdflk6ztljfqgw8tfqvgrg0m9n0bxkk


### Credits
* MUTED CYBERSECURITY S.L. (finder)


## Deleted user's HTTP token authenticates as the account that reuses its user ID ## { #CVE-2026-110513 }

CVE-2026-110513 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110513) [\[CVE json\]](./CVE-2026-110513.cve.json) [\[OSV json\]](./CVE-2026-110513.osv.json)



_Last updated: 2026-11-18T11:08:27.874Z_

### Affected

* Apache Iggy through 0.9.0


### Description

<div>Insufficient Session Expiration vulnerability in the Apache Iggy server HTTP transport. A self-issued JSON Web Token (JWT) identified the user only by numeric user ID, and a new user takes the lowest free ID. After an administrator deleted a user, that user's unexpired token, or a token refreshed from it while the ID was free, authenticated as the next account created with that ID and had that account's permissions. Only deployments with HTTP enabled are affected.</div><div>This issue affects Apache Iggy: through 0.9.0.</div><div>Users are recommended to upgrade to version 0.10.0, which fixes the issue.</div>

### References
* https://github.com/apache/iggy/pull/4550
* https://lists.apache.org/thread/4gz17yzdz1751fdszhl76fp9or5l1t6v


### Credits
* hataehoon (finder)


## Snapshot API missing authorization ## { #CVE-2026-58320 }

CVE-2026-58320 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58320) [\[CVE json\]](./CVE-2026-58320.cve.json) [\[OSV json\]](./CVE-2026-58320.osv.json)



_Last updated: 2026-11-18T11:08:08.546Z_

### Affected

* Apache Iggy before 0.9.0


### Description

<div>Missing Authorization vulnerability in the Apache Iggy server. The system snapshot command (GetSnapshot on the binary transports and POST /snapshot on HTTP) checked only that the caller was logged in, not the read_servers or manage_servers permission. Any authenticated user, including a user with no permissions, could download a diagnostic archive with the server log files, the host process list, a file system listing and the runtime server configuration. The runtime configuration contains the HTTP JWT signing secret and the message encryption key when they are set in the configuration. If HTTP is enabled, the user could use the signing secret to create tokens for any account, including root.</div><div>This issue affects Apache Iggy: before 0.9.0.</div><div>Users are recommended to upgrade to version 0.10.0, which fixes the issue.</div>

### References
* https://github.com/apache/iggy/pull/3579
* https://lists.apache.org/thread/39ymot2srv5wnopxmfxy28tvzjgcqdnq


### Credits
* 73Lab of Qingteng.cn (finder)
