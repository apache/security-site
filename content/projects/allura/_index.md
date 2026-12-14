---
title: Apache Allura security advisories
description: Security information for Apache Allura
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Allura? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Allura).

You can read more about the security policy on:

- [Apache Allura security model](https://github.com/apache/allura/security/policy)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## XSS in ticket tracker ## { #CVE-2026-135660 }

CVE-2026-135660 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135660) [\[CVE json\]](./CVE-2026-135660.cve.json) [\[OSV json\]](./CVE-2026-135660.osv.json)



_Last updated: 2026-11-24T11:31:08.605Z_

### Affected

* Apache Allura before 1.23.0


### Description

<p>Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Apache Allura's ticket tracking tool.</p><p>This issue affects Apache Allura: before 1.23.0.</p><p>Users are recommended to upgrade to version 1.23.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/4v50l6k8blgox9w56b9vs11cso7odwh6


## OAuth1 rebinding ## { #CVE-2026-118196 }

CVE-2026-118196 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118196) [\[CVE json\]](./CVE-2026-118196.cve.json) [\[OSV json\]](./CVE-2026-118196.osv.json)



_Last updated: 2026-11-09T10:16:37.300Z_

### Affected

* Apache Allura through 1.22.0


### Description

<p>OAuth 1 rebinding vulnerability in Apache Allura.</p><p>This issue affects Apache Allura: through 1.22.0.</p><p>Users are recommended to upgrade to version 1.22.1, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/2x7c9741d50xw3o10h92rk19cr55trof


### Credits
* hataehoon (reporter)


## Oauth1 Replay Attack ## { #CVE-2026-92120 }

CVE-2026-92120 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92120) [\[CVE json\]](./CVE-2026-92120.cve.json) [\[OSV json\]](./CVE-2026-92120.osv.json)



_Last updated: 2026-10-12T20:08:03.303Z_

### Affected

* Apache Allura through 1.21.0


### Description

<p><span>OAuth1 Request Replay Attack&nbsp;</span>vulnerability in Apache Allura.</p><p>This issue affects Apache Allura: through 1.21.0.</p><p>Users are recommended to upgrade to version 1.22.0 which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/xpo1wbh1m18tvn9ow3h599wgcswbvn5x


### Credits
* CyberLeo (reporter)


## REST API Mass Assignment ## { #CVE-2026-92119 }

CVE-2026-92119 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92119) [\[CVE json\]](./CVE-2026-92119.cve.json) [\[OSV json\]](./CVE-2026-92119.osv.json)



_Last updated: 2026-10-12T20:06:41.002Z_

### Affected

* Apache Allura through 1.21.0


### Description

<p>REST API Mass Assignment&nbsp;vulnerability in Apache Allura.</p><p>This issue affects Apache Allura: through 1.21.0.</p><p>Users are recommended to upgrade to version 1.22.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/oc6dd1zx94t5wdwwgg5nh3jppom4qmvc


### Credits
* CyberLeo (reporter)


## OAuth1 missing callback validation ## { #CVE-2026-92116 }

CVE-2026-92116 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92116) [\[CVE json\]](./CVE-2026-92116.cve.json) [\[OSV json\]](./CVE-2026-92116.osv.json)



_Last updated: 2026-10-12T20:04:17.252Z_

### Affected

* Apache Allura through 1.21.0


### Description

<p>OAuth1 callback validation&nbsp;vulnerability in Apache Allura.</p><p>This issue affects Apache Allura: through 1.21.0.</p><p>Users are recommended to upgrade to version 1.22.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d716zfvgpnrjlsc7bmysv4sxbnh2b57f


### Credits
* MopMonk AI (reporter)


## Information exposure via search ## { #CVE-2026-81270 }

CVE-2026-81270 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-81270) [\[CVE json\]](./CVE-2026-81270.cve.json) [\[OSV json\]](./CVE-2026-81270.osv.json)



_Last updated: 2026-09-04T06:59:43.722Z_

### Affected

* Apache Allura through 1.20.0


### Description

<p>Apache Allura: exposure of non-public information via search.</p><p>This issue affects Apache Allura: through 1.20.0.</p><p>Users are recommended to upgrade to version 1.21.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/xvg5m12k3nngcomfrgvkvdy54srjmtyg


### Credits
* n0mi1k (reporter)


## Stored XSS via code repositories ## { #CVE-2026-80190 }

CVE-2026-80190 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80190) [\[CVE json\]](./CVE-2026-80190.cve.json) [\[OSV json\]](./CVE-2026-80190.osv.json)



_Last updated: 2026-09-04T07:04:52.220Z_

### Affected

* Apache Allura through 1.20.0


### Description

