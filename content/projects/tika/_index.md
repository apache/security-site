---
title: Apache Tika security advisories
description: Security information for Apache Tika
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Tika? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Tika).

You can read more about the security policy on:

- [Apache Tika security model](https://tika.apache.org/security-model.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Crafted file can make Tesseract OCR read other image files on the host ## { #CVE-2026-149058 }

CVE-2026-149058 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149058) [\[CVE json\]](./CVE-2026-149058.cve.json) [\[OSV json\]](./CVE-2026-149058.osv.json)



_Last updated: 2026-12-14T11:23:03.642Z_

### Affected

* Apache Tika from 2.0.0-ALPHA before 3.4.0
* Apache Tika from 4.0.0-alpha-1 before 4.3.0
* Apache Tika from 1.7 through 1.28.5


### Description

External Control of File Name or Path in the Tesseract OCR parser in Apache Tika 1.7 through 3.3.3 and 4.0.0-alpha-1 through 4.2.0 <br>  on all platforms allows an attacker who can supply a file to obtain the recognized text of other image files readable by the Tika <br>  process, and to learn whether a given path exists, via a crafted file that is not an image. Tika passed such files to the tesseract<br>  program, which treats input it does not recognize as an image as a list of image file paths and runs OCR on each. The crafted file<br>  may be embedded in another document. Only files that Tesseract can decode as images are exposed, and only installations where <br>  Tesseract is installed and OCR is enabled are affected.<br><br>  Users are recommended to upgrade to version 3.4.0 or 4.3.0, which fixes this issue. Users who cannot upgrade can turn OCR off or <br>  run Tika where Tesseract is not installed.<br>

### References
* https://lists.apache.org/thread.html/zxbcoqtk1sfgm8pc7tydztmjj9plltwq


### Credits
* ashkite (finder)


## tika-server chunked uploads exceed maxRequestSizeBytes on disk ## { #CVE-2026-149053 }

CVE-2026-149053 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149053) [\[CVE json\]](./CVE-2026-149053.cve.json) [\[OSV json\]](./CVE-2026-149053.osv.json)



_Last updated: 2026-12-14T11:21:43.094Z_

### Affected

* Apache Tika from 4.0.0 before 4.2.0


### Description

Allocation of Resources Without Limits or Throttling in tika-server in Apache Tika 4.0.0 through 4.1.0 on all platforms allows a <br>  client to consume temporary disk space beyond the configured maxRequestSizeBytes limit via a request body sent with chunked <br>  transfer encoding. The server rejected the over-limit request, but the remainder of the body was still read and written to <br>  temporary storage.<br><br>  Clients of tika-server are expected to be trusted; this issue is accepted because a limit set by the operator was not applied.<br><br>  Users are recommended to upgrade to version 4.2.0, which fixes this issue. Users who cannot upgrade can enforce a request-size <br>  limit at a reverse proxy.

### References
* https://lists.apache.org/thread.html/kldhcss3o6q1vgdx40nydyyof4p5ogwv


### Credits
* HaTaeHoon (@dpfkdlemtp) (finder)


## Package-depth and expansion-ratio limits not enforced in RecursiveParserWrapper ## { #CVE-2026-149050 }

CVE-2026-149050 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149050) [\[CVE json\]](./CVE-2026-149050.cve.json) [\[OSV json\]](./CVE-2026-149050.osv.json)



_Last updated: 2026-12-14T11:20:43.548Z_

### Affected

* Apache Tika from 3.0.0-BETA2 before 3.4.0
* Apache Tika from 4.0.0-alpha-1 before 4.2.0


### Description

Allocation of Resources Without Limits or Throttling in RecursiveParserWrapper in Apache Tika 3.0.0-BETA2 through 3.3.3 and <br>  4.0.0-alpha-1 through 4.1.0 on all platforms allows an attacker who can supply a file to exceed the documented limits on <br>  nested-package depth and output expansion ratio via a crafted file parsed through the /rmeta endpoint of tika-server or tika-app <br>  -J. The limits were applied on other parse paths but not on this one.<br><br>  Apache Tika does not treat resource exhaustion inside a single parse as a vulnerability in general; this issue is accepted because <br>  a documented limit was not applied.<br><br>  Users are recommended to upgrade to version 3.4.0 or 4.2.0, which fixes this issue.

