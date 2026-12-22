---
title: Apache Syncope security advisories
description: Security information for Apache Syncope
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Syncope? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Syncope).

You can read more about the security policy on:

- [Apache Syncope security model](https://syncope.apache.org/docs/reference-guide.html#rest-authorization-summary)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## WA MFA bypass through AuthProfile self-service modification ## { #CVE-2026-154960 }

CVE-2026-154960 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-154960) [\[CVE json\]](./CVE-2026-154960.cve.json) [\[OSV json\]](./CVE-2026-154960.osv.json)



_Last updated: 2026-12-21T11:48:50.547Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>Authenticated users could modify their WA authentication profile through a self-service endpoint to remove previously registered multi-factor authentication devices. An attacker who obtained a user’s password could remove the legitimate MFA device and register their own, bypassing MFA protections configured in WA authentication policies.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/kfo7t6b4z0cvxbcwf12b10p9zr78wxd5


### Credits
* Shinya Murakami (finder)


## Cross-realm resource reassignment via connector change by delegated administrator ## { #CVE-2026-154895 }

CVE-2026-154895 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-154895) [\[CVE json\]](./CVE-2026-154895.cve.json) [\[OSV json\]](./CVE-2026-154895.osv.json)



_Last updated: 2026-12-21T12:00:29.647Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0mod through 4.1.4


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache Syncope.</p><p>A delegated administrator with adequate entitlement for a realm can submit an External Resource update request that references a Connector belonging to another realm. The update request could reassign an ExternalResource to a foreign-realm connector, bypassing Realm-based delegated administration restrictions.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0mod through 4.1.4.</p><p>Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/xmf8szk77ro4qzw9rrdzpcv8nyrpm0b8


### Credits
* Peter Wilfahrt (finder)


## OIDCC4UI Login CSRF due to missing state parameter validation ## { #CVE-2026-152665 }

CVE-2026-152665 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152665) [\[CVE json\]](./CVE-2026-152665.cve.json) [\[OSV json\]](./CVE-2026-152665.osv.json)



_Last updated: 2026-12-21T11:59:54.615Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Cross-Site request forgery (CSRF) vulnerability in Apache Syncope.</p><p>The OIDCC4UI extension does not verify the OAuth/OIDC "state" parameter when processing an authentication callback. An attacker who obtains an authorization code for their own account can trick a victim with an active Syncope UI session into submitting that code, causing the victim's session to be associated with the attacker's identity or pre-populating self-registration with the attacker's attributes.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/9f1skv323g6zq3vgb2v9lnxgkpccmyy7


### Credits
* Liu Chunyan (刘春燕), Fudan University (复旦大学) (finder)


## OIDCC4UI shared client allows cross-request callback URL modification ## { #CVE-2026-152657 }

CVE-2026-152657 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152657) [\[CVE json\]](./CVE-2026-152657.cve.json) [\[OSV json\]](./CVE-2026-152657.osv.json)



_Last updated: 2026-12-21T11:59:24.622Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Unsynchronized access to shared data in a multithreaded context vulnerability in Apache Syncope.</p><p>OpenID Connect (OIDC) C4UI extension reused a shared OIDC client object across requests. That object held a callback URL which was updated for each sign-in or sign-out request. Under concurrent requests, an unauthenticated attacker could race another user's OIDC flow and replace the callback URL being used, causing the OIDC provider to send the victim's authorization response to an attacker-controlled address. Depending on the identity provider's registered redirect URI configuration, this could potentially lead to account compromise.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/y8cp6pm5gwy5kqc2kmd2tplbgqyppb13


### Credits
* Liu Chunyan (刘春燕), Fudan University (复旦大学) (finder)


## Missing realm authorization check in delegation management allows privilege escalation ## { #CVE-2026-152296 }

CVE-2026-152296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152296) [\[CVE json\]](./CVE-2026-152296.cve.json) [\[OSV json\]](./CVE-2026-152296.osv.json)



_Last updated: 2026-12-21T11:58:50.691Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>A delegated administrator with adequate entitlements for a given Realm could create, modify, read or delete a delegation involving a User outside that Realm. By delegating a higher-privileged user's authorities to an account under their control, a lower-privileged administrator could gain permissions they were never meant to have.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/3m4wxxymjqcsk00bw4pfqtpkpltw4365


### Credits
* Yofune Press (finder)


## RCE via Groovy sandbox bypass in implementation management ## { #CVE-2026-152231 }

CVE-2026-152231 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152231) [\[CVE json\]](./CVE-2026-152231.cve.json) [\[OSV json\]](./CVE-2026-152231.osv.json)



_Last updated: 2026-12-21T11:58:18.012Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.</p><p>Some annotations placed on Groovy Implementations are processed directly by the application framework, outside the sandbox.<br>A delegated administrator with adequate entitlements could therefore craft a Groovy implementation that causes the server to execute arbitrary commands with the privileges of the Syncope process, or to read server configuration values. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/swfh054tf7hphhybq4qkbo6yfggt7y87


### Credits
* Yofune Press (finder)


## Incorrect authorization and premature commit in Flowable User Request forms ## { #CVE-2026-152153 }

CVE-2026-152153 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152153) [\[CVE json\]](./CVE-2026-152153.cve.json) [\[OSV json\]](./CVE-2026-152153.osv.json)



_Last updated: 2026-12-21T11:58:06.098Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper cleanup on thrown exception vulnerability in Apache Syncope.</p><p>Syncope mishandles authorization ordering and transaction propagation in the Flowable user request form endpoints.<br>An authenticated low-privileged user can unclaim arbitrary users' or administrators' workflow tasks, and can persist unauthorized workflow-driven user modifications even when authorization checks fail.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/864dnhxo9f5d82s0dcvq2l5777nfph56


### Credits
* Liu Chunyan (刘春燕), Fudan University (复旦大学) (finder)


## Authentication bypass via unvalidated Microsoft Entra JWT audience and validity claims ## { #CVE-2026-152139 }

CVE-2026-152139 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-152139) [\[CVE json\]](./CVE-2026-152139.cve.json) [\[OSV json\]](./CVE-2026-152139.osv.json)



_Last updated: 2026-12-21T11:57:36.043Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper verification of cryptographic signature vulnerability in Apache Syncope.</p><p>Apache Syncope's MSEntraJWTSSOProvider resolves a JWT to the configured internal user even when the token's audience does not include the configured Microsoft Entra application ID or when its iat, nbf, or exp claims are missing or outside the permitted validity period. An attacker possessing a valid Microsoft Entra token issued for another application in the same tenant can authenticate to Syncope as the configured user, access or modify their own account resources, and exercise any delegated entitlements.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/o1cx9pyt58vb3x8krzy9by77x5onqr8p


### Credits
* Liu Chunyan (刘春燕), Fudan University (复旦大学) (finder)


## Improper isolation in ConnId CMD bundle enables Remote Code Execution ## { #CVE-2026-149407 }

CVE-2026-149407 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149407) [\[CVE json\]](./CVE-2026-149407.cve.json) [\[OSV json\]](./CVE-2026-149407.osv.json)



