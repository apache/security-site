---
title: Apache Ozone security advisories
description: Security information for Apache Ozone
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Ozone? Send your report to the [Apache Ozone Security Team](mailto:security@ozone.apache.org?subject=Ozone).

You can read more about the security policy on:

- [Apache Ozone security model](https://github.com/apache/ozone/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Missing Authorization on some Ozone Recon endpoints ## { #CVE-2026-55109 }

CVE-2026-55109 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55109) [\[CVE json\]](./CVE-2026-55109.cve.json) [\[OSV json\]](./CVE-2026-55109.osv.json)



_Last updated: 2026-12-04T20:34:08.318Z_

### Affected

* Apache Ozone from 2.0.0 before 2.0.1
* Apache Ozone from 2.1.0 before 2.1.2


### Description

<p>Missing Authorization vulnerability in Apache Ozone Recon.</p><span>Recon exposes a state-changing administrative endpoint, PUT /api/v1/datanodes/remove, to <span>any authenticated but non-administrative user.</span></span><br><p>This issue affects Apache Ozone: 2.0.0, from 2.1.0 through 2.1.1.</p><p>Users are recommended to upgrade to version <span>2.1.2, 2.2.0 or later</span>, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/1l0vnp86zq8p84w6oby5rgb61jynjpbc


### Credits
* tonghuaroot (reporter)


## Improper authentication when generating S3 secrets ## { #CVE-2024-45106 }

CVE-2024-45106 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45106) [\[CVE json\]](./CVE-2024-45106.cve.json) [\[OSV json\]](./CVE-2024-45106.osv.json)



_Last updated: 2024-12-03T09:06:21.271Z_

### Affected

* Apache Ozone at 1.4.0


### Description

Improper authentication of an HTTP endpoint in the S3 Gateway of Apache Ozone 1.4.0 allows any authenticated Kerberos user to revoke and regenerate the S3 secrets of any other user. This is only possible if:<br><ul><li><tt>ozone.s3g.secret.http.enabled</tt> is set to <tt>true</tt>. The default value of this configuration is <tt>false</tt>.</li><li>The user configured in <tt>ozone.s3g.kerberos.principal</tt> is also configured in <tt>ozone.s3.administrators</tt> or <tt>ozone.administrators</tt>.</li></ul>Users are recommended to upgrade to Apache Ozone version 1.4.1 which disables the affected endpoint.<br>

### References
* https://lists.apache.org/thread/rylnxwttp004kvotpk9j158vb238pfkm


### Credits
* Ethan Rose (reporter)
* Ivan Zlenko (remediation developer)


## Missing mutual TLS authentication in one of the service internal Ozone Storage Container Manager endpoints ## { #CVE-2023-39196 }

CVE-2023-39196 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-39196) [\[CVE json\]](./CVE-2023-39196.cve.json) [\[OSV json\]](./CVE-2023-39196.osv.json)



_Last updated: 2024-02-07T12:56:26.948Z_

### Affected

* Apache Ozone from 1.2.0 through 1.3.0


### Description

Improper Authentication vulnerability in Apache Ozone.<br><br>The vulnerability allows an attacker to download metadata internal to the Storage Container Manager service without proper authentication.<br>The attacker is not allowed to do any modification within the Ozone Storage Container Manager service using this vulnerability.<br>The accessible metadata does not contain sensitive information that can be used to exploit the system later on, and the accessible data does not make it possible to gain access to actual user data within Ozone.<br><p>This issue affects Apache Ozone: 1.2.0 and subsequent releases up until 1.3.0.</p><p>Users are recommended to upgrade to version 1.4.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/o96ct5t7kj5cgrmmfc6756m931t08nky


## Unauthenticated access to Ozone Recon HTTP endpoints ## { #CVE-2021-41532 }

CVE-2021-41532 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-41532) [\[CVE json\]](./CVE-2021-41532.cve.json) [\[OSV json\]](./CVE-2021-41532.osv.json)



_Last updated: 2021-11-19T09:13:58.824Z_

### Affected

* Apache Ozone from Everglades (1.1.0) through 1.1.0


### Description

In Apache Ozone before 1.2.0, Recon HTTP endpoints provide access to OM, SCM and Datanode metadata. Due to a bug, any unauthenticated user can access the data from these endpoints.

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3Ce0bc6598-9669-b897-fc28-de8a896e36aa%40apache.org%3E


### Credits
* Apache Ozone would like to thank Ethan Rose for reporting this issue.


## Owners of the S3 tokens are not validated ## { #CVE-2021-39236 }

CVE-2021-39236 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39236) [\[CVE json\]](./CVE-2021-39236.cve.json) [\[OSV json\]](./CVE-2021-39236.osv.json)



_Last updated: 2021-11-19T09:13:11.634Z_

### Affected

* Apache Ozone from 1.0 through 1.0


### Description

In Apache Ozone before 1.2.0, Authenticated users with valid Ozone S3 credentials can create specific OM requests, impersonating any other user. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C0fd74baa-88a0-39a2-8f3a-b982acb25d5a%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Access mode of block tokens are not enforced ## { #CVE-2021-39235 }

