---
title: Apache Pinot security advisories
description: Security information for Apache Pinot
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Pinot? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Pinot).

# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Controller local file disclosure during URI ingestion ## { #CVE-2026-134858 }

CVE-2026-134858 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134858) [\[CVE json\]](./CVE-2026-134858.cve.json) [\[OSV json\]](./CVE-2026-134858.osv.json)



_Last updated: 2026-11-24T11:30:12.362Z_

### Affected

* Apache Pinot from 0.7.1 before 1.6.0


### Description

In Apache Pinot 0.7.1 through 1.5.1, a caller who can submit URI ingestion jobs can select local files readable by the controller process. If the file can be ingested using the destination table’s schema and input format, users with query access to that table can read its contents.<br><br>Upgrade to Apache Pinot 1.6.0 and keep controller.ingestFromURI.allowLocalFileSystem at its default value of false on every controller. Until you can upgrade, block the URI ingestion endpoint if it is unused or restrict it to trusted operators.

### References
* https://github.com/apache/pinot/pull/18660
* https://github.com/apache/pinot/pull/19238
* https://lists.apache.org/thread/wy2qgxxvzgb90c1z1c0704zf2py72zdz


### Credits
* pl4tyz working with TrendAI Zero Day Initiative (reporter)


## Incorrect authorization in the single-stage query engine allows reading unauthorized dimension tables via lookup() ## { #CVE-2026-73322 }

CVE-2026-73322 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73322) [\[CVE json\]](./CVE-2026-73322.cve.json) [\[OSV json\]](./CVE-2026-73322.osv.json)



_Last updated: 2026-10-30T18:10:05.184Z_

### Affected

* Apache Pinot from 0.7.0 before 1.6.0


### Description

Incorrect Authorization vulnerability in the single-stage query engine of Apache Pinot.<br><br>When broker access control is enabled, the single-stage query engine authorizes only the table named in the query's FROM clause. The lookup() transform function identifies its dimension table with a string literal argument rather than through the FROM clause, so that table was never included in the authorization check. An authenticated user who is authorized for at least one table can therefore read columns from any dimension table in the cluster, including tables they have no access to, and can retrieve arbitrary rows of it by supplying primary key values directly. Per-principal row-level security filters configured on the dimension table are likewise not applied.<br><br>The multi-stage query engine is not affected.<br><br>This issue affects Apache Pinot: through 1.5.1<br><br>Users are recommended to upgrade to version 1.6.0, which fixes this issue.

### References
* https://lists.apache.org/thread.html/xy3f4m6ton96c2t83pr5bd8hwppvbvsn


### Credits
* n0mi1k Security (finder)


## Authentication bypass issue. If the path does not contain / and contain . authentication is not required ## { #CVE-2024-56325 }

CVE-2024-56325 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56325) [\[CVE json\]](./CVE-2024-56325.cve.json) [\[OSV json\]](./CVE-2024-56325.osv.json)



_Last updated: 2026-02-20T16:45:37.070Z_

### Affected

* Apache Pinot before 1.3


### Description







<p><b>Authentication Bypass Vulnerability in Apache Pinot (CVE-2024-56325)</b></p>
<p><br></p>
<p>Apache Pinot versions prior to <b>1.3.0</b> contain an authentication bypass vulnerability affecting REST endpoints in the Controller and Broker components.</p>
<p><br></p>
<p></p><h3><b>Description</b></h3><p></p>
<p><br></p>
<p>The vulnerability is caused by improper handling of HTTP request paths containing <b>matrix parameters (;) combined with dot (.) characters</b>. Under certain crafted path conditions (for example, /users;.), the request could be incorrectly classified as an unprotected resource. As a result, authentication checks were skipped.</p>
<p><br></p>
<p>This may allow an unauthenticated attacker to invoke protected administrative APIs if the Pinot Controller or Broker endpoints are accessible.</p>
<p><br></p>
<p>This issue is classified as:</p>
<p></p><ul><li>
<p><b>CWE-288: Authentication Bypass Using an Alternate Path or Channel</b></p>
</li></ul><p></p>
<p><br></p>
<p></p><h3><b>Example</b></h3><p></p>
<p><br></p>
<p><b>Expected behavior (authentication enforced):</b></p>


<pre><code>curl -X POST -H "Content-Type: application/json" \
  -d '{"username":"hack2","password":"hack","component":"CONTROLLER","role":"ADMIN","tables":[],"permissions":[],"usernameWithComponent":"hack_CONTROLLER"}' \
  http://{server_ip}:9000/users</code></pre>


<p>Response:</p>


<pre><code>{"code":401,"error":"HTTP 401 Unauthorized"}</code></pre>


<p><b>Crafted request triggering bypass (pre-1.3.0 only):</b></p>


<pre><code>curl -X POST -H "Content-Type: application/json" \
  -d '{"username":"hack","password":"hack","component":"CONTROLLER","role":"ADMIN","tables":[],"permissions":[],"usernameWithComponent":"hack_CONTROLLER"}' \
  http://{server_ip}:9000/users;.</code></pre>