### References
* https://lists.apache.org/thread.html/d10qj099pvj57r4ol8xqhfprw81md55x


### Credits
* Girish Konda (finder)


## tika-server validates client certificates against the JVM default trust store when none is configured ## { #CVE-2026-149049 }

CVE-2026-149049 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149049) [\[CVE json\]](./CVE-2026-149049.cve.json) [\[OSV json\]](./CVE-2026-149049.osv.json)



_Last updated: 2026-12-14T11:18:42.738Z_

### Affected

* Apache Tika from 4.0.0-alpha-1 before 4.0.0


### Description

Improper Certificate Validation in tika-server in Apache Tika 4.0.0-alpha-1 and 4.0.0-beta-1 on all platforms allows a client <br>  holding a certificate issued by any public certificate authority to authenticate to the server via a configuration in which <br>  clientAuthenticationRequired is true and the trust store is missing or incompletely configured. In that configuration the server <br>  started and validated client certificates against the JVM's default trust store. Apache Tika 3.x is not affected.<br><br>  Users are recommended to upgrade to version 4.0.0, which fixes this issue.

### References
* https://lists.apache.org/thread.html/yptg2twrvcs716fr2tth3t0gp8m4xnob


## tika-grpc does not enforce client-certificate requirement when trust collection is missing ## { #CVE-2026-148997 }

CVE-2026-148997 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-148997) [\[CVE json\]](./CVE-2026-148997.cve.json) [\[OSV json\]](./CVE-2026-148997.osv.json)



_Last updated: 2026-12-14T11:17:26.943Z_

### Affected

* Apache Tika from 3.0.0-BETA2 before 4.0.0


### Description

Missing Authentication for Critical Function in tika-grpc in Apache Tika 3.0.0-BETA2 through 3.3.2, 4.0.0-alpha-1 and 4.0.0-beta-1 <br>  on all platforms allows a client with network access to call the gRPC service without a client certificate via a server started <br>  with --client-auth-required but without a readable --trust-cert-collection file, or with --client-auth-required but without <br>  --secure.<br><br>  Users are recommended to upgrade to version 3.3.3 or 4.0.0, which fixes this issue. Users who cannot upgrade should confirm that <br>  both --secure and a valid --trust-cert-collection are set.

### References
* https://lists.apache.org/thread.html/883tzhxmym0x7pmdyck03flgh9vr1w91


### Credits
* Priyank Nigam Affiliation: Microsoft Security Engineering (finder)


## unpack endpoint in tika-server allows configuration with unsecureFeatures=false ## { #CVE-2026-66756 }

CVE-2026-66756 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66756) [\[CVE json\]](./CVE-2026-66756.cve.json) [\[OSV json\]](./CVE-2026-66756.osv.json)



_Last updated: 2026-07-30T19:18:03.257Z_

### Affected

* Apache Tika from 4.0.0-alpha-1 before 4.0.0-beta-1


### Description

<p>Improper Protection of Alternate Path vulnerability in Apache Tika.</p><p>This issue affects Apache Tika: from 4.0.0-alpha-1 before 4.0.0-beta-1.</p><p>Users are recommended to upgrade to version 4.0.0-beta-1, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/ynjg5lxwhqpc83pczf5y5561o2l4o568


### Credits
* George Chen discovered this issue and proposed fixes (finder)


## Arbitrary Local File Read in ISArchiveParser ## { #CVE-2026-66755 }

CVE-2026-66755 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66755) [\[CVE json\]](./CVE-2026-66755.cve.json) [\[OSV json\]](./CVE-2026-66755.osv.json)



_Last updated: 2026-09-01T12:05:16.381Z_

### Affected

* Apache Tika from 1.8 before 3.3.2
* Apache Tika from 4.0.0-alpha-1 before 4.0.0-beta-1


### Description

