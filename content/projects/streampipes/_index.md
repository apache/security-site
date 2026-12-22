---
title: Apache StreamPipes security advisories
description: Security information for Apache StreamPipes
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache StreamPipes? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=StreamPipes).

You can read more about the security policy on:

- [Apache StreamPipes security model](https://github.com/apache/streampipes/blob/dev/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Missing privilege check allows deletion of shared pipeline element templates ## { #CVE-2026-129460 }

CVE-2026-129460 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129460) [\[CVE json\]](./CVE-2026-129460.cve.json) [\[OSV json\]](./CVE-2026-129460.osv.json)



_Last updated: 2026-12-14T12:44:15.580Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Missing Authorization in Apache StreamPipes allows authenticated users without pipeline-write or adapter-write privileges to delete shared pipeline element templates by identifier. Templates are intentionally shared resources, but their deletion lacked the general privilege gate used for other template-management operations.&nbsp;<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue.

### References
* https://lists.apache.org/thread/0g2qvczhlmdr6f0x7p6lh8zhy58c2wol


### Credits
* Alex Palinkash (finder)
* Omar Mousa – Red Team Member at ZeroOne (finder)
* Yousef Mallouh  –  Red Team Member at ZeroOne (finder)


## Missing authorization exposes data-lake pipeline metadata ## { #CVE-2026-129459 }

CVE-2026-129459 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129459) [\[CVE json\]](./CVE-2026-129459.cve.json) [\[OSV json\]](./CVE-2026-129459.osv.json)



_Last updated: 2026-12-14T12:43:41.358Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Missing Authorization in Apache StreamPipes allows an authenticated user to retrieve pipeline metadata associated with a data-lake measurement without the intended resource permissions. A legacy single-item endpoint searches pipeline metadata across users and matches the measurement name without enforcing the supplied pipeline identifier. Exposed information includes pipeline identifiers, names and event schemas.<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue.

### References
* https://lists.apache.org/thread/gw0cg57f24yd66hxgwoqnq2t6pg1552m


### Credits
* Mayssare Amakhtari (GitHub: cy3erm) (finder)


## Incorrect authorization allows modification of another user's adapter ## { #CVE-2026-129458 }

CVE-2026-129458 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129458) [\[CVE json\]](./CVE-2026-129458.cve.json) [\[OSV json\]](./CVE-2026-129458.osv.json)



_Last updated: 2026-12-14T12:32:45.511Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Incorrect Authorization in Apache StreamPipes allows an authenticated user with adapter-write privileges to modify another user's adapter. The update endpoint checks access using a stream identifier supplied in the request, while updating the adapter identified independently in the same request. A caller able to supply the target adapter identifiers can substitute a permitted stream identifier and bypass the intended object-level check.&nbsp;<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue.

### References
* https://lists.apache.org/thread.html/vl0svl1rhwll5df4sssg0b2zpj3gqo42


### Credits
* Aleksandar Djordjevic (finder)
* NguyenManhCuong (finder)


## Missing object-level authorization exposes pipeline status messages ## { #CVE-2026-129457 }

CVE-2026-129457 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129457) [\[CVE json\]](./CVE-2026-129457.cve.json) [\[OSV json\]](./CVE-2026-129457.osv.json)



_Last updated: 2026-12-14T12:17:46.748Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Incorrect Authorization in Apache StreamPipes allows an authenticated user with pipeline-read privileges to retrieve recent status messages for a pipeline they are not permitted to access, if its identifier is known. The status endpoint checks the general privilege but omits the pipeline-specific permission check. <br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue.

### References
* https://lists.apache.org/thread.html/bd9mgs14vkt62oyn174dfc7vqz9pg62m


### Credits
* Mayssare Amakhtari (GitHub: cy3erm) (finder)
* Yousef Mallouh  –  Red Team Member at ZeroOne (finder)
* Omar Mousa – Red Team Member at ZeroOne (finder)


## Deserialization of untrusted data in the OAuth login cookie ## { #CVE-2026-105940 }

CVE-2026-105940 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-105940) [\[CVE json\]](./CVE-2026-105940.cve.json) [\[OSV json\]](./CVE-2026-105940.osv.json)



_Last updated: 2026-12-14T12:33:23.318Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

<p>Deserialization of untrusted data vulnerability in Apache StreamPipes.</p><p>With OAuth login enabled, unauthenticated attackers can trigger Java deserialization of a crafted cookie, leading to denial of service and server-side request forgery.</p><p>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.</p><p>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/smkswd6pzvlx0vz8n9vk7ybzv1qv3pof


### Credits
* Aleksandar Djordjevic (reporter)
* Han, JunGyu (reporter)


## Improper neutralization of column and filter identifiers in data explorer queries ## { #CVE-2026-104987 }