_Last updated: 2026-12-21T12:08:10.908Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

Improper isolation or compartmentalization vulnerability in Apache Syncope.<br><br>Apache Syncope includes the ConnId CMD connector bundle by default. This bundle executes operating-system commands taken from the connector configuration. An administrator with entitlements to create or update connectors can have such a configuration tested without saving it, and so can execute arbitrary commands with the privileges of the Syncope Core process.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.<br>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which no longer include the bundle.<br>On all versions, including after an upgrade, check that the CMD connector bundle JAR file is not present in the configured bundles directory, remove it if it is, and restart all Core instances.

### References
* https://lists.apache.org/thread.html/jy2o8tkp6qcq3wdsb5tjll7mprtpl8cj


## Missing authorization on SRA route list and read endpoints ## { #CVE-2026-146684 }

CVE-2026-146684 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146684) [\[CVE json\]](./CVE-2026-146684.cve.json) [\[OSV json\]](./CVE-2026-146684.osv.json)



_Last updated: 2026-12-21T11:52:25.272Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Missing Authorization vulnerability in Apache Syncope.<br><br>Any authenticated user, including a user with no roles or entitlements, can reach the list and read REST endpoints and obtain all SRA route definitions.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/htoqmmstyporq65j2s52jxyqkqf0vytx


### Credits
* F1Security Team HLML (@HLMLSAMDO) (finder)


## Role creation with an existing key bypasses authorization ## { #CVE-2026-146426 }

CVE-2026-146426 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146426) [\[CVE json\]](./CVE-2026-146426.cve.json) [\[OSV json\]](./CVE-2026-146426.osv.json)



_Last updated: 2026-12-21T11:51:38.049Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>A delegated administrator with entitlements to create roles can also overwrite existing roles by reusing the key of a role that already exists: the create request is accepted and will update the existing role instead of rejecting it. This means the administrator can change the role's permissions without having the separate permission required to edit roles. If the affected role is assigned to that administrator, they can obtain access they were not granted.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/k7ff18f98b8s6sssc9k05bn5tjkqw55p


### Credits
* DenDizirik (finder)


## Delegated administrators can escalate user privileges across realms ## { #CVE-2026-143950 }

CVE-2026-143950 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-143950) [\[CVE json\]](./CVE-2026-143950.cve.json) [\[OSV json\]](./CVE-2026-143950.osv.json)



_Last updated: 2026-12-21T11:51:20.850Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>A delegated administrator whose authority is limited to one realm could assign users to groups, or set managers, belonging to another realm.<br>This could allow the administrator to gain or grant administrative control over users outside the realm they are allowed to manage.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/ck0927lyl0wsr0swdzdg7mgom6n7lb0t


### Credits
* Sunny Raghvendra Singh (finder)
* DenDizirik (finder)


## Delegated administrators can take over client applications and connectors from other realms ## { #CVE-2026-143863 }

CVE-2026-143863 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-143863) [\[CVE json\]](./CVE-2026-143863.cve.json) [\[OSV json\]](./CVE-2026-143863.osv.json)



_Last updated: 2026-12-21T11:50:53.715Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>It was found that, when updating a client application, Syncope did not verify that the item being changed already belonged to a realm the user was allowed to manage.<br>A delegated administrator could therefore move such an item from a realm they do not control into their own realm and then reconfigure it. This could allow unauthorized access to sensitive setting.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/63znrj9lc3v4mx99ldrw5zrszjs36rtt


### Credits
* Sunny Raghvendra Singh (finder)


## User resource passwords exposed through propagation task data ## { #CVE-2026-141352 }

CVE-2026-141352 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141352) [\[CVE json\]](./CVE-2026-141352.cve.json) [\[OSV json\]](./CVE-2026-141352.osv.json)



_Last updated: 2026-12-21T11:50:41.726Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Use of hard-coded cryptographic key vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements could retrieve propagation data containing encrypted passwords. Because the encryption used a publicly known, fixed key from one of third party dependencies, those passwords could be decrypted.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.<br><br>After upgrading, administrators are strongly suggested to purge all existing propagation tasks.</p>

### References
* https://lists.apache.org/thread.html/60smlbgn1mn6omy3lgtv5otqs7p69cst


### Credits
* Alex Palinkash (finder)


## Sensitive information exposure in audit records ## { #CVE-2026-139813 }

CVE-2026-139813 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-139813) [\[CVE json\]](./CVE-2026-139813.cve.json) [\[OSV json\]](./CVE-2026-139813.osv.json)



_Last updated: 2026-12-21T11:50:25.818Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4
* Apache Syncope from 3.0.0-M0 through 3.0.16


### Description

<p>Insertion of sensitive information into log file vulnerability in Apache Syncope.</p><p>Apache Syncope may record credentials, tokens, and MFA secrets in audit records, notifications, or debug logs. Users with access to audit data could obtain sensitive authentication information.<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.<br>Once upgraded, it is indicated, for deployment with audit features enabled for the relevant events, to purge them and have affected users change their password.</p>

### References
* https://lists.apache.org/thread.html/pyftcnghcdqpj3h71hj0rrywpwpnft00


### Credits
* Alex Palinkash (finder)


## Unauthorized disclosure of schema secret keys and realm attributes ## { #CVE-2026-138704 }

CVE-2026-138704 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138704) [\[CVE json\]](./CVE-2026-138704.cve.json) [\[OSV json\]](./CVE-2026-138704.osv.json)



_Last updated: 2026-12-21T11:50:13.249Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4
* Apache Syncope from 3.0.0-M0 through 3.0.16


### Description

<p>An authorization weakness in Apache Syncope allows authenticated users with insufficient privileges to obtain sensitive information through API responses. Unauthorized users may retrieve encrypted-schema secret keys and realm attribute values that should be restricted to authorized administrators.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.<br>Once upgraded, it is strongly suggested, for deployment featuring encrypted schemas used a literal secretKey, to treat the key as disclosed: hence, prepare to rotate it and re-encrypt the values.</p>

### References
* https://lists.apache.org/thread.html/ycro8wc55hgnofv7dxdsy6pkkodd0mkn


### Credits
* Alex Palinkash (finder)


## Groovy sandbox escape via thread creation ## { #CVE-2026-137900 }

CVE-2026-137900 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137900) [\[CVE json\]](./CVE-2026-137900.cve.json) [\[OSV json\]](./CVE-2026-137900.osv.json)



_Last updated: 2026-12-21T11:49:52.036Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper isolation or compartmentalization vulnerability in Apache Syncope.</p><p>The Groovy sandbox used for user-provided Implementations in Apache Syncope did not sufficiently restrict execution primitives. An authenticated user or delegated administrator with adequate privileges could bypass sandbox restrictions — including via reflection helpers, thread creation, Groovy process execution helpers and methods invoked on objects returned from sandboxed code — and execute arbitrary operating-system commands with the privileges of the Syncope server.</p><p>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/m0xvhn8km2dsxqxvyrzroqmml3vzqz3z