Relative Path Traversal in the ISA-Tab parser in Apache Software Foundation Apache Tika from 1.8 through 3.3.1, and 4.0.0-alpha-1, allows an attacker who can place files in a directory that the application subsequently parses to read arbitrary files accessible to the Tika process and have their contents emitted into the extracted text output, via a "Study Assay File Name" value in the ISA-Tab investigation file that traverses outside the dataset directory. Users are recommended to upgrade to version 3.3.2 or 4.0.0-beta-1, which fixes this issue.<br><br>

### References
* https://lists.apache.org/thread/0hcctcp9s5lxgq2ookp4o6chltk99f8r


### Credits
* Reported by BugQore, who supplied a patch in PR #2873. (finder)
* Independently reported with proposed fix by n0mi1k. (finder)


## Update to CVE-2025-54988 to expand scope of artifacts affected ## { #CVE-2025-66516 }

CVE-2025-66516 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-66516) [\[CVE json\]](./CVE-2025-66516.cve.json) [\[OSV json\]](./CVE-2025-66516.osv.json)



_Last updated: 2025-12-30T15:07:41.528Z_

### Affected

* Apache Tika core from 1.13 through 3.2.1
* Apache Tika parsers from 1.13 before 2.0.0
* Apache Tika PDF parser module from 2.0.0 through 3.2.1


### Description

Critical XXE in Apache Tika tika-core (1.13-3.2.1), tika-pdf-module (2.0.0-3.2.1) and tika-parsers (1.13-1.28.5) modules on all platforms allows an attacker to carry out XML External Entity injection via a crafted XFA file inside of a PDF. <br><br>This CVE covers the same vulnerability as in&nbsp;CVE-2025-54988. However, this CVE expands the scope of affected packages in two ways. <br><br>First, while the entrypoint for the vulnerability was the tika-parser-pdf-module as reported in CVE-2025-54988, the vulnerability and its fix were in tika-core. Users who upgraded the tika-parser-pdf-module but did not upgrade tika-core to &gt;= 3.2.2 would still be vulnerable. <br><br>Second, the original report failed to mention that in the 1.x Tika releases, the PDFParser was in the "org.apache.tika:tika-parsers" module.

### References
* https://lists.apache.org/thread/s5x3k93nhbkqzztp1olxotoyjpdlps9k
* https://cve.org/CVERecord?id=CVE-2025-54988


## XXE vulnerability in PDFParser's handling of XFA ## { #CVE-2025-54988 }

CVE-2025-54988 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-54988) [\[CVE json\]](./CVE-2025-54988.cve.json) [\[OSV json\]](./CVE-2025-54988.osv.json)



_Last updated: 2025-08-28T17:43:30.753Z_

### Affected

* Apache Tika PDF parser module from 1.13 through 3.2.1


### Description

Critical XXE in Apache Tika (tika-parser-pdf-module) in Apache Tika 1.13 through and including 3.2.1 on all platforms allows an attacker to carry out XML External Entity injection via a crafted XFA file inside of a PDF. An attacker may be able to read sensitive data or trigger malicious requests to internal resources or third-party servers. Note that the tika-parser-pdf-module is used as a dependency in several Tika packages including at least: tika-parsers-standard-modules, tika-parsers-standard-package, tika-app, tika-grpc and tika-server-standard.<br><br>Users are recommended to upgrade to version 3.2.2, which fixes this issue.

### References
* https://lists.apache.org/thread/8xn3rqy6kz5b3l1t83kcofkw0w4mmj1w


### Credits
* Paras Jain and Yakov Shafranovich of Amazon. (reporter)


## Incomplete fix and new regex DoS in StandardsExtractingContentHandler ## { #CVE-2022-33879 }

CVE-2022-33879 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-33879) [\[CVE json\]](./CVE-2022-33879.cve.json) [\[OSV json\]](./CVE-2022-33879.osv.json)



_Last updated: 2022-06-27T21:35:12.489Z_

### Affected

* Apache Tika from Apache Tika before 2.4.1


### Description

The initial fixes in CVE-2022-30126 and CVE-2022-30973 for regexes in the StandardsExtractingContentHandler were insufficient, and we found a separate, new regex DoS in a different regex in the StandardsExtractingContentHandler. These are now fixed in 1.28.4 and 2.4.1.