<p>In vulnerable versions, this request could bypass authentication and succeed.</p>
<p><br></p>
<p></p><h3><b>Impact</b></h3><p></p>
<p><br></p>
<p>If exploited, an unauthenticated attacker may gain administrative access, including the ability to create users and modify cluster configuration.</p>
<p><br></p>
<p>The vulnerability is only exploitable if:</p>
<p></p><ul><li>
<p>Authentication is enabled, and</p>
</li><li>
<p>Controller or Broker APIs are reachable by the attacker.</p>
</li></ul><p></p>
<p><br></p>
<p></p><h3><b>Affected Versions</b></h3><p></p>
<p></p><ul><li>
<p>Apache Pinot versions <b>earlier than 1.3.0</b></p>
</li></ul><p></p>
<p><br></p>
<p></p><h3><b>Fixed Version</b></h3><p></p>
<p></p><ul><li>
<p>Apache Pinot <b>1.3.0</b></p>
</li></ul><p></p>
<p><br></p>
<p>The fix ensures matrix parameters are stripped from request paths before evaluating authentication requirements.</p>
<p><br></p>
Users are strongly encouraged to upgrade to version 1.3.0 or later.<p></p>




### References
* https://lists.apache.org/thread/ksf8qsndr1h66otkbjz2wrzsbw992r8v


### Credits
* 75Acol at Huawei (finder)
* fcgboy at Huawei (finder)
* wk2025 at Huawei (finder)
* leo at Huawei (finder)


## Unauthorized endpoint exposed sensitive information ## { #CVE-2024-39676 }

CVE-2024-39676 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-39676) [\[CVE json\]](./CVE-2024-39676.cve.json) [\[OSV json\]](./CVE-2024-39676.osv.json)



_Last updated: 2024-07-24T07:41:07.886Z_

### Affected

* Apache Pinot from 0.1 before 1.0.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Pinot.</p><p>This issue affects Apache Pinot: from 0.1 before 1.0.0.</p><p>Users are recommended to upgrade to version 1.0.0<span style="background-color: rgb(255, 255, 255);">&nbsp;and configure RBAC</span>, which fixes the issue.</p><p><span style="background-color: rgb(255, 255, 255);">Details:&nbsp;</span></p><p><span style="background-color: rgb(255, 255, 255);">When using a request to path “/appconfigs” to the controller, it can lead to the disclosure of sensitive information such as system information (e.g. arch, os version), environment information (e.g. maxHeapSize) and Pinot configurations (e.g. zookeeper path). This issue was addressed by the </span><a target="_blank" rel="nofollow" href="https://docs.pinot.apache.org/operators/tutorials/authentication/basic-auth-access-control"><span style="background-color: rgb(255, 255, 255);">Role-based Access Control</span></a>,<span style="background-color: rgb(255, 255, 255);"> so that /appConfigs` and all other APIs can be access controlled. Only authorized users have access to it. Note the user needs to add the admin role accordingly to the RBAC guide to control access to this endpoint, and in the future version of Pinot, a default admin role is planned to be added.</span></p><br>

### References
* https://lists.apache.org/thread/hsm0b2w8qr0sqy4rj1mfnnw286tslpzc


### Credits
* Xun Bai <bbbbear68@gmail.com> (finder)


## Pinot query endpoint and the realtime ingestion layer has a vulnerability in unprotected environments due to a groovy function support ## { #CVE-2022-26112 }

CVE-2022-26112 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-26112) [\[CVE json\]](./CVE-2022-26112.cve.json) [\[OSV json\]](./CVE-2022-26112.osv.json)



_Last updated: 2022-09-23T03:13:43.429Z_

### Affected

* Apache Pinot from Apache Pinot through 0.10.0


### Description

In 0.10.0 or older versions of Apache Pinot, Pinot query endpoint and realtime ingestion layer has a vulnerability in unprotected environments due to a groovy function support. In order to avoid this, we disabled the groovy function support by default from Pinot release 0.11.0. See https://docs.pinot.apache.org/basics/releases/0.11.0

### References
* https://lists.apache.org/thread/4pb0r12s2b68d78llk04yd8rh3qk5t9h


### Credits
* Apache Pinot would like to thank Haoruo Chen(chenhaoruo0128@gmail.com) for reporting the issue


## Pinot segment push endpoint has a vulnerability in unprotected environments ## { #CVE-2022-23974 }

CVE-2022-23974 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-23974) [\[CVE json\]](./CVE-2022-23974.cve.json) [\[OSV json\]](./CVE-2022-23974.osv.json)



_Last updated: 2022-04-05T19:51:49.065Z_

### Affected

* Apache Pinot from Apache Pinot through 0.9.3


### Description

In 0.9.3 or older versions of Apache Pinot segment upload path allowed segment directories to be imported into pinot tables. In pinot installations that allow open access to the controller a specially crafted request can potentially be exploited to cause disruption in pinot service.

Pinot release 0.10.0 fixes this. See https://docs.pinot.apache.org/basics/releases/0.10.0

### References
* https://lists.apache.org/thread/3dk8pf1n02p8oj2j3czbtchyjsf8khwr


### Credits
* Apache Pinot would like to thank bubblegumkk@qq.com, Kuiplatain@knownsec and FA1C0N@RPO_OFFICIAL for reporting the issue