### Credits
* Mahfuzul Haque Mridul (finder)
* Alex Palinkash (finder)


## SCIM: JEXL evaluation of PATCH value-path filters causes denial of service ## { #CVE-2026-137654 }

CVE-2026-137654 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137654) [\[CVE json\]](./CVE-2026-137654.cve.json) [\[OSV json\]](./CVE-2026-137654.osv.json)



_Last updated: 2026-12-21T11:49:32.123Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.</p><p>When the SCIM v2 extension is enabled, JEXL expressions supplied in a SCIM PATCH path filter such as emails[].value are evaluated. The filter is converted to JEXL by string replacement and evaluated before the authorization check.<br>A SCIM client with adequate entitlements for the target resource can submit filters containing loops, lambdas or large allocations to occupy Core request threads and heap, resulting in denial of service with a single request per worker thread. JEXL restricted permissions and the empty class loader prevent class access; no code execution was identified.<br><br>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/91o4qs4dfncbx3p6wx0xf2q108m6oryc


### Credits
* Alex Palinkash (finder)


## Persistent Role revocation bypass in JWT authentication ## { #CVE-2026-136896 }

CVE-2026-136896 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136896) [\[CVE json\]](./CVE-2026-136896.cve.json) [\[OSV json\]](./CVE-2026-136896.osv.json)



_Last updated: 2026-12-21T11:48:14.786Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper preservation of permissions vulnerability in Apache Syncope.</p><p>The Apache Syncope JWT authentication system maintains inconsistent authorization states where role revocations do not propagate to existing tokens, allowing users to retain elevated privileges indefinitely through new login or token refresh operations.<br>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.</p>

### References
* https://lists.apache.org/thread.html/n5tb0jndd7gvb0gonzxvz5gw39vcfphn


### Credits
* Alex Palinkash (finder)


## Unauthorized Realm migration via self-update ## { #CVE-2026-135903 }

CVE-2026-135903 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135903) [\[CVE json\]](./CVE-2026-135903.cve.json) [\[OSV json\]](./CVE-2026-135903.osv.json)



_Last updated: 2026-12-21T11:47:58.324Z_

### Affected

* Apache Syncope from 4.0.7 through 4.0.9
* Apache Syncope from 4.1.2 through 4.1.4


### Description

<p>Improper Privilege Management vulnerability in Apache Syncope.</p><p>Self-update endpoint allows any authenticated user to move their identity to an arbitrary Realm without administrative approval.<br><br>This issue affects Apache Syncope: from 4.0.7 through 4.0.9, from 4.1.2 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/26h3zvtdgm9krrjzlhtvtj14s21g32bg


### Credits
* Shinya Murakami (finder)


## Cypher Injection via Improper escaping on Neo4j Persistence ## { #CVE-2026-135104 }

CVE-2026-135104 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135104) [\[CVE json\]](./CVE-2026-135104.cve.json) [\[OSV json\]](./CVE-2026-135104.osv.json)



_Last updated: 2026-12-21T11:47:41.937Z_

### Affected

* Apache Syncope from 4.0.8 through 4.0.9
* Apache Syncope from 4.1.3 through 4.1.4


### Description

<p>Improper neutralization of special elements used in a Cypher query vulnerability in Apache Syncope with Neo4j persistence.</p><p>When a search value ends with a backslash, the character escapes the closing double quote in the generated Cypher query, resulting in an unterminated string literal. This vulnerability can lead to query corruption or potential Cypher injection in Neo4j-backed persistence layers.<br><br>This issue affects Apache Syncope: from 4.0.8 through 4.0.9, from 4.1.3 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/mxwxw5pl1tmskq1x5wpt5jt6yr8q70od


### Credits
* Mansoor Ahmad (wict0rious) (finder)


## Remote code execution via unrestricted UEL expressions in Flowable BPMN ## { #CVE-2026-135064 }

CVE-2026-135064 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135064) [\[CVE json\]](./CVE-2026-135064.cve.json) [\[OSV json\]](./CVE-2026-135064.osv.json)



_Last updated: 2026-12-21T11:47:21.882Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.</p><p>Flowable-based workflow module did not restrict the Unified Expression Language (UEL) expressions embedded in BPMN 2.0 process definitions. An administrator with adequate entitlements could place arbitrary method invocations in expression-bearing BPMN constructs. Because these expressions are evaluated by the Flowable/JUEL engine with access to the Java runtime, an attacker could instantiate arbitrary classes and invoke arbitrary methods, resulting in remote code execution with the privileges of the Syncope server.<br><br>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5, which fix this issue by installing a runtime sandbox which rejects invalid UEL expressions.</p>

### References
* https://lists.apache.org/thread.html/6lb0x1p8qp0r68f9dm9vrw36tks2h7o7


### Credits
* Yashashree Gund (finder)
* Alex Palinkash (finder)


## Remote Code Execution via Flowable delegate expression ## { #CVE-2026-127107 }

CVE-2026-127107 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-127107) [\[CVE json\]](./CVE-2026-127107.cve.json) [\[OSV json\]](./CVE-2026-127107.osv.json)



_Last updated: 2026-12-21T11:47:02.106Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements can import arbitrary BPMN process definitions via the REST API and then start the process. When a BPMN process containing a malicious delegate expression is imported and started, the expression is executed directly on the server, with no sandbox.<br><br>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p><p>Users are recommended to upgrade to version 4.1.5, which fix this issue by rejecting BPMN definitions including invalid UEL expressions.</p>

### References
* https://lists.apache.org/thread.html/2spjtdbx3otgx0cnf2hc160c55509f5b


### Credits
* Yashashree Gund (finder)


## Blind reset/activation token oracle via unescaped LIKE ## { #CVE-2026-126689 }

CVE-2026-126689 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-126689) [\[CVE json\]](./CVE-2026-126689.cve.json) [\[OSV json\]](./CVE-2026-126689.osv.json)



_Last updated: 2026-12-21T11:46:36.746Z_

### Affected

* Apache Syncope from 4.0.0-M0 through 4.0.9
* Apache Syncope from 4.1.0-M0 through 4.1.4


### Description

<p>Improper validation of syntactic correctness of input, Observable discrepancy vulnerability in Apache Syncope.</p>
<p>An unauthenticated attacker can exploit a REST endpoint to recover a victim's password-reset or account-activation token character by character through an unescaped LIKE wildcard.</p>
<p>A password reset scenario would work as follows:</p>
<ol>
<li>user requests for password rest: a time-bounded token is sent to the registered email address; the token is embedded in a link that can be used to access Enduser where the new password can be set</li>
<li>attacker knows that user requested for password reset and start guessing the generated token, character by character, exploiting a REST endpoint</li>
<li>attacker reconstructs the link received by user via email and sets a password on their behalf</li>
</ol>

<p>No mitigation is possible, if password reset is being used.</p>

<p>This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.</p>
<p>Users are recommended to upgrade to version 4.1.5, which fix this issue.</p>


### References
* https://lists.apache.org/thread.html/j36sjpk3b0d9bt48kp00m1426wblsj94