CVE-2021-39235 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39235) [\[CVE json\]](./CVE-2021-39235.cve.json) [\[OSV json\]](./CVE-2021-39235.osv.json)



_Last updated: 2021-11-19T09:11:44.999Z_

### Affected

* Apache Ozone from 1.0 through 1.0


### Description

In Apache Ozone before 1.2.0, Ozone Datanode doesn't check the access mode parameter of the block token. Authenticated users with valid READ block token can do any write operation on the same block. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C93f88246-4320-7423-0dac-ec7a07f47455%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Raw block data can be read bypassing ACL/authorization ## { #CVE-2021-39234 }

CVE-2021-39234 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39234) [\[CVE json\]](./CVE-2021-39234.cve.json) [\[OSV json\]](./CVE-2021-39234.osv.json)



_Last updated: 2021-11-19T09:10:52.636Z_

### Affected

* Apache Ozone from 1.1 through 1.1


### Description

In Apache Ozone versions prior to 1.2.0, Authenticated users knowing the ID of an existing block can craft specific request allowing access those blocks, bypassing other security checks like ACL. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C97d65498-7f8c-366f-1bea-5a74b6378f0d%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Container-related datanode operations can be called without authorization ## { #CVE-2021-39233 }

CVE-2021-39233 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39233) [\[CVE json\]](./CVE-2021-39233.cve.json) [\[OSV json\]](./CVE-2021-39233.osv.json)



_Last updated: 2021-11-19T09:10:07.173Z_

### Affected

* Apache Ozone from 1.1 through 1.1


### Description

In Apache Ozone versions prior to 1.2.0, Container related Datanode requests of Ozone Datanode were not properly authorized and can be called by any client. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C394a9a73-44dd-b5db-84d8-607c3226eb00%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Missing admin check for SCM related admin commands ## { #CVE-2021-39232 }

CVE-2021-39232 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39232) [\[CVE json\]](./CVE-2021-39232.cve.json) [\[OSV json\]](./CVE-2021-39232.osv.json)



_Last updated: 2021-11-19T09:09:30.310Z_

### Affected

* Apache Ozone from 1.0 through 1.0


### Description

In Apache Ozone versions prior to 1.2.0, certain admin related SCM commands can be executed by any authenticated users, not just by admins. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C3c30a7f2-13a4-345e-6c8a-c23a2b937041%40apache.org%3E


### Credits
*     Apache Ozone would like to thank Wei-Chiu Chuang for reporting this issue.


## Missing authentication/authorization on internal RPC endpoints ## { #CVE-2021-39231 }

CVE-2021-39231 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39231) [\[CVE json\]](./CVE-2021-39231.cve.json) [\[OSV json\]](./CVE-2021-39231.osv.json)



_Last updated: 2021-11-19T09:07:59.940Z_

### Affected

* Apache Ozone from 1.0 through 1.0


### Description

In Apache Ozone versions prior to 1.2.0, Various internal server-to-server RPC endpoints are available for connections, making it possible for an attacker to download raw data from Datanode and Ozone manager and modify Ratis replication configuration. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C110cd117-75ed-364b-cd38-3effd20f2183%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Original block tokens are persisted and can be retrieved ## { #CVE-2021-36372 }

CVE-2021-36372 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-36372) [\[CVE json\]](./CVE-2021-36372.cve.json) [\[OSV json\]](./CVE-2021-36372.osv.json)



_Last updated: 2024-01-31T09:17:30.555Z_

### Affected

* Apache Ozone from 1.1 through 1.1


### Description

In Apache Ozone versions prior to 1.2.0, Initially generated block tokens are persisted to the metadata database and can be retrieved with authenticated users with permission to the key. Authenticated users may use them even after access is revoked. 

### References
* https://mail-archives.apache.org/mod_mbox/ozone-dev/202111.mbox/%3C5029c1ac-4685-8492-e3cb-ab48c5c370cf%40apache.org%3E


### Credits
* Apache Ozone would like to thank Marton Elek for reporting this issue.


## Ozone S3 Gateway allows bucket and key access to non authenticated users  ## { #CVE-2020-17517 }

CVE-2020-17517 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17517) [\[CVE json\]](./CVE-2020-17517.cve.json) [\[OSV json\]](./CVE-2020-17517.osv.json)



_Last updated: 2021-04-27T16:36:35.505Z_

### Affected

* Apache Ozone from Apache Ozone through 1.0.0


### Description

The S3 buckets and keys in a secure Apache Ozone Cluster must be inaccessible to anonymous access by default. The current security vulnerability allows access to keys and buckets through a curl command or an unauthenticated HTTP request. This enables unauthorized access to buckets and keys thereby exposing data to anonymous clients or users.  This affected Apache Ozone prior to the 1.1.0 release.


### References
* https://lists.apache.org/thread.html/rdd59a176b32c63f7fc0865428bf9bbc69297fa17f6130c80c25869aa%40%3Cdev.ozone.apache.org%3E


### Credits
* Apache Ozone would like to thank Kota Uenishi for reporting this issue.