<p>Apache Allura: stored XSS via SVN code repositories.&nbsp; Git repositories are not known to be affected.&nbsp; The vulnerability is likely mitigated via default CSP headers.</p><p>This issue affects Apache Allura: through 1.20.0.</p><p>Users are recommended to upgrade to version 1.21.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/fsj2dgdzskky4wkckhh3fth0ogj5trq2


### Credits
* n0mi1k (reporter)


## Server-side request forgery ## { #CVE-2026-80181 }

CVE-2026-80181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80181) [\[CVE json\]](./CVE-2026-80181.cve.json) [\[OSV json\]](./CVE-2026-80181.osv.json)



_Last updated: 2026-09-04T06:52:36.375Z_

### Affected

* Apache Allura through 1.20.0


### Description

<p><span>Apache Allura's<span>&nbsp;</span></span><span>webhooks</span><span><span>&nbsp;</span>are vulnerable to Server-Side Request Forgery (SSRF).</span><br></p><p>This issue affects Apache Allura: through 1.20.0.</p><p>Users are recommended to upgrade to version 1.21.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/v4nplqchsmdg9sdhp91f8hn03rlq8y7s


### Credits
* n0mi1k (reporter)


## Stored XSS via markdown HTML processing ## { #CVE-2026-80180 }

CVE-2026-80180 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80180) [\[CVE json\]](./CVE-2026-80180.cve.json) [\[OSV json\]](./CVE-2026-80180.osv.json)



_Last updated: 2026-09-04T06:50:09.433Z_

### Affected

* Apache Allura through 1.20.0


### Description

<p>Stored XSS via markdown HTML processing&nbsp;in Apache Allura.</p><p>This issue affects Apache Allura: from through 1.20.0.</p><p>Users are recommended to upgrade to version&nbsp;1.21.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/rjo2hjhp76qhl9f3br8jq909mohvzkpq


### Credits
* n0mi1k (reporter)


## Unauthenticated REST disclosure ## { #CVE-2026-75099 }

CVE-2026-75099 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75099) [\[CVE json\]](./CVE-2026-75099.cve.json) [\[OSV json\]](./CVE-2026-75099.osv.json)



_Last updated: 2026-08-24T16:42:15.529Z_

### Affected

* Apache Allura through 1.19.1


### Description

<p><span>Unauthenticated REST disclosure</span>&nbsp;of certain content items in Apache Allura.</p><p>This issue affects Apache Allura: through 1.19.1.</p><p>Users are recommended to upgrade to version 1.20.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/lnsfx58o6mx6m44qk4vzqrq8ccmrywcy


### Credits
* Venkatraman Kumar, securin.io (finder)


## Git command injection ## { #CVE-2026-73240 }

CVE-2026-73240 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73240) [\[CVE json\]](./CVE-2026-73240.cve.json) [\[OSV json\]](./CVE-2026-73240.osv.json)



_Last updated: 2026-08-12T16:41:16.893Z_

### Affected

* Apache Allura before 1.19.1


### Description

<p>Specifically crafted inputs may lead to git argument injection in Apache Allura.</p><p>This issue affects Apache Allura: before 1.19.1.</p><p>Users are recommended to upgrade to version 1.19.1, which fixes the issue.</p>

### References
* https://allura.apache.org/posts/2026-allura-1.19.1.html
* https://lists.apache.org/thread/10gnxblhomk2z4gxcyyb4t3p4zxsdddv


## Missing permission checks IDOR ## { #CVE-2026-73239 }

CVE-2026-73239 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73239) [\[CVE json\]](./CVE-2026-73239.cve.json) [\[OSV json\]](./CVE-2026-73239.osv.json)



_Last updated: 2026-08-12T16:41:39.780Z_

### Affected

* Apache Allura before 1.19.1


### Description

<p>Insecure Direct Object Reference (IDOR) due to missing permission checks for multiple Artifact types&nbsp;in Apache Allura.</p><p>This issue affects Apache Allura: before 1.19.1.</p><p>Users are recommended to upgrade to version 1.19.1, which fixes the issue.</p>

### References
* https://allura.apache.org/posts/2026-allura-1.19.1.html
* https://lists.apache.org/thread/ryn6yomo897d43ovrd47g02t8ycmbxb3


## XSS in code display ## { #CVE-2026-73238 }

CVE-2026-73238 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73238) [\[CVE json\]](./CVE-2026-73238.cve.json) [\[OSV json\]](./CVE-2026-73238.osv.json)



_Last updated: 2026-08-12T16:41:57.464Z_

### Affected

* Apache Allura before 1.19.1


### Description

<p>XSS vulnerability in code display in Apache Allura.</p><p>This issue affects Apache Allura: before 1.19.1.</p><p>Users are recommended to upgrade to version 1.19.1, which fixes the issue.</p>

### References
* https://allura.apache.org/posts/2026-allura-1.19.1.html
* https://lists.apache.org/thread/bbzhnvqlwvwbprnfg4g41s8wkc5bdfmk


