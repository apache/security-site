---
title: Apache Jena security advisories
description: Security information for Apache Jena
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Jena? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Jena).

You can read more about the security policy on:

- [Apache Jena security model](https://github.com/apache/jena/blob/main/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Possible bypass of guard for admin paths ## { #CVE-2026-150752 }

CVE-2026-150752 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150752) [\[CVE json\]](./CVE-2026-150752.cve.json) [\[OSV json\]](./CVE-2026-150752.osv.json)



_Last updated: 2026-12-17T13:11:46.820Z_

### Affected

* Apache Jena Fuseki through 6.3.0


### Description

<p><span>A vulnerability in Apache Jena Fuseki allows&nbsp;SERVICE operations to bypass restrictions on administration operations.</span></p><p><span>This issue affects Apache Jena Fuseki: through 6.3.0.</span></p><p>Users are recommended to upgrade to version 6.4.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/o60t2v6ch0pklh9shrrzm70lm8wn51vv


### Credits
* duck4nh (finder)


## SHACL SERVICE check bypass in Fuseki 6.3.0 ## { #CVE-2026-150738 }

CVE-2026-150738 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150738) [\[CVE json\]](./CVE-2026-150738.cve.json) [\[OSV json\]](./CVE-2026-150738.osv.json)



_Last updated: 2026-12-17T13:12:36.380Z_

### Affected

* Apache Jena Fuseki through 6.3.0


### Description

<p>Server-Side request forgery (SSRF) vulnerability in Apache Jena Fuseki.</p><p>This issue affects Apache Jena Fuseki, versions through 6.3.0.</p><p>Users are recommended to upgrade to version 6.4.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/40lkwbcq6fhjm7jlmjp0qwzox1ftj83m


### Credits
* zx (Jace) (finder)
* duck4nh (finder)


## SERVICE bypasses localhost-only administration controls ## { #CVE-2026-124324 }

CVE-2026-124324 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-124324) [\[CVE json\]](./CVE-2026-124324.cve.json) [\[OSV json\]](./CVE-2026-124324.osv.json)



_Last updated: 2026-11-24T18:47:50.208Z_

### Affected

* Apache Jena Fuseki through 6.2.0


### Description

<p>A vulnerability in Apache Jena Fuseki allows&nbsp;SERVICE operations to bypass restrictions on administration operations.</p><p>This issue affects Apache Jena Fuseki: from through 6.2.0.</p><p>Users are recommended to upgrade to version 6.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/810oqbb4t6kp9kngjdld9p5vn469c1lk


### Credits
* Abhishek Kushwaha (reporter)


## Excess memory allocation from malicious Thrift data ## { #CVE-2026-120502 }

CVE-2026-120502 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120502) [\[CVE json\]](./CVE-2026-120502.cve.json) [\[OSV json\]](./CVE-2026-120502.osv.json)



_Last updated: 2026-11-24T18:47:24.793Z_

### Affected

* Apache Jena through 6.2.0


### Description

<p>A vulnerability in Apache Jena can cause excess memory allocation from malicious Thrift data.</p><p>This issue affects Apache Jena: through 6.2.0.</p><p>Users are recommended to upgrade to version 6.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/fh6dpwv57lcct55bjs6yovhj5jrbwksj


### Credits
* Noriaki Iwasaki (finder)


## Improper input validation in SPARQL expressions can lead to excessive CPU/memory usage ## { #CVE-2026-103333 }

CVE-2026-103333 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103333) [\[CVE json\]](./CVE-2026-103333.cve.json) [\[OSV json\]](./CVE-2026-103333.osv.json)



_Last updated: 2026-11-24T11:20:09.490Z_

### Affected

* Apache Jena through 6.2.0


### Description

Improper input validation in some SPARQL functions available in Apache Jena ARQ allows users to submit SPARQL queries that cause excessive CPU and/or memory usage. &nbsp;This may be the result of intentionally malicious inputs in the query itself, or an expression applied over data that has been insufficiently validated/sanitised<br><br><div>Users are recommended to upgrade to version 6.3.0, which fixes this issue.</div>

### References
* https://lists.apache.org/thread.html/s239jhd4dbcfsw38ymv4603m2lycpl3g


### Credits
* The ASF (reporter)


## SPARQL Property Path optimisation can lead to excessive memory consumption. ## { #CVE-2026-97893 }

CVE-2026-97893 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97893) [\[CVE json\]](./CVE-2026-97893.cve.json) [\[OSV json\]](./CVE-2026-97893.osv.json)



_Last updated: 2026-11-24T11:04:56.973Z_

### Affected

* Apache Jena through 6.2.0


### Description

A Denial of Service (DoS) vulnerability exists in the ARQ SPARQL Query Optimiser in Apache Jena ARQ prior to version 6.3.0 that allows a SPARQL query to use that cause excessive memory usage.<div><div><br>Users are recommended to upgrade to version 6.3.0, which fixes this issue.</div></div><div><br></div><div>Users who are unable to upgrade immediately, especially those who operate a public facing SPARQL service/application backed by Apache Jena are recommended to configure the ARQ symbol&nbsp;<span>arq:optPathFlatten=false in their SPARQL execution context which disables the problematic optimisation.</span></div>

