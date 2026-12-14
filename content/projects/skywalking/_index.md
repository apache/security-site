---
title: Apache SkyWalking security advisories
description: Security information for Apache SkyWalking
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache SkyWalking? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=SkyWalking).

You can read more about the security policy on:

- [Apache SkyWalking security model](https://skywalking.apache.org/docs/main/next/en/security/readme/)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## PropertyService.Query accepts a client-controlled limit without an upper bound. ## { #CVE-2026-86470 }

CVE-2026-86470 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86470) [\[CVE json\]](./CVE-2026-86470.cve.json) [\[OSV json\]](./CVE-2026-86470.osv.json)



_Last updated: 2026-11-26T12:40:58.610Z_

### Affected

* Apache SkyWalking BanyanDB from 0.11.0 before 0.11.1


### Description

<p>Allocation of resources without limits or throttling vulnerability in Apache SkyWalking BanyanDB.</p><p>Uncontrolled resource consumption in Apache SkyWalking BanyanDB's query API allows a remote unauthenticated attacker to cause the server to exhaust memory and terminate. A query request can specify an arbitrarily large result limit and offset, which the server uses to pre-allocate result buffers without an upper bound; a single request may force an allocation of tens of gigabytes and cause the process to be killed</p><p>This issue affects Apache SkyWalking BanyanDB: from 0.11.0 before 0.11.1.</p><p>Users are recommended to upgrade to version 0.11.1, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/q49v0tcrx0rpnvxxbk6w7c69yd87sh39


### Credits
* Bibek Jyoti Charah (reporter)


## Canopy does not enforce readonly-role restrictions on the /monitoring/* proxy ## { #CVE-2026-85499 }

CVE-2026-85499 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85499) [\[CVE json\]](./CVE-2026-85499.cve.json) [\[OSV json\]](./CVE-2026-85499.osv.json)



_Last updated: 2026-10-12T11:04:41.900Z_

### Affected

* Apache SkyWalking BanyanDB from 0.11.0 before 0.11.1


### Description

<p>Improper Authorization vulnerability in Apache SkyWalking BanyanDB.</p><p>The Canopy includes incomplete proof-of-concept role and monitoring-proxy functionality.&nbsp;<span>Under a </span><span>non-default configuration with a readonly Canopy user and a reachable&nbsp;</span><span>monitoring target, that user can send non-read requests through the&nbsp;</span><span>monitoring proxy.</span></p><p>This issue affects Apache SkyWalking BanyanDB: from 0.11.0 before 0.11.1.</p><p>Users are recommended to upgrade to version 0.11.1, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/qz1ogm6b37gfqq04y0lkdj8x1zr5cb4r


### Credits
* @CyberLeo (Independent Security Researcher) (reporter)


## CWE-79 stored XSS in Booster UI dashboard widgets (incomplete fix of CVE-2025-54057) ## { #CVE-2026-85229 }

CVE-2026-85229 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85229) [\[CVE json\]](./CVE-2026-85229.cve.json) [\[OSV json\]](./CVE-2026-85229.osv.json)



_Last updated: 2026-09-04T06:50:47.909Z_

### Affected

* Apache SkyWalking from 10.2.0 through 10.4.0


### Description

<p><span>** UNSUPPORTED WHEN ASSIGNED **&nbsp;</span>Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Apache SkyWalking Booster UI.</p><p>This issue affects Apache SkyWalking UI : from 10.2.0 through 10.4.0.</p><p>Users are recommended to upgrade to Horizon UI 1.0.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/oswo0kxr7g2jgdoz3wd923nslo36jsv8


### Credits
* n0mi1k (reporter)


## PagerDuty alarm hook transmits the integration routing key over cleartext HTTP ## { #CVE-2026-71216 }

CVE-2026-71216 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71216) [\[CVE json\]](./CVE-2026-71216.cve.json) [\[OSV json\]](./CVE-2026-71216.osv.json)



_Last updated: 2026-09-04T00:09:39.233Z_

### Affected

* Apache SkyWalking from 9.6.0 through 11.0.0


### Description

<p><span>PagerDuty alarm hook transmits the integration routing key over cleartext HTTP.</span></p><p>PagerDuty serves this endpoint over HTTPS and will<br>normally answer plain HTTP with a redirect. That does not remove the exposure.<br>The initial POST -- including the JSON body containing the routing key -- is<br>written to the socket unencrypted before any redirect response is received.<br>Redirection affects only whether the request is retried securely, not whether<br>the first copy left the host in the clear.<span></span></p><p>This issue affects Apache SkyWalking: from 9.6.0 through 11.0.0.</p><p>Users are recommended to upgrade to version 11.0.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/ktfk9p59p89lqk4zdq0twk6nj6ssnsfk


