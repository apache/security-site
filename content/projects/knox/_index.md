---
title: Apache Knox security advisories
description: Security information for Apache Knox
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Knox? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Knox).

You can read more about the security policy on:

- [Apache Knox security model](https://github.com/apache/knox/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Path traversal in Admin API allows arbitrary file write ## { #CVE-2026-134625 }

CVE-2026-134625 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134625) [\[CVE json\]](./CVE-2026-134625.cve.json) [\[OSV json\]](./CVE-2026-134625.osv.json)



_Last updated: 2026-12-03T11:39:02.682Z_

### Affected

* Apache Knox from 0.14.0 through 2.1.0


### Description

Improper limitation of a pathname to a restricted directory in the Apache Knox Admin API allows an authenticated Admin API user to write or overwrite arbitrary files writable by the Knox process. This works by supplying a URL-encoded path traversal sequence in a topology, provider configuration or descriptor name.<br><br>This issue affects Apache Knox from 0.14.0 through 2.1.0.<br><br>Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/0kn8kdjtknq618vcps98dvyp7dlzr7hc


### Credits
* Trung Le (reporter)


## LDAP injection in KnoxLdapRealm user search filter ## { #CVE-2026-97633 }

CVE-2026-97633 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97633) [\[CVE json\]](./CVE-2026-97633.cve.json) [\[OSV json\]](./CVE-2026-97633.osv.json)



_Last updated: 2026-12-03T11:39:41.774Z_

### Affected

* Apache Knox from 0.5.0 through 2.1.0


### Description

Improper neutralization of special elements in an LDAP query in the Apache Knox Shiro LDAP realm (KnoxLdapRealm) allows an unauthenticated attacker to inject LDAP filter syntax through the login username when user search (userSearchAttributeName or userSearchFilter) is configured. As a result, Knox may authenticate the request against a different directory entry than the username identifies. This issue affects Apache Knox from 0.5.0 through 2.1.0. Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/x377gjsfd156wscgn85txwcdcbzy0d2t


### Credits
* n0mi1k (reporter)


## Open redirect in KnoxSSO via userinfo in originalUrl ## { #CVE-2026-93920 }

CVE-2026-93920 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-93920) [\[CVE json\]](./CVE-2026-93920.cve.json) [\[OSV json\]](./CVE-2026-93920.osv.json)



_Last updated: 2026-12-03T11:38:40.998Z_

### Affected

* Apache Knox from 1.1.0 through 2.1.0


### Description

URL redirection to an untrusted site in the Apache Knox KnoxSSO service allows a remote attacker to redirect a user to an arbitrary external site after successful authentication. This works by placing userinfo in the originalUrl parameter (for example https://knox-host:8443%2f@attacker.example/), which bypasses the redirect whitelist.<br><br>This issue affects Apache Knox from 1.1.0 through 2.1.0.<br><br>Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/qrfyys7g04dc8td595858f8rryzk3ym2


### Credits
* nomi1k (reporter)


## Missing authorization in KnoxToken enable/disable endpoints ## { #CVE-2026-93913 }

CVE-2026-93913 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-93913) [\[CVE json\]](./CVE-2026-93913.cve.json) [\[OSV json\]](./CVE-2026-93913.osv.json)



_Last updated: 2026-12-03T15:05:14.318Z_

### Affected

* Apache Knox from 1.6.0 through 2.1.0


### Description

Missing authorization in the Apache Knox KnoxToken service's enable and disable endpoints allows any authenticated user to enable or disable tokens belonging to other users, including re-enabling tokens an administrator has disabled.<br><br>This issue affects Apache Knox from 1.6.0 through 2.1.0.<br><br>Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/foqowm9rw4sdrr9l06bp39s61699rcqg


### Credits
* Andrew Rukin (arenadata) (finder)


## Missing authorization in KnoxToken getUserTokens endpoint exposes other users' token metadata ## { #CVE-2026-93874 }

CVE-2026-93874 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-93874) [\[CVE json\]](./CVE-2026-93874.cve.json) [\[OSV json\]](./CVE-2026-93874.osv.json)



_Last updated: 2026-12-03T15:39:24.094Z_

### Affected

* Apache Knox from 1.6.0 through 2.1.0


### Description

<div>Missing authorization in the Apache Knox KnoxToken service's getUserTokens endpoint allows any authenticated user to view token metadata belonging to other users. This issue affects Apache Knox from 1.6.0 through 2.1.0. Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.</div>

### References
* https://lists.apache.org/thread/8knpw3nngzj1nl608796p8d2r3vyby


### Credits
* n0mi1k (reporter)


## Passcode token verification cache allows authentication as another user ## { #CVE-2026-92295 }

CVE-2026-92295 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92295) [\[CVE json\]](./CVE-2026-92295.cve.json) [\[OSV json\]](./CVE-2026-92295.osv.json)



_Last updated: 2026-12-03T11:40:11.861Z_

### Affected

* Apache Knox from 1.6.0 through 2.1.0


### Description

Improper authentication in the Apache Knox JWT federation provider allows an authenticated user holding a valid passcode token to authenticate as another user by pairing their own passcode with the other user's token ID. This issue affects Apache Knox from 1.6.0 through 2.1.0. Users are recommended to upgrade to version 2.1.1 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/sw02gt4jhrrmdny1tjogxqqhphx76b0n


### Credits
* nomilksec@gmail.com (reporter)


## DOM based XSS Vulnerability in Apache Knox ## { #CVE-2021-42357 }

CVE-2021-42357 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-42357) [\[CVE json\]](./CVE-2021-42357.cve.json) [\[OSV json\]](./CVE-2021-42357.osv.json)



_Last updated: 2022-01-17T19:19:12.317Z_

### Affected

* Apache Knox from Apache Knox 1.x before 1.6.1
* Apache Knox from 0.12.0 before Apache Knox 0.x*


### Description

When using Apache Knox SSO prior to 1.6.1, a request could be crafted to redirect a user to a malicious page due to improper URL parsing.
A request that included a specially crafted request parameter could be used to redirect the user to a page controlled by an attacker. This URL would need to be presented to the user outside the normal request flow through a XSS or phishing campaign.

### References
* https://lists.apache.org/thread/b7v5dkpyqb51nw0lvz4cybhgrfhk1g7j


### Credits
* Apache Knox would like to thank Kajetan Rostojek for this report