### References
* https://lists.apache.org/thread/wfno8mf5nlcvbs78z93q9thgrm30wwfh


### Credits
* This incomplete fix was discovered and reported by the CodeQL team member [@atorralba (Tony Torralba)](https://github.com/atorralba) and [@jarlob (Jaroslav Lobačevski)](https://github.com/jarlob) from Github Security Lab.  The new ReDos was discovered by the Apache Tika team.


## Missing fix for CVE-2022-30126 in 1.28.2 ## { #CVE-2022-30973 }

CVE-2022-30973 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-30973) [\[CVE json\]](./CVE-2022-30973.cve.json) [\[OSV json\]](./CVE-2022-30973.osv.json)



_Last updated: 2022-05-31T13:14:46.730Z_

### Affected

* Apache Tika from Apache Tika through 1.28.2


### Description

We failed to apply the fix for CVE-2022-30126 to the 1.x branch in the 1.28.2 release.  In Apache Tika, a regular expression in the StandardsText class, used by the StandardsExtractingContentHandler could lead to a denial of service caused by backtracking on a specially crafted file. This only affects users who are running the StandardsExtractingContentHandler, which is a non-standard handler.  This is fixed in 1.28.3.

### References
* https://lists.apache.org/thread/gqvb5t4p7tmdpl0y5bdbf72pgxj04h7p


### Credits
* This issue was reported by Cathy Hu, SUSE Software Solutions Germany GmbH.


## Apache Tika Regular Expression Denial of Service in Standards Extractor ## { #CVE-2022-30126 }

CVE-2022-30126 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-30126) [\[CVE json\]](./CVE-2022-30126.cve.json) [\[OSV json\]](./CVE-2022-30126.osv.json)



_Last updated: 2022-05-16T16:58:52.830Z_

### Affected

* Apache Tika from Apache Tika through 1.28.1


### Description

In Apache Tika, a regular expression in our StandardsText class, used by the StandardsExtractingContentHandler could lead to a denial of service caused by backtracking on a specially crafted file. This only affects users who are running the StandardsExtractingContentHandler, which is a non-standard handler.  This is fixed in 1.28.2 and 2.4.0

### References
* https://lists.apache.org/thread/dh3syg68nxogbmlg13srd6gjn3h2z6r4


### Credits
* This issue was discovered and reported by the CodeQL team members [@atorralba (Tony Torralba)](https://github.com/atorralba) and [@joefarebrother (Joseph Farebrother)](https://github.com/joefarebrother).


## Apache Tika BPGParser Memory Usage DoS ## { #CVE-2022-25169 }

CVE-2022-25169 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-25169) [\[CVE json\]](./CVE-2022-25169.cve.json) [\[OSV json\]](./CVE-2022-25169.osv.json)



_Last updated: 2022-05-16T16:59:35.802Z_

### Affected

* Apache Tika from Apache Tika through 1.28.1


### Description

The BPG parser in versions of Apache Tika before 1.28.2 and 2.4.0 may allocate an unreasonable amount of memory on carefully crafted files.


### References
* https://lists.apache.org/thread/t3tb51sf0k2pmbnzsrrrm23z9r1c10rk


## Infinite loop in Apache Tika's MP3 parser ## { #CVE-2021-28657 }

CVE-2021-28657 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-28657) [\[CVE json\]](./CVE-2021-28657.cve.json) [\[OSV json\]](./CVE-2021-28657.osv.json)



_Last updated: 2021-03-31T07:34:07.284Z_

### Affected

* Apache Tika from Apache Tika before 1.26


### Description

A carefully crafted or corrupt file may trigger an infinite loop in Tika's MP3Parser up to and including Tika 1.25. Apache Tika users should upgrade to 1.26 or later.

### References
* https://lists.apache.org/thread.html/r915add4aa52c60d1b5cf085039cfa73a98d7fae9673374dfd7744b5a%40%3Cdev.tika.apache.org%3E


### Credits
* Apache Tika would like to thank Khaled Nassar for reporting this issue.