CVE-2026-104987 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-104987) [\[CVE json\]](./CVE-2026-104987.cve.json) [\[OSV json\]](./CVE-2026-104987.osv.json)



_Last updated: 2026-12-14T12:35:03.826Z_

### Affected

* Apache StreamPipes from 0.90.0 before 0.99.0


### Description

<div>Improper Neutralization of Special Elements in Data Query Logic vulnerability in Apache StreamPipes.</div><div><br></div><div>This issue affects Apache StreamPipes: from 0.90.0 before 0.99.0.</div><div><br></div><div>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</div>

### References
* https://lists.apache.org/thread.html/ys4o5o13ro5v2z37d5zwprbv4bmom988


### Credits
* Aleksandar Djordjevic (finder)


## Missing Authorization vulnerability in the pipeline element REST API ## { #CVE-2026-103874 }

CVE-2026-103874 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103874) [\[CVE json\]](./CVE-2026-103874.cve.json) [\[OSV json\]](./CVE-2026-103874.osv.json)



_Last updated: 2026-12-14T12:35:16.179Z_

### Affected

* Apache StreamPipes from 0.95.0 before 0.99.0


### Description

<div>Missing Authorization vulnerability in the pipeline element REST API of Apache StreamPipes.</div><div><br></div><div>An authenticated user with the general privilege to read or write pipeline elements, but without permission on a specific data stream, data processor or data sink, can read, modify or delete that element by addressing it by its id.</div><div><br></div><div>This issue affects Apache StreamPipes: from 0.95.0 before 0.99.0.</div><div><br></div><div>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</div>

### References
* https://lists.apache.org/thread.html/2kh3ww126yl2ksks501sw0zqy9wctvcs


### Credits
* Arpit Jain, GitHub handle arpitjain099 (finder)


## Missing pipeline privilege check in compact adapter creation ## { #CVE-2026-103240 }

CVE-2026-103240 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103240) [\[CVE json\]](./CVE-2026-103240.cve.json) [\[OSV json\]](./CVE-2026-103240.osv.json)



_Last updated: 2026-12-14T12:35:32.412Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Missing Authorization vulnerability in the compact adapter API of Apache StreamPipes.<br><br>An authenticated user with the privilege to create adapters, but without the privilege to manage pipelines, can create and start a pipeline by requesting that the adapter's data be persisted.<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue.

### References
* https://lists.apache.org/thread.html/tvkkqwypg2q2jq3xw98mc3v94l1lny8h


### Credits
* Mohamed Reguigui (https://github.com/ReguiguiMohamed) (reporter)


## OAuth login does not check for conflicts with existing accounts ## { #CVE-2026-102482 }

CVE-2026-102482 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-102482) [\[CVE json\]](./CVE-2026-102482.cve.json) [\[OSV json\]](./CVE-2026-102482.osv.json)



_Last updated: 2026-12-14T12:35:42.930Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

When OAuth login is enabled, accounts provisioned from identity provider claims were not checked for conflicts with existing accounts.<br>A user of the configured identity provider could be authenticated as an existing account.<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the issue. Administrators should also check for duplicate accounts with the same username.

### References
* https://lists.apache.org/thread.html/03o0rhbqlkxfvnm32j3dpo54gxh53g4q


### Credits
* Aleksandar Djordjevic (reporter)


## Privilege escalation via role and privilege management endpoints ## { #CVE-2026-101297 }

CVE-2026-101297 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101297) [\[CVE json\]](./CVE-2026-101297.cve.json) [\[OSV json\]](./CVE-2026-101297.osv.json)



_Last updated: 2026-12-14T12:36:04.465Z_

### Affected

* Apache StreamPipes from 0.97.0 before 0.99.0


### Description

Missing Authorization vulnerability in Apache StreamPipes.<br><br>The REST endpoints for managing roles and privileges did not enforce<br>the intended administrator-only authorization check.&nbsp;<br><br>This issue affects Apache StreamPipes: from 0.97.0 before 0.99.0.<br><br>Users are recommended to upgrade to version 0.99.0, which fixes the<br>issue.

### References
* https://lists.apache.org/thread.html/v1kogcjkyfzswqy09tr8d1h6d9pl56b1


### Credits
* Aleksandar Djordjevic (finder)


## Missing object-level authorization for Data Lake measurement writes ## { #CVE-2026-63049 }

CVE-2026-63049 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63049) [\[CVE json\]](./CVE-2026-63049.cve.json) [\[OSV json\]](./CVE-2026-63049.osv.json)



_Last updated: 2026-12-14T12:36:17.152Z_

### Affected

* Apache StreamPipes from 0.98.0 before 0.99.0


### Description