### References
* https://lists.apache.org/thread.html/5274tjc3dmntrcw88997lknlklmqopw8


### Credits
* The ASF (reporter)


## Web requests using SPARQL Update can escape file restrictions for graph data ## { #CVE-2026-86156 }

CVE-2026-86156 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86156) [\[CVE json\]](./CVE-2026-86156.cve.json) [\[OSV json\]](./CVE-2026-86156.osv.json)



_Last updated: 2026-11-24T18:46:38.738Z_

### Affected

* Apache Jena Fuseki through 6.2.0


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') can allow  SPARQL Update to access data from local server.</p><p><span>This issue affects Apache Jena Fuseki through 6.2.0.</span></p><p>Users are recommended to upgrade to version 6.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d7ghmpo9whqh1lh8jztrzyxodjr3g7tm


### Credits
* Kyle /EY of China (finder)
* MopMonk-AI (finder)
* Frédéric Pidancier (GAEL Systems) (finder)
* Huy Bùi (finder)


## SHACL validation can cause SSRF in SHACL SPARQL targets ## { #CVE-2026-86155 }

CVE-2026-86155 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86155) [\[CVE json\]](./CVE-2026-86155.cve.json) [\[OSV json\]](./CVE-2026-86155.osv.json)



_Last updated: 2026-11-24T18:45:20.177Z_

### Affected

* Apache Jena Fuseki through 6.2.0


### Description

<p>A vulnerability in Apache Jena Fuseki in the SHACL validation functionality cause server side request forgery (SSRF).</p><p>This issue affects Apache Jena Fuseki: through 6.2.0.</p><p>Users are recommended to upgrade to version 6.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/c26p602yxs8g5p6936o03ct7fwqvd90c


### Credits
* MopMonk-AI (finder)
* Immanuel Tikhonov (finder)


## Nested structures can lead to stack overflow in Turtle language syntax parsers ## { #CVE-2026-86154 }

CVE-2026-86154 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86154) [\[CVE json\]](./CVE-2026-86154.cve.json) [\[OSV json\]](./CVE-2026-86154.osv.json)



_Last updated: 2026-11-24T18:44:45.951Z_

### Affected

* Apache Jena through 6.2.0


### Description

<p>A vulnerability in Apache Jena allows arbitrary stack usage when parsing RDF Turtle-family languages.</p><p>This issue affects Apache Jena: through 6.2.0.</p><p>Users are recommended to upgrade to version 6.3.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/60mhht6ox7wh9oxlyj53zx3g94mn09pk


### Credits
* n0milk (finder)


## Web requests using SPARQL Update can escape file restrictions ## { #CVE-2026-61372 }

CVE-2026-61372 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-61372) [\[CVE json\]](./CVE-2026-61372.cve.json) [\[OSV json\]](./CVE-2026-61372.osv.json)



_Last updated: 2026-08-03T15:19:33.471Z_

### Affected

* Apache Jena Fuseki through 6.1.0


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Jena Fuseki.</p><p>This issue affects Apache Jena Fuseki: through 6.1.0.</p><p>Users are recommended to upgrade to version 6.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/h206tpxtbzts7m254og6ffqljjdjkm84


## Configuration files uploaded by administrative users are not check properly ## { #CVE-2025-50151 }

CVE-2025-50151 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-50151) [\[CVE json\]](./CVE-2025-50151.cve.json) [\[OSV json\]](./CVE-2025-50151.osv.json)



_Last updated: 2025-07-21T09:32:27.896Z_

### Affected

* Apache Jena through 5.4.0


### Description

<div>File access paths in configuration files uploaded by users with administrator access are not validated.</div><div><p>This issue affects Apache Jena version up to 5.4.0.</p><p>Users are recommended to upgrade to version 5.5.0, which does not allow arbitrary configuration upload.</p><br></div>

### References
* https://lists.apache.org/thread/12gks5z40gh9bszn1xk8mz34gz586xss


## Administrative users can create files outside the server directory space via the admin UI ## { #CVE-2025-49656 }

CVE-2025-49656 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-49656) [\[CVE json\]](./CVE-2025-49656.cve.json) [\[OSV json\]](./CVE-2025-49656.osv.json)



_Last updated: 2025-07-21T09:30:16.936Z_

### Affected

* Apache Jena through 5.4.0


### Description

<p>Users with administrator access can create databases files outside the files area of the Fuseki server.</p><p>This issue affects Apache Jena version up to 5.4.0.</p><p>Users are recommended to upgrade to version 5.5.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/qmm21som8zct813vx6dfd1phnfro6mwq


### Credits
* Noriaki Iwasaki; Cyber Defense Institute, Inc (reporter)


## Exposure of execution in script engine expressions. ## { #CVE-2023-32200 }

CVE-2023-32200 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-32200) [\[CVE json\]](./CVE-2023-32200.cve.json) [\[OSV json\]](./CVE-2023-32200.osv.json)