### Credits
* buiih (finder)


## SQL injection via unsanitized opEvent in Audit Events search ## { #CVE-2026-114364 }

CVE-2026-114364 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-114364) [\[CVE json\]](./CVE-2026-114364.cve.json) [\[OSV json\]](./CVE-2026-114364.osv.json)



_Last updated: 2026-11-02T13:12:23.722Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.8
* Apache Syncope from 4.1.0-M0 through 4.1.3


### Description

<p>Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Apache Syncope.</p><p>This CVE covers an incomplete fix for CVE-2026-77051: an administrator with adequate entitlements can achieve execution of arbitrary SQL via stacked queries, leveraging unsanitized opEvent parameters.<br>Reference: https://cve.org/CVERecord?id=CVE-2026-77051<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.8, from 4.1.0-M0 through 4.1.3.</p><p>Users are recommended to upgrade to version 4.0.9 / 4.1.4, which fix this issue.</p>

### References
* https://lists.apache.org/thread.html/j65oo441q5gpr4d0ljb644r9mdro2slm


### Credits
* Alex Palinkash (finder)


## RCE via ProcessGroovyMethodsSandbox bypass ## { #CVE-2026-113687 }

CVE-2026-113687 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113687) [\[CVE json\]](./CVE-2026-113687.cve.json) [\[OSV json\]](./CVE-2026-113687.osv.json)



_Last updated: 2026-11-02T13:10:09.590Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.8
* Apache Syncope from 4.1.0-M0 through 4.1.3


### Description

<p>Improper isolation or compartmentalization vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements for Implementations can create a malicious Groovy class running untrusted code on a separate Thread, thus bypassing the Groovy security sandbox.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.8, from 4.1.0-M0 through 4.1.3.</p><p>Users are recommended to upgrade to version 4.0.9 / 4.1.4, which fix this issue.</p>

### References
* https://lists.apache.org/thread.html/xxfmworgxt6bf1got05b5pqbb679zjp0


### Credits
* Alex Palinkash (finder)


## Delegated administration boundaries can be bypassed for Realm update ## { #CVE-2026-113511 }

CVE-2026-113511 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113511) [\[CVE json\]](./CVE-2026-113511.cve.json) [\[OSV json\]](./CVE-2026-113511.osv.json)



_Last updated: 2026-11-02T13:08:08.302Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.8
* Apache Syncope from 4.1.0-M0 through 4.1.3


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache Syncope.</p><p>A delegated administrator can relocate a Realm subtree across administrative realm boundaries without permission for&nbsp;the destination<br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.8, from 4.1.0-M0 through 4.1.3.</p><p>Users are recommended to upgrade to version 4.0.9 / 4.1.4, which fix this issue.</p>

### References
* https://lists.apache.org/thread.html/gn7y6k37xgody4wt4o981cywcovgw106


### Credits
* Muted Cybersecurity (finder)


## AuthProfile value escalation via self-service update ## { #CVE-2026-110535 }

CVE-2026-110535 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110535) [\[CVE json\]](./CVE-2026-110535.cve.json) [\[OSV json\]](./CVE-2026-110535.osv.json)



_Last updated: 2026-11-02T13:05:56.226Z_

### Affected

* Apache Syncope from 3.0.12 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.8
* Apache Syncope from 4.1.0-M0 through 4.1.3


### Description

<p>Improper Privilege Management vulnerability in Apache Syncope.</p><p>AuthProfile self-updates allow non-admin users to configure impersonation for WA surrogate authentication.<br>This issue affects Apache Syncope: from 3.0.12 through 3.0.16, from 4.0.0-M0 through 4.0.8, from 4.1.0-M0 through 4.1.3.</p><p>Users are recommended to upgrade to version 4.0.9 / 4.1.4, which fix this issue.<br></p>

### References
* https://lists.apache.org/thread.html/25vbq0pvj8svk8gl8pjld1j0nzrdxy26


### Credits
* Yallea (finder)


## Remote Code Execution via Flowable JUEL expression ## { #CVE-2026-109083 }

CVE-2026-109083 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109083) [\[CVE json\]](./CVE-2026-109083.cve.json) [\[OSV json\]](./CVE-2026-109083.osv.json)



_Last updated: 2026-11-02T13:04:11.397Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.8
* Apache Syncope from 4.1.0 through 4.1.3


### Description

<p>Improper isolation or compartmentalization vulnerability in Apache Syncope.<br><br>An administrator with adequate entitlements can import arbitrary BPMN process definitions via the REST API and then start the process. When a BPMN process containing a JUEL expression is imported and started, the expression is executed directly on the server, with no sandbox.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.8, from 4.1.0 through 4.1.3.</p><p>Users are recommended to upgrade to version 4.0.9 / 4.1.4, which fix this issue by rejecting BPMN definitions including expression attributes.</p>

### References
* https://lists.apache.org/thread.html/zmzxzxv7wjzn071jgn069y2rqjpcrt3s


### Credits
* Josh Bressers (coordinator)
* Yll Berisha (finder)


## SRA OAuth2 JWT signature verification bypass ## { #CVE-2026-87802 }

CVE-2026-87802 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-87802) [\[CVE json\]](./CVE-2026-87802.cve.json) [\[OSV json\]](./CVE-2026-87802.osv.json)



_Last updated: 2026-09-14T10:22:23.718Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper verification of cryptographic signature vulnerability in Apache Syncope.</p><p>When SRA is configured for OAuth 2.0 without JWKS set URI assigned, an attacker can forge arbitrary JWTs to impersonate any user identity and permissions, gaining full access to services proxied by SRA.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/gx83cootj00kn8hqd73x1bp8441np33d


### Credits
* MopMonk AI (finder)


## JWT subject spoofing ## { #CVE-2026-87785 }

CVE-2026-87785 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-87785) [\[CVE json\]](./CVE-2026-87785.cve.json) [\[OSV json\]](./CVE-2026-87785.osv.json)



_Last updated: 2026-09-14T10:38:05.709Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Authentication bypass by spoofing vulnerability in Apache Syncope.</p><p>When the configured JWKS settings for internal JWT authentication are disclosed (at least protocol and key), an attacker can spoof another user's privileges after completing a successful authentication and obtaining a valid JWT.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/3t3om8mny7ng52q053pdzpmtdtosnqoo


### Credits
* Alon Galili (finder)


## AES Secret Key disclosure via log output ## { #CVE-2026-87779 }

CVE-2026-87779 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-87779) [\[CVE json\]](./CVE-2026-87779.cve.json) [\[OSV json\]](./CVE-2026-87779.osv.json)



_Last updated: 2026-09-14T10:42:47.297Z_

### Affected

* Apache Syncope from 3.0.15 through 3.0.16
* Apache Syncope from 4.0.3 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Insertion of sensitive information into log file vulnerability in Apache Syncope.</p><p>When AES key of non-standard length (not 16/24/32 bytes) is configured, Syncope will pad the provided value with random characters. The resulting key value is logged.</p><p>This issue affects Apache Syncope: from 3.0.15 through 3.0.16, from 4.0.3 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/3t3om8mny7ng52q053pdzpmtdtosnqoo