<p></p><div>Missing object-level authorization vulnerability in Apache StreamPipes Data Lake measurement writes allows an authenticated user with dataset write privileges to write data into measurements they do not have access to.</div><div><br></div><div>This issue affects Apache StreamPipes: from 0.98.0 before 0.99.0.&nbsp;</div><div><br></div><div>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</div><p></p>

### References
* https://lists.apache.org/thread.html/7s1dpo7hgsgh80ly2crq3pf23vd1t2rx


### Credits
* George Chen (reporter)


## Missing authorization checks allow low-privilege REST access ## { #CVE-2026-59699 }

CVE-2026-59699 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59699) [\[CVE json\]](./CVE-2026-59699.cve.json) [\[OSV json\]](./CVE-2026-59699.osv.json)



_Last updated: 2026-12-14T12:36:27.689Z_

### Affected

* Apache StreamPipes from 0.93.0 through 0.98.0


### Description

<p>Apache StreamPipes hardens method-level authorization checks on several REST resources. These allowed an authenticated low-privilege user to access operations, including function registry, mail, and shared template endpoints, that should require stronger authorization.</p><p>This issue affects Apache StreamPipes: from through 0.98.0.</p><p>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o48kvphrozgmqpgllmg40crcjfpj634


### Credits
* Santosh Kumar Puppala (GitHub https://github.com/Santoshkumarpuppala) (finder)


## Non-admin users can trigger system reset ## { #CVE-2026-53443 }

CVE-2026-53443 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53443) [\[CVE json\]](./CVE-2026-53443.cve.json) [\[OSV json\]](./CVE-2026-53443.osv.json)



_Last updated: 2026-12-14T12:33:05.563Z_

### Affected

* Apache StreamPipes from 0.69.0 through 0.98.0


### Description

<p><span>Non-admin users can trigger system reset</span>&nbsp;via the API.</p><p>This issue affects Apache StreamPipes: from 0.69.0 through 0.98.0.</p><p>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/3pnfnqnkvzdhc7g0ody0hlj7s7xpk365


### Credits
* tonghuaroot (GitHub: tonghuaroot) (finder)


## Data Explorer: InfluxQL Injection via Unsanitized Input ## { #CVE-2026-46742 }

CVE-2026-46742 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46742) [\[CVE json\]](./CVE-2026-46742.cve.json) [\[OSV json\]](./CVE-2026-46742.osv.json)



_Last updated: 2026-12-14T12:32:32.698Z_

### Affected

* Apache StreamPipes from 0.69.0 through 0.98.0


### Description

<p>Improper Neutralization of Special Elements in Data Query Logic vulnerability.</p><p>Authenticated users could exploit a query injection issue in the Apache StreamPipes data explorer, where untrusted REST query parameters were insufficiently neutralized before being incorporated into `GROUP BY` clauses and passed to the downstream query parser.<br></p><p>This issue affects undefined: from 0.69.0 through 0.98.0.</p><p>Users are recommended to upgrade to version 0.99.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/qtvjgfwrkw51gphxp5n3vy59c6pg54oy


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* n0mi1k (finder)


## Leverage of User ID for Privilege Escalation ## { #CVE-2025-47411 }

CVE-2025-47411 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-47411) [\[CVE json\]](./CVE-2025-47411.cve.json) [\[OSV json\]](./CVE-2025-47411.osv.json)



_Last updated: 2026-01-01T16:41:48.353Z_

### Affected

* Apache StreamPipes from 0.69.0 through 0.97.0


### Description

<div>A user with a legitimate non-administrator account can exploit a vulnerability in the user ID creation mechanism in Apache StreamPipes that allows them to swap the username of an existing user with that of an administrator.&nbsp;</div><div>This vulnerability allows an attacker to gain administrative control over the application by manipulating JWT tokens, which can lead to data tampering, unauthorized access and other security issues.</div><div></div><div><br></div><div><p>This issue affects Apache StreamPipes: through 0.97.0.</p><p>Users are recommended to upgrade to version 0.98.0, which fixes the issue.</p></div>

### References
* https://lists.apache.org/thread/lngko4ht2ok3o0rk9h0clgm4kb0lmt36


### Credits
* darren.xuan@mantelgroup.com.au (finder)


## Possibility of SSRF in pipeline element installation process ## { #CVE-2024-31979 }

CVE-2024-31979 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-31979) [\[CVE json\]](./CVE-2024-31979.cve.json) [\[OSV json\]](./CVE-2024-31979.osv.json)



_Last updated: 2024-07-17T09:03:15.953Z_

### Affected

* Apache StreamPipes through 0.93.0


### Description