_Last updated: 2023-07-12T07:50:01.786Z_

### Affected

* Apache Jena from 3.7.0 through 4.8.0


### Description

There is insufficient restrictions of called script functions in Apache Jena
 versions 4.8.0 and earlier. It allows a 
remote user to execute javascript via a SPARQL query.<br><p>This issue affects Apache Jena: from 3.7.0 through 4.8.0.</p>

### References
* https://www.cve.org/CVERecord?id=CVE-2023-22665
* https://lists.apache.org/thread/7hg0t2kws3fyr75dl7lll8389xzzc46z


### Credits
* s3gundo of Alibaba (reporter)


## Exposure of arbitrary execution in script engine expressions. ## { #CVE-2023-22665 }

CVE-2023-22665 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-22665) [\[CVE json\]](./CVE-2023-22665.cve.json) [\[OSV json\]](./CVE-2023-22665.osv.json)



_Last updated: 2023-04-25T07:09:43.803Z_

### Affected

* Apache Jena through 4.7.0


### Description

There is insufficient checking of user queries in Apache Jena versions 4.7.0 and earlier, when invoking custom scripts. It allows a remote user to execute arbitrary javascript via a SPARQL query.

### References
* https://lists.apache.org/thread/s0dmpsxcwqs57l4qfs415klkgmhdxq7s


### Credits
* L3yx of Syclover Security Team (reporter)


## Apache Jena SDB allows arbitrary deserialisation via JDBC ## { #CVE-2022-45136 }

CVE-2022-45136 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-45136) [\[CVE json\]](./CVE-2022-45136.cve.json) [\[OSV json\]](./CVE-2022-45136.osv.json)



_Last updated: 2022-11-14T15:41:09.479Z_

### Affected

* Apache Jena SDB from unspecified through 3.17.0


### Description

Apache Jena SDB 3.17.0 and earlier is vulnerable to a JDBC Deserialisation attack if the attacker is able to control the JDBC URL used or cause the underlying database server to return malicious data.  The mySQL JDBC driver in particular is known to be vulnerable to this class of attack.  As a result an application using Apache Jena SDB can be subject to RCE when connected to a malicious database server.

Apache Jena SDB has been EOL since December 2020 and users should migrate to alternative options e.g. Apache Jena TDB 2

### References
* https://lists.apache.org/thread/mc77cdl5stgjtjoldk467gdf756qjt31


### Credits
* Apache Jena would like to thank Crilwa & LaNyer640 for reporting this issue


## Processing external DTDs ## { #CVE-2022-28890 }

CVE-2022-28890 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-28890) [\[CVE json\]](./CVE-2022-28890.cve.json) [\[OSV json\]](./CVE-2022-28890.osv.json)



_Last updated: 2022-05-05T08:34:36.622Z_

### Affected

* Apache Jena from Apache Jena through 4.4.0


### Description

A vulnerability in the RDF/XML parser of Apache Jena allows an attacker to cause an external DTD to be retrieved.  This issue affects Apache Jena version 4.4.0 and prior versions.  Apache Jena 4.2.x and 4.3.x do not allow external entities.

### References
* https://lists.apache.org/thread/h88oh642455wljo0p5jgzs9phk4gj878


### Credits
* Apache Jena would like to thank Feras Daragma, Avishag Shapira & Amit Laish (GE Digital, Cyber Security Lab) for their report.


## XML External Entity (XXE) vulnerability ## { #CVE-2021-39239 }

CVE-2021-39239 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-39239) [\[CVE json\]](./CVE-2021-39239.cve.json) [\[OSV json\]](./CVE-2021-39239.osv.json)



_Last updated: 2021-09-16T14:16:06.658Z_

### Affected

* Apache Jena from unspecified before 4.1.0


### Description

A vulnerability in XML processing in Apache Jena, in versions up to 4.1.0, may allow an attacker to execute XML External Entities (XXE), including exposing the contents of local files to a remote server.

### References
* https://lists.apache.org/thread.html/rf44d529c54ef1d0097e813f576a0823a727e1669a9f610d3221d493d%40%3Cusers.jena.apache.org%3E


## Display information UI XSS ## { #CVE-2021-33192 }

CVE-2021-33192 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-33192) [\[CVE json\]](./CVE-2021-33192.cve.json) [\[OSV json\]](./CVE-2021-33192.osv.json)



_Last updated: 2021-07-05T09:09:33.148Z_

### Affected

* Apache Jena Fuseki at Apache Jena Fuseki2 2.0.0 to 4.0.0


### Description

A vulnerability in the HTML pages of Apache Jena Fuseki allows an attacker to execute arbitrary javascript on certain page views.  This issue affects Apache Jena Fuseki from version 2.0.0 to version 4.0.0 (inclusive).

### References
* https://lists.apache.org/thread.html/r684d8943d755a96fe90f8cd8df196737b6bde3f2b74e15a9bd479975%40%3Cusers.jena.apache.org%3E


### Credits
* Apache Jena would like to thank Luka Safonov for reporting this issue.