### Credits
* CyberLeo (finder)


## Cypher Injection via FIQL Search on Neo4j Persistence ## { #CVE-2026-86460 }

CVE-2026-86460 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86460) [\[CVE json\]](./CVE-2026-86460.cve.json) [\[OSV json\]](./CVE-2026-86460.osv.json)



_Last updated: 2026-09-14T10:43:51.066Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Cypher injection vulnerability in the Neo4j persistence layer when processing some FIQL search&nbsp;conditions.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/cwcc0pz53q6cr0tms9dh5hycboqocw0d


### Credits
* CyberLeo (finder)
* Ho1aAs (finder)


## SQL injection via sort parameter in Task search ## { #CVE-2026-82232 }

CVE-2026-82232 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82232) [\[CVE json\]](./CVE-2026-82232.cve.json) [\[OSV json\]](./CVE-2026-82232.osv.json)



_Last updated: 2026-09-14T10:45:31.072Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements can achieve execution of arbitrary SQL via stacked queries, leveraging unsanitized sort clauses for Task search.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/v5zrdqcn0w0v4pk1d22ndt7frcrplo2b


### Credits
* Alon Galili (finder)


## OIDCC4UI provider list discloses client secrets to any authenticated user ## { #CVE-2026-78336 }

CVE-2026-78336 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78336) [\[CVE json\]](./CVE-2026-78336.cve.json) [\[OSV json\]](./CVE-2026-78336.osv.json)



_Last updated: 2026-09-14T12:23:43.613Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Insertion of sensitive information into sent data vulnerability in Apache Syncope.</p><p>Any authenticated user can query for the list of available OIDC providers configured for SSO with Console and Enduser. The returned payload contains all configuration settings, including client secrets, regardless of the entitlements owned by the caller.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/h399sqmf4wgnfxxpd6x9lm3m672rrsjt


### Credits
* Moritz Theile (finder)


## Privilege escalation for admin user via JWT authentication ## { #CVE-2026-78330 }

CVE-2026-78330 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78330) [\[CVE json\]](./CVE-2026-78330.cve.json) [\[OSV json\]](./CVE-2026-78330.osv.json)



_Last updated: 2026-09-14T12:24:48.921Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect privilege assignment vulnerability in Apache Syncope.<br><br>When the configured JWKS settings for internal JWT authentication are disclosed (at least protocol and key), an attacker can obtain admin privileges after completing a successful authentication and obtaining a valid low-privileges JWT.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/vkqmmpwcdson285vtmzpbj9psw35hyo9


### Credits
* Moritz Theile (finder)


## Unauthenticated reflected XSS in Console and Enduser ## { #CVE-2026-78318 }

CVE-2026-78318 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78318) [\[CVE json\]](./CVE-2026-78318.cve.json) [\[OSV json\]](./CVE-2026-78318.osv.json)



_Last updated: 2026-09-14T12:29:22.121Z_

### Affected

* Apache Syncope from 4.0.4 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Apache Syncope.</p><p>The notification message, as optionally shown by Console's and Enduser's login pages can be instructed to display HTML tags with unsafe JS inline, via malicious HTTP link generation.</p><p>This issue affects Apache Syncope: from 4.0.4 through 4.0.7, from 4.1.0-M0 through 4.1.2.</p><p>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/wmo15rczvd0w3ywjgqdrcznkb1v3qy9r


### Credits
* Alon Galili (finder)


## Information disclosure via one-hop JEXL navigation past the JexlContextBuilder name denylist ## { #CVE-2026-77883 }

CVE-2026-77883 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77883) [\[CVE json\]](./CVE-2026-77883.cve.json) [\[OSV json\]](./CVE-2026-77883.osv.json)



_Last updated: 2026-09-14T12:30:46.191Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Exposure of sensitive information through data queries vulnerability in Apache Syncope.</p>An administrator with adequate entitlements for Derived Schemas can create a malicious JEXL expression which allows any administrator with sufficient entitlements for User read to access LinkedAccount's (if present) or Manager's (if defined) sensitive information, possibly including hashed credentials.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.

### References
* https://lists.apache.org/thread/oshwdz2k4cl3042y39zq0yl4qkxbd83p


### Credits
* n0mi1k (finder)


## ClientApp update entitlement not effective ## { #CVE-2026-77181 }

CVE-2026-77181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77181) [\[CVE json\]](./CVE-2026-77181.cve.json) [\[OSV json\]](./CVE-2026-77181.osv.json)



_Last updated: 2026-09-14T12:47:54.589Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>An administrator with ClientApp's update entitlement is unable to perform the related operation, while&nbsp;ClientApp's create entitlement is checked both for create and update operations on ClientApp.</p><p></p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/swqj31jhbz7hmmkjy42461zp9rhh9lwy


### Credits
* n0mi1k (finder)


## Groovy Sandbox escape for empty CommandArgs ## { #CVE-2026-77147 }

CVE-2026-77147 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77147) [\[CVE json\]](./CVE-2026-77147.cve.json) [\[OSV json\]](./CVE-2026-77147.osv.json)



_Last updated: 2026-09-14T12:49:35.032Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper Control of Generation of Code ('Code Injection') vulnerability in Apache Syncope.<br><br>An administrator with adequate entitlements for Implementations can create a malicious Groovy Command class containing untrusted code in their CommandArgs static implementation,&nbsp;bypassing the Groovy security sandbox.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/qr464o2lyj3rxp8b0q25ssn0qwjxyrgz


### Credits
* n0mi1k (finder)


## SQL injection via unsanitized entityKey and opEvent in Audit Events search ## { #CVE-2026-77051 }

CVE-2026-77051 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-77051) [\[CVE json\]](./CVE-2026-77051.cve.json) [\[OSV json\]](./CVE-2026-77051.osv.json)



_Last updated: 2026-09-14T12:52:43.348Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Apache Syncope.</p><p></p><div>An administrator with adequate entitlements can achieve execution of arbitrary SQL via stacked queries, leveraging unsanitized entityKey and opEvent parameters.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br><div>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</div><p></p>

### References
* https://lists.apache.org/thread/lv2mm7wojmxwz29jr0zy469p9zbz23f7


### Credits
* n0mi1k (finder)
* Ho1aAs (finder)


## Incomplete authorization checks for Group members deprovisioning ## { #CVE-2026-75030 }

CVE-2026-75030 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75030) [\[CVE json\]](./CVE-2026-75030.cve.json) [\[OSV json\]](./CVE-2026-75030.osv.json)



_Last updated: 2026-09-14T12:54:13.146Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Missing Authorization vulnerability in Apache Syncope.</p><p>An administrator with task execution entitlements might be able to mass (de)provision group members, regardless of their group-related administration capabilities.</p><p></p><div>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br><div>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</div><p></p>

### References
* https://lists.apache.org/thread/94rx818lj8sjx85h8pory9xcsst9xvot