Server-Side Request Forgery (SSRF) vulnerability in Apache StreamPipes during installation process of pipeline elements.<br>Previously, StreamPipes allowed users to configure custom endpoints from which to install additional pipeline elements. <br>These endpoints were not properly validated, allowing an attacker to get StreamPipes to send an HTTP GET request to an arbitrary address.<br><p>This issue affects Apache StreamPipes: through 0.93.0.</p><p>Users are recommended to upgrade to version 0.95.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/8lryp3bxnby9kmk13odkz2jbfdjfvf0y


### Credits
* L0ne1y (finder)


## Potential remote code execution (RCE) via file upload ## { #CVE-2024-31411 }

CVE-2024-31411 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-31411) [\[CVE json\]](./CVE-2024-31411.cve.json) [\[OSV json\]](./CVE-2024-31411.osv.json)



_Last updated: 2024-07-17T09:22:06.439Z_

### Affected

* Apache StreamPipes through 0.93.0


### Description

Unrestricted Upload of File with dangerous type vulnerability in Apache StreamPipes.<br>Such a dangerous type might be an executable file that may lead to a remote code execution (RCE).<br>The unrestricted upload is only possible for authenticated and authorized users.<br><p>This issue affects Apache StreamPipes: through 0.93.0.</p><p>Users are recommended to upgrade to version 0.95.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/b0657okbwzg5xxs11hphvc9qrd9s70mt


### Credits
* L0ne1y (finder)


## Potential creation of multiple identical accounts ## { #CVE-2024-30471 }

CVE-2024-30471 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-30471) [\[CVE json\]](./CVE-2024-30471.cve.json) [\[OSV json\]](./CVE-2024-30471.osv.json)



_Last updated: 2024-07-17T09:01:50.452Z_

### Affected

* Apache StreamPipes through 0.93.0


### Description

Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability in Apache StreamPipes in user self-registration.<br>This allows an attacker to potentially request the creation of multiple accounts with the same email address until the email address is registered, creating many identical users and corrupting StreamPipe's user management.<br><p>This issue affects Apache StreamPipes: through 0.93.0.</p><p>Users are recommended to upgrade to version 0.95.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/8yodrmohgcybq900or3d4hc1msl230fr


### Credits
* TonyNT from VNPT-NET (finder)


## Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) in Recovery Token Generation ## { #CVE-2024-29868 }

CVE-2024-29868 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-29868) [\[CVE json\]](./CVE-2024-29868.cve.json) [\[OSV json\]](./CVE-2024-29868.osv.json)



_Last updated: 2024-06-24T09:59:38.377Z_

### Affected

* Apache StreamPipes from 0.69.0 through 0.93.0
* Apache StreamPipes from 0.69.0 through 0.93.0


### Description

Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) vulnerability in Apache StreamPipes&nbsp;<span style="background-color: rgb(255, 255, 255);">user self-registration and password recovery mechanism</span>.<br>This allows an attacker to guess the recovery token in a reasonable time and thereby to take over the attacked user's account.<br><p>This issue affects Apache StreamPipes: from 0.69.0 through 0.93.0.</p><p>Users are recommended to upgrade to version 0.95.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/g7t7zctvq2fysrw1x17flnc12592nhx7


### Credits
* Alessandro Albani, Digital Security Division Var Group (finder)


## Resources Permission Escalation ## { #CVE-2024-24778 }

CVE-2024-24778 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-24778) [\[CVE json\]](./CVE-2024-24778.cve.json) [\[OSV json\]](./CVE-2024-24778.osv.json)



_Last updated: 2025-03-03T10:37:02.610Z_

### Affected

* Apache StreamPipes through 0.95.1


### Description

<div></div><div></div><p>Improper privilege management in a REST interface allowed registered users to access unauthorized resources if the resource ID was know. </p><div></div><div></div><p>This issue affects Apache StreamPipes: through 0.95.1.</p><p>Users are recommended to upgrade to version 0.97.0 which fixes the issue.</p>

### References
* https://lists.apache.org/thread/j14w6wghlwwrgfgc6hoz9f94fwxtlgzh


## Privilege escalation through non-admin user ## { #CVE-2023-31469 }

CVE-2023-31469 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-31469) [\[CVE json\]](./CVE-2023-31469.cve.json) [\[OSV json\]](./CVE-2023-31469.osv.json)



_Last updated: 2023-06-23T07:07:40.534Z_

### Affected

* Apache StreamPipes from 0.69.0 through 0.91.0


### Description



A REST interface in Apache StreamPipes (versions 0.69.0 to 0.91.0) <span style="background-color: rgb(255, 255, 255);">was not properly restricted to admin-only access. This </span>allowed a non-admin user with valid login credentials to elevate privileges beyond the initially assigned roles.<br>The issue is resolved by upgrading to StreamPipes 0.92.0.



### References
* https://lists.apache.org/thread/c4y8kf9bzpf36v4bottfmd8tc9cxo19m


### Credits
* Xun Bai, LJQC Open Source Security Institute (finder)