### Credits
* ambesh.infosec@gmail.com (reporter)


## SSRF via set_skywalking_url Tool and GraphQL Expression Injection in MCP Server ## { #CVE-2026-34884 }

CVE-2026-34884 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34884) [\[CVE json\]](./CVE-2026-34884.cve.json) [\[OSV json\]](./CVE-2026-34884.osv.json)



_Last updated: 2026-08-18T03:21:11.514Z_

### Affected

* Apache SkyWalking MCP at 0.1.0


### Description

<p></p><div><div>SSRF via set_skywalking_url Tool and GraphQL expression injection vulnerability in Apache SkyWalking MCP.</div></div><p></p><p>This issue affects Apache SkyWalking MCP: 0.1.0.</p>Users are recommended to upgrade to version 0.2.0, which fixes this issue.

### References
* https://lists.apache.org/thread/s447p6h5dfr02lx17v27phoksgb8mkkp


### Credits
* Andrea Cosentino <ancosen@gmail.com> (reporter)


## Server-Side Request Forgery via SW-URL Header in MCP Server ## { #CVE-2026-34476 }

CVE-2026-34476 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34476) [\[CVE json\]](./CVE-2026-34476.cve.json) [\[OSV json\]](./CVE-2026-34476.osv.json)



_Last updated: 2026-04-13T13:00:58.883Z_

### Affected

* Apache SkyWalking MCP at 0.1.0


### Description

<div>Server-Side Request Forgery via SW-URL Header vulnerability in Apache SkyWalking MCP.<p></p><p>This issue affects Apache SkyWalking MCP: 0.1.0.</p>Users are recommended to upgrade to version 0.2.0, which fixes this issue.<br></div><br>

### References
* https://lists.apache.org/thread/v0k1xyzzbtnpyrwxwyn36pbspr8rhjnr


### Credits
* Andrea Cosentino <ancosen@gmail.com> (reporter)


## The SkyWalking OAP /debugging/config/dump endpoint may leak sensitive configuration information of MySQL/PostgreSQL. ## { #CVE-2026-30778 }

CVE-2026-30778 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-30778) [\[CVE json\]](./CVE-2026-30778.cve.json) [\[OSV json\]](./CVE-2026-30778.osv.json)



_Last updated: 2026-04-15T10:54:23.696Z_

### Affected

* Apache SkyWalking from 9.7.0 through 10.3.0


### Description

<p>The SkyWalking OAP /debugging/config/dump endpoint may leak sensitive configuration information of MySQL/PostgreSQL.</p><p>This issue affects Apache SkyWalking: from 9.7.0 through 10.3.0.</p><p>Users are recommended to upgrade to version 10.4.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/pvf35o3tp1rqhmrhzj6fg31gvqrqcvn3


### Credits
* shuiboye@gmail.com (reporter)


## Stored XSS vulnerability ## { #CVE-2025-54057 }

CVE-2025-54057 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-54057) [\[CVE json\]](./CVE-2025-54057.cve.json) [\[OSV json\]](./CVE-2025-54057.osv.json)



_Last updated: 2026-04-13T12:24:00.847Z_

### Affected

* Apache SkyWalking through 10.2.0


### Description

<p>Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Apache SkyWalking.</p><p>This issue affects Apache SkyWalking: &lt;= 10.2.0.</p><p>Users are recommended to upgrade to version 10.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/sl2x2tx8y007x0mo746yddx2lvnv9tcr


### Credits
* Vinh Nguyễn Quang (vinhnq4902@gmail.com) (reporter)


## Service unavailability impact in NodeJS agent(version <= 0.5.0) ## { #CVE-2022-36127 }

CVE-2022-36127 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-36127) [\[CVE json\]](./CVE-2022-36127.cve.json) [\[OSV json\]](./CVE-2022-36127.osv.json)



_Last updated: 2022-07-18T11:24:38.575Z_

### Affected

* Apache SkyWalking NodeJS Agent from Apache SkyWalking NodeJS Agent through 0.5.0


### Description

A vulnerability in Apache SkyWalking NodeJS Agent prior to 0.5.1. The vulnerability will cause NodeJS services that has this agent installed to be unavailable if the OAP is unhealthy and NodeJS agent can't establish the connection.

### References
* https://lists.apache.org/thread/x238wo4r5goy39dxdjcmlofp6gcdnqr3