### Credits
* n0mi1k (finder)


## Nested secrets leak cleartext into audit records readable ## { #CVE-2026-75015 }

CVE-2026-75015 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75015) [\[CVE json\]](./CVE-2026-75015.cve.json) [\[OSV json\]](./CVE-2026-75015.osv.json)



_Last updated: 2026-09-14T12:55:21.398Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Insufficiently Protected Credentials vulnerability in Apache Syncope.<br><br>Audit events, when sent to the configured store, are not sufficiently masked for the sensitive values they might carry on their payloads, thus allowing administrators to access such sensitive values.</p><p></p><div>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br><div>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.</div><p></p>

### References
* https://lists.apache.org/thread/nns7711kyomy28r7rh2pps06ymd5s99k


### Credits
* n0mi1k (finder)


## Cross-realm disclosure of confidential ConnId bundles configuration values ## { #CVE-2026-73668 }

CVE-2026-73668 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73668) [\[CVE json\]](./CVE-2026-73668.cve.json) [\[OSV json\]](./CVE-2026-73668.osv.json)



_Last updated: 2026-09-14T12:51:39.579Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p></p><div>An administrator with adequate entitlements in a given Realm may be able to read via REST the full Connector configuration, confidential properties included, scoped in another Realm and thus be able to effectively duplicate such Connector instance into the Realm they have administration rights for.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/4lgsbbgc72mngf6mc1q5b1cj3d9nyphn


### Credits
* n0mi1k (finder)


## Non-recursive Any search could skip Realms restrictions ## { #CVE-2026-73579 }

CVE-2026-73579 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73579) [\[CVE json\]](./CVE-2026-73579.cve.json) [\[OSV json\]](./CVE-2026-73579.osv.json)



_Last updated: 2026-09-14T12:56:24.516Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>Any search requests are transformed into SQL, Neo4J or Elasticsearch / Opensearch queries, depending on the actual deployment configuration.<br>An important component of such transformation is the Realms filter, which ensures that the search results are matching the requester's permissions.<br>For non-recursive search requests it is possible that such Realms filter is rendered as empty, thus voiding any restriction on requester privileges.</p><p></p><div>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<br><p></p>

### References
* https://lists.apache.org/thread/ykwnkrt2b43d0wm1phh94pqqyjb6qyhx


### Credits
* n0mi1k (finder)


## Delegating users can grant unowned Roles ## { #CVE-2026-73470 }

CVE-2026-73470 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73470) [\[CVE json\]](./CVE-2026-73470.cve.json) [\[OSV json\]](./CVE-2026-73470.osv.json)



_Last updated: 2026-09-14T12:58:15.369Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper Privilege Management vulnerability in Apache Syncope.</p><p></p><div>Delegations can be created or updated with Roles not owned by the delegating User, or not for the same Realm subtree under the delegation management was granted for.<br><br></div><div>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.</div><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/13hph8sgx3wo6m103x0oc0zydf5rkl8y


### Credits
* n0mi1k (finder)


## Cross-Realm boundaries reconciliation bypass ## { #CVE-2026-73370 }

CVE-2026-73370 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73370) [\[CVE json\]](./CVE-2026-73370.cve.json) [\[OSV json\]](./CVE-2026-73370.osv.json)



_Last updated: 2026-09-14T13:07:57.207Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>Delegated administration security checks performed by Reconciliation service's pull and push, being incomplete, could accept calls by administrator not provided with adequate entitlements.</p><p></p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/prv0k3mvorzhngdw405sgb87ckw105gz


### Credits
* n0mi1k (finder)


## Cross-Realm authorization bypass in delegated administration ## { #CVE-2026-73236 }

CVE-2026-73236 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73236) [\[CVE json\]](./CVE-2026-73236.cve.json) [\[OSV json\]](./CVE-2026-73236.osv.json)



_Last updated: 2026-09-14T13:23:16.597Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Incorrect Authorization vulnerability in Apache Syncope.</p><p>Delegated administration security checks are based on Realm hierarchy and enforced via prefix matches.<br>Due to incorrect implementation, two sibling Realms whose names&nbsp;begin with the same string cannot be correctly distinguished, resulting in incorrect authorization.</p><p></p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/5m8t357n2xt38ym5l2rrgbjyztd97yjv


### Credits
* Aleksandar Djordjevic (finder)
* n0mi1k (finder)


## CSV export spreadsheet formula injection ## { #CVE-2026-73195 }

CVE-2026-73195 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73195) [\[CVE json\]](./CVE-2026-73195.cve.json) [\[OSV json\]](./CVE-2026-73195.osv.json)



_Last updated: 2026-09-14T13:23:46.423Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Improper Encoding or Escaping of Output vulnerability in Apache Syncope.</p><p>Authenticated users can store a spreadsheet formula payload in one of their own plain attributes. When such users are included in a CSV export and the generated CSV file is opened by a spreadsheet application, the formula may be executed.</p><p></p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/lg1opo92y789v259folgvmg6n28l42cj


### Credits
* meifukun (finder)


## CAS service URL injection via Forwarded HTTP headers ## { #CVE-2026-73191 }

CVE-2026-73191 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73191) [\[CVE json\]](./CVE-2026-73191.cve.json) [\[OSV json\]](./CVE-2026-73191.osv.json)



_Last updated: 2026-09-14T13:24:21.540Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>URL Redirection to Untrusted Site ('Open Redirect') vulnerability in Apache Syncope.</p><p></p>When the Syncope SRA is configured for CAS authentication, the target Apereo CAS instance's URL is calculated by unconditionally looking at client-supplied forwarded HTTP headers.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/vx9bons1znhdkdpsxwjpy6qqqjc8xqtk


### Credits
* meifukun (finder)


## JWT Access Token takeover ## { #CVE-2026-73178 }

CVE-2026-73178 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73178) [\[CVE json\]](./CVE-2026-73178.cve.json) [\[OSV json\]](./CVE-2026-73178.osv.json)



_Last updated: 2026-09-14T13:06:18.661Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.7
* Apache Syncope from 4.1.0-M0 through 4.1.2


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Syncope.<br><br>An administrator with adequate entitlements can get access via REST to the list of existing Access Tokens, including their signed JWT body.<br>These values can be then used to perform further REST requests, impersonating users with higher administration entitlements.</p><p></p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.7, from 4.1.0-M0 through 4.1.2.<br><br>Users are recommended to upgrade to version 4.0.8 / 4.1.3, which fix this issue.<p></p>

### References
* https://lists.apache.org/thread/owcdm0stb39mnkpyps0h6yw4gp2olnkj


### Credits
* n0mi1k (finder)


## RCE via Groovy Sandbox bypass ## { #CVE-2026-63071 }

CVE-2026-63071 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63071) [\[CVE json\]](./CVE-2026-63071.cve.json) [\[OSV json\]](./CVE-2026-63071.osv.json)