## XSS in markdown pipeline ## { #CVE-2026-73237 }

CVE-2026-73237 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73237) [\[CVE json\]](./CVE-2026-73237.cve.json) [\[OSV json\]](./CVE-2026-73237.osv.json)



_Last updated: 2026-08-12T16:42:26.194Z_

### Affected

* Apache Allura from 1.10.0 before 1.19.1


### Description

<p>XSS vulnerability in Markdown handling in Apache Allura.</p><p>This issue affects Apache Allura: from 1.10.0 before 1.19.1.</p><p>Users are recommended to upgrade to version 1.19.1, which fixes the issue.</p>

### References
* https://allura.apache.org/posts/2026-allura-1.19.1.html
* https://lists.apache.org/thread/p7bd1yz9v9wbsbc6hz3tjxozxnwyzqz0


## Server-side request forgery ## { #CVE-2026-69223 }

CVE-2026-69223 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-69223) [\[CVE json\]](./CVE-2026-69223.cve.json) [\[OSV json\]](./CVE-2026-69223.osv.json)



_Last updated: 2026-08-11T17:03:03.256Z_

### Affected

* Apache Allura before 1.19.1


### Description

<p>Apache Allura's webhooks are vulnerable to&nbsp;Server-Side Request Forgery (SSRF).</p><p>This issue affects Apache Allura: before 1.19.1.</p><p>Users are recommended to upgrade to version 1.19.1, which fixes the issue.</p>

### References
* https://allura.apache.org/posts/2026-allura-1.19.1.html
* https://lists.apache.org/thread/9xpltfm6nombd7rdrx5o0hh8kxmm82pb


## Stored authenticated XSS ## { #CVE-2024-38379 }

CVE-2024-38379 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-38379) [\[CVE json\]](./CVE-2024-38379.cve.json) [\[OSV json\]](./CVE-2024-38379.osv.json)



_Last updated: 2025-02-06T14:32:32.361Z_

### Affected

* Apache Allura from 1.4.0 through 1.17.0


### Description

<p>Apache Allura's neighborhood settings are vulnerable to a stored XSS attack.&nbsp; Only neighborhood admins can access these settings, so the scope of risk is limited to configurations where neighborhood admins are not fully trusted.<br></p><p>This issue affects Apache Allura: from 1.4.0 through 1.17.0.</p><p>Users are recommended to upgrade to version 1.17.1, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/2lb6vp00sj2b2snpmhff5lyortxjsnrp


### Credits
* Ömer "WASP" Akincir (finder)


## sensitive information exposure via DNS rebinding ## { #CVE-2024-36471 }

CVE-2024-36471 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-36471) [\[CVE json\]](./CVE-2024-36471.cve.json) [\[OSV json\]](./CVE-2024-36471.osv.json)



_Last updated: 2024-06-10T21:55:03.113Z_

### Affected

* Apache Allura from 1.0.1 through 1.16.0


### Description

<div>Import functionality is vulnerable to DNS rebinding attacks between verification and processing of the URL.&nbsp; Project administrators can run these imports, which could cause Allura to read from internal services and expose them.<br></div><div><br></div><div>This issue affects Apache Allura from 1.0.1 through 1.16.0.</div><p></p><p>Users are recommended to upgrade to version 1.17.0, which fixes the issue.  If you are unable to upgrade, set "disable_entry_points.allura.importers = forge-tracker, forge-discussion" in your .ini config file.<br></p><br>

### References
* https://lists.apache.org/thread/g43164t4bcp0tjwt4opxyks4svm8kvbh


### Credits
* truff https://x.com/truffzor (finder)


## sensitive information exposure via import ## { #CVE-2023-46851 }

CVE-2023-46851 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-46851) [\[CVE json\]](./CVE-2023-46851.cve.json) [\[OSV json\]](./CVE-2023-46851.osv.json)



_Last updated: 2023-11-07T08:56:30.662Z_

### Affected

* Apache Allura from 1.0.1 through 1.15.0


### Description

<div>Allura Discussion and Allura Forum importing does not restrict URL values specified in attachments. Project administrators can run these imports, which could cause Allura to read local files and expose them.&nbsp; Exposing internal files then can lead to other exploits, like session hijacking, or remote code execution.<br></div><div><br></div><div>This issue affects Apache Allura from 1.0.1 through 1.15.0.</div><p></p><p>Users are recommended to upgrade to version 1.16.0, which fixes the issue.&nbsp; If you are unable to upgrade, set "disable_entry_points.allura.importers = forge-tracker, forge-discussion" in your .ini config file.<br></p>

### References
* https://allura.apache.org/posts/2023-allura-1.16.0.html
* https://lists.apache.org/thread/hqk0vltl7qgrq215zgwjfoj0khbov0gx


### Credits
* Stefan Schiller (Sonar) (finder)