_Last updated: 2026-07-20T14:19:15.560Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p>Improper Isolation or Compartmentalization vulnerability in Apache Syncope.<br><br>An administrator with adequate entitlements for Implementations can create a malicious Groovy class containing untrusted code bypassing the Groovy security sandbox.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.6, from 4.1.0-M0 through 4.1.1.</p><p>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue by tightening the Groovy security sandbox.</p>

### References
* https://lists.apache.org/thread/2236mlm6hbvs6g16yqz5y9s8bb7q1lo1


### Credits
* elin kai (finder)
* 无聊 (finder)


## Low-privileged authenticated SSRF in Connectors and Resources check ## { #CVE-2026-62418 }

CVE-2026-62418 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-62418) [\[CVE json\]](./CVE-2026-62418.cve.json) [\[OSV json\]](./CVE-2026-62418.osv.json)



_Last updated: 2026-07-20T14:27:00.668Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p></p><p>Low-privileged authenticated Server-Side Request Forgery (SSRF) 
vulnerability in Apache Syncope via Connectors and Resources check.</p>

<p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.6, from 4.1.0-M0 through 4.1.1.</p>

<p>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue.</p><p></p>

### References
* https://lists.apache.org/thread/n632drbsmfr6t3p6jt6jwbjvokqdyszb


### Credits
* Adrián Leal Castaño (finder)


## User self-service privilege escalation ## { #CVE-2026-62183 }

CVE-2026-62183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-62183) [\[CVE json\]](./CVE-2026-62183.cve.json) [\[OSV json\]](./CVE-2026-62183.osv.json)



_Last updated: 2026-07-20T14:23:15.458Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p>Improper Privilege Management vulnerability in Apache Syncope.<br><br>When:<br><br>* the all-Java user workflow adapter is configured, or<br>* the Flowable user workflow adapter is configured, bearing a BPMN definition not requiring admin approval for user self registration of self update requests</p>the following scenario could happen.<br><div>A REST API call can allow the user to grant themselves one or more of defined Roles, thus gaining their Entitlements and becoming in fact an administrator; the actual Entitlements gained depend on the Roles that are effectively defined on the specific Syncope deployment.</div><div><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.6, from 4.1.0-M0 through 4.1.1.<br><br>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue.<br></div>

### References
* https://lists.apache.org/thread/6r8cngvy43y2yk4jj3w060dt8vx0yzpr


### Credits
* Nic Jones (finder)
* elin kai (finder)


## SQL injection vulnerability in Audit Events search ## { #CVE-2026-57308 }

CVE-2026-57308 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-57308) [\[CVE json\]](./CVE-2026-57308.cve.json) [\[OSV json\]](./CVE-2026-57308.osv.json)



_Last updated: 2026-07-20T14:21:50.872Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p>Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements can achieve&nbsp;execution of arbitrary SQL via stacked queries, leveraging unsanitized sort parameters.</p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.6, from 4.1.0-M0 through 4.1.1.<br></p><p>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue.</p>

### References
* https://lists.apache.org/thread/g0gpctj90pbczbjl5jr33t8gr1gltg8v


### Credits
* Lennart Hostettler (finder)


## Remote Code Execution via Scripted Connector ## { #CVE-2026-53421 }

CVE-2026-53421 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53421) [\[CVE json\]](./CVE-2026-53421.cve.json) [\[OSV json\]](./CVE-2026-53421.osv.json)



_Last updated: 2026-07-20T14:21:06.192Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p>Improper Isolation or Compartmentalization vulnerability in Apache Syncope.</p><p></p><p>An administrator with adequate entitlements can achieve remote code execution through the connector subsystem by relying on scripted connectors' (REST and SQL) capability to run Groovy scripts.<br><br>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.6, from 4.1.0-M0 through 4.1.1.<br></p><p></p><p>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue by hardening the Groovy security sandbox.</p><p></p>

### References
* https://lists.apache.org/thread/nmzvz6gb2ldm30wvyk613r8dfrb6r8yx


### Credits
* follycat, Y0n3er (finder)


## Remote Code Execution via Flowable BPMN Groovy ScriptTask ## { #CVE-2026-53405 }

CVE-2026-53405 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53405) [\[CVE json\]](./CVE-2026-53405.cve.json) [\[OSV json\]](./CVE-2026-53405.osv.json)



_Last updated: 2026-07-20T14:20:04.039Z_

### Affected

* Apache Syncope from 3.0.0-M0 through 3.0.16
* Apache Syncope from 4.0.0-M0 through 4.0.6
* Apache Syncope from 4.1.0-M0 through 4.1.1


### Description

<p>Improper Isolation or Compartmentalization vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements can import arbitrary BPMN process definitions via the REST API and then start the process. When a BPMN process containing a Groovy scriptTask is imported and&nbsp;started, the Groovy script is executed directly on the server, with no sandbox.<br></p><p>This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 Through 4.0.6, from 4.1.0-M0 through 4.1.1.<br></p><p></p><p>Users are recommended to upgrade to version 4.0.7 / 4.1.2, which fix this issue by wrapping Flowable's&nbsp;Groovy scriptTasks with security sandbox.</p>

### References
* https://lists.apache.org/thread/vdq0tk6ylffz6trbgbllj9kb1ndzff7k


### Credits
* follycat, Y0n3er (finder)


## JexlContextBuilder Information Disclosure ## { #CVE-2026-42797 }

CVE-2026-42797 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42797) [\[CVE json\]](./CVE-2026-42797.cve.json) [\[OSV json\]](./CVE-2026-42797.osv.json)



_Last updated: 2026-05-25T15:01:00.581Z_

### Affected

* Apache Syncope from 3.0 through 3.0.16
* Apache Syncope from 4.0 through 4.0.5
* Apache Syncope from 4.1 through 4.1.0


### Description

<p>Exposure of Sensitive Information Through Data Queries vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements for Derived Schemas can create a malicious JEXL expression which allows any administrator with sufficient entitlements for User read to access User-related security-sensitive information.</p><p>This issue affects Apache Syncope: 3.0 through 3.0.16, 4.0 through 4.0.5, 4.1.0.</p><p>Users are recommended to upgrade to version 4.0.6 / 4.1.1, which fix this issue by further restricting the JEXL expression definition.</p>

### References
* https://lists.apache.org/thread/5y7d277sntyytrmxnx2tfjr9ftcpq1s6


### Credits
* elin kai (finder)


## Post-auth RCE via Groovy static ## { #CVE-2026-42782 }

CVE-2026-42782 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42782) [\[CVE json\]](./CVE-2026-42782.cve.json) [\[OSV json\]](./CVE-2026-42782.osv.json)



_Last updated: 2026-05-25T14:59:04.113Z_

### Affected

* Apache Syncope from 3.0 through 3.0.16
* Apache Syncope from 4.0 through 4.0.5
* Apache Syncope from 4.1 through 4.1.0


### Description

<p>Improper Isolation or Compartmentalization vulnerability in Apache Syncope.</p><p>An administrator with adequate entitlements for Implementations can create a malicious Groovy class containing&nbsp;untrusted code reaching a non-sandboxed execution path via the class static initializer.</p><p>This issue affects Apache Syncope: 3.0 through 3.0.16, 4.0 through 4.0.5, 4.1.0.</p><p></p><p>Users are recommended to upgrade to version 4.0.6 / 4.1.1, which fix this issue by forcing even the static initializer in Groovy code to run in a sandbox.</p>

### References
* https://lists.apache.org/thread/b869ms0ofrd129f7tgsn9flxgv9ztg2r


### Credits
* Trung Nguyen, CyStack (finder)


## Console XXE on Keymaster parameters ## { #CVE-2026-23795 }

CVE-2026-23795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-23795) [\[CVE json\]](./CVE-2026-23795.cve.json) [\[OSV json\]](./CVE-2026-23795.osv.json)



_Last updated: 2026-02-03T15:14:33.685Z_

### Affected

* Apache Syncope from 3.0 through 3.0.15
* Apache Syncope from 4.0 through 4.0.3


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Syncope Console.<br>An administrator with adequate entitlements to create or edit Keymaster parameters via Console can construct malicious XML text to launch an XXE attack, thereby causing sensitive data leakage occurs.</p><p>This issue affects Apache Syncope: from 3.0 through 3.0.15, from 4.0 through 4.0.3.</p><p>Users are recommended to upgrade to version 3.0.16 / 4.0.4, which fix this issue.</p>

### References
* https://lists.apache.org/thread/mzgbdn8hzk8vr94o660njcc7w62c2pos


### Credits
* follycat (finder)
* Y0n3er (finder)


## Reflected XSS on Enduser Login ## { #CVE-2026-23794 }

CVE-2026-23794 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-23794) [\[CVE json\]](./CVE-2026-23794.cve.json) [\[OSV json\]](./CVE-2026-23794.osv.json)



_Last updated: 2026-02-03T15:15:22.918Z_

### Affected

* Apache Syncope from 3.0 through 3.0.15
* Apache Syncope from 4.0 through 4.0.3


### Description

<p>Reflected XSS in Apache Syncope's Enduser Login page.<br>An attacker that tricks a legitimate user into clicking a malicious link and logging in to Syncope Enduser could steal that user's credentials.</p><p>This issue affects Apache Syncope: from 3.0 through 3.0.15, from 4.0 through 4.0.3.</p><p>Users are recommended to upgrade to version 3.0.16 / 4.0.4, which fix this issue.</p>

### References
* https://lists.apache.org/thread/7h30ghqdsf3spl3h7gdmscxofrm8ygjo


### Credits
* Kasper Karlsson (finder)
* Karin Taliga (finder)


## Default AES key used for internal password encryption ## { #CVE-2025-65998 }

CVE-2025-65998 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-65998) [\[CVE json\]](./CVE-2025-65998.cve.json) [\[OSV json\]](./CVE-2025-65998.osv.json)



_Last updated: 2025-11-24T13:46:58.386Z_

### Affected

* Apache Syncope from 2.1 through 2.1.14
* Apache Syncope from 3.0 through 3.0.14
* Apache Syncope from 4.0 through 4.0.2


### Description

<p>Apache Syncope can be configured to store the user password values in the internal database with AES encryption, though this is not the default option.</p><p>When AES is configured, the default key value, hard-coded in the source code, is always used. This allows a malicious attacker, once obtained access to the internal database content, to reconstruct the original cleartext password values.<br>This is not affecting encrypted plain attributes, whose values are also stored using AES encryption.</p><p>Users are recommended to upgrade to version 3.0.15 / 4.0.3, which fix this issue.</p>

### References
* https://lists.apache.org/thread/fjh0tb0d1xkbphc5ogdsc348ppz88cts


### Credits
* Clemens Bergmann (Technical University of Darmstadt) (finder)


## Remote Code Execution by delegated administrators ## { #CVE-2025-57738 }

CVE-2025-57738 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-57738) [\[CVE json\]](./CVE-2025-57738.cve.json) [\[OSV json\]](./CVE-2025-57738.osv.json)



_Last updated: 2025-10-20T14:43:38.022Z_

### Affected

* Apache Syncope from 2.1 through 2.1.14
* Apache Syncope from 3.0 through 3.0.13
* Apache Syncope from 4.0 through 4.0.1


### Description

Apache Syncope offers the ability to extend / customize the base behavior on every deployment by allowing to provide custom implementations of a few Java interfaces; such implementations can be provided either as Java or Groovy classes, with the latter being particularly attractive as the machinery is set for runtime reload.<br>Such a feature has been available for a while, but recently it was discovered that a malicious administrator can inject Groovy code that can be executed remotely by a running Apache Syncope Core instance.<br>Users are recommended to upgrade to version 3.0.14 / 4.0.2, which fix this issue by forcing the Groovy code to run in a sandbox.

### References
* https://lists.apache.org/thread/x7cv6xv7z76y49grdr1hgj1pzw5zbby6


### Credits
* Mike Cole (Mantel Group) (finder)


## Stored XSS in Console and Enduser ## { #CVE-2024-45031 }

CVE-2024-45031 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45031) [\[CVE json\]](./CVE-2024-45031.cve.json) [\[OSV json\]](./CVE-2024-45031.osv.json)



_Last updated: 2025-09-01T09:41:27.665Z_

### Affected

* Apache Syncope from 2.1 through 2.1.14
* Apache Syncope from 3.0 through 3.0.8


### Description

When editing objects in the Syncope Console, incomplete HTML tags could be used to bypass HTML sanitization. This made it possible to inject stored XSS payloads which would trigger for other users during ordinary usage of the application.<br>XSS payloads could also be injected in Syncope Enduser when editing “Personal Information” or “User Requests”: such payloads would trigger for administrators in Syncope Console, thus enabling session hijacking.<br><br>Users are recommended to upgrade to version 3.0.9, which fixes this issue.

### References
* https://lists.apache.org/thread/fn567pfmo3s55ofkc42drz8b4kgbhp9m


### Credits
* Kasper Karlsson, Omegapoint (finder)
* Pontus Hanssen, Omegapoint (finder)


## HTML tags can be injected into Console or Enduser text fields ## { #CVE-2024-38503 }

CVE-2024-38503 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-38503) [\[CVE json\]](./CVE-2024-38503.cve.json) [\[OSV json\]](./CVE-2024-38503.osv.json)



_Last updated: 2024-09-11T11:11:10.160Z_

### Affected

* Apache Syncope from 2.1 through 2.1.14
* Apache Syncope from 3.0 through 3.0.7


### Description

When editing a user, group or any object in the Syncope Console, HTML tags could be added to any text field and could lead to potential exploits.<br>The same vulnerability was found in the Syncope Enduser, when editing “Personal Information” or “User Requests”.<br><br>Users are recommended to upgrade to version 3.0.8, which fixes this issue.

### References
* https://syncope.apache.org/security#cve-2024-38503-html-tags-can-be-injected-into-console-or-enduser
* https://www.openwall.com/lists/oss-security/2024/07/22/3


### Credits
* Basalt IT-Security Team (finder)
