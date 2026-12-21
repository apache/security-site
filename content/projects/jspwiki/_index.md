---
title: Apache JSPWiki security advisories
description: Security information for Apache JSPWiki
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache JSPWiki? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=JSPWiki).

You can read more about the security policy on:

- [Apache JSPWiki security model](https://github.com/apache/jspwiki/blob/master/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## XSS in Markdown inline image rendering ## { #CVE-2026-125949 }

CVE-2026-125949 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-125949) [\[CVE json\]](./CVE-2026-125949.cve.json) [\[OSV json\]](./CVE-2026-125949.osv.json)



_Last updated: 2026-11-25T09:50:44.320Z_

### Affected

* Apache JSPWiki from 2.11.0 through 3.0.0


### Description

Cross Site Scripting (XSS) in the Markdown renderer of Apache JSPWiki 2.11.0 through 3.0.0 on all platforms, when the Markdown syntax is enabled, allows an attacker who can edit a page to execute javascript in the browser of a visitor of that page. The text and the url of an inline image were written into the attributes of the img element without encoding.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue. A fix was also backported to 2.12.6

### References
* https://lists.apache.org/thread.html/2dbzm7d71c0xbr65997dk49r9wr6j3xn


## XSS in ListLocksPlugin ## { #CVE-2026-125741 }

CVE-2026-125741 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-125741) [\[CVE json\]](./CVE-2026-125741.cve.json) [\[OSV json\]](./CVE-2026-125741.osv.json)



_Last updated: 2026-11-25T10:13:32.178Z_

### Affected

* Apache JSPWiki from 2.10.2 through 3.0.0


### Description

<div>Cross Site Scripting (XSS) in ListLocksPlugin in Apache JSPWiki 2.10.2 through 3.0.0 on all platforms allows an attacker to execute javascript in the browser of a visitor of a page that uses the plugin.&nbsp;</div><div><br></div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/430998fvf96qg8b4fyn81knv0cfl2orb


### Credits
* Ivan "Steph" Iushkevich (finder)


## Reflected XSS in Group.jsp via legacy 210 skin ## { #CVE-2026-122121 }

CVE-2026-122121 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-122121) [\[CVE json\]](./CVE-2026-122121.cve.json) [\[OSV json\]](./CVE-2026-122121.osv.json)



_Last updated: 2026-11-25T10:01:44.022Z_

### Affected

* Apache JSPWIKI from 2.10.0 before 3.0.0


### Description

<div>Cross Site Scripting (XSS) in 2.10 Legacy Theming in Apache JSPWIKI version 2.10.0 through 3.0.0 on all platforms allows specially crafted filenames of uploaded attachments to potentially render unescaped html or javascript to the browser.</div><div><br></div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/ncoj78ckl45olsvml5ndrr9fvc58jbto


### Credits
* Eshan Singh (R0X4R) https://github.com/R0X4R (finder)


## Blog RSS may disclose ACL-protected entries ## { #CVE-2026-111983 }

CVE-2026-111983 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111983) [\[CVE json\]](./CVE-2026-111983.cve.json) [\[OSV json\]](./CVE-2026-111983.osv.json)



_Last updated: 2026-12-14T12:56:31.665Z_

### Affected

* Apache JSPWIKI at 3.0.0


### Description

Access Control List bypass in Default RSS Generator in Apache JSPWIKI 2.12.5 and earlier and 3.0.0 on all platforms allows access to information that may bypass page level access control lists via the RSS and ATOM feeds (if enabled).<br>Users are recommended to upgrade to version 2.12.6 or 3.0.1 which fixes this issue.

### References
* https://lists.apache.org/thread/7y2dgo7x1qgf8thdn5hbwyxnk5jx8v3s


### Credits
* Masumi Tanaka (finder)


## CsrfProtectionFilter not applied in 3.0.0 ## { #CVE-2026-82359 }

CVE-2026-82359 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82359) [\[CVE json\]](./CVE-2026-82359.cve.json) [\[OSV json\]](./CVE-2026-82359.osv.json)



_Last updated: 2026-11-25T10:07:59.689Z_

### Affected

* Apache JSPWIKI at 3.0.0


### Description

Cross Site Request Forgery protections are improperly configured in jspwiki.war in Apache JSPWIKI 3.0.0 on all platforms allows attacker to bypass protections for CSRF. A work around exists for existing deployments.<br>Users are recommended to upgrade to version 3.0.1 which fixes this issue.

### References
* https://lists.apache.org/thread.html/22kp8zg0pfbfzjzkbyrxbgckt1por1bl


### Credits
* n0mi1k (finder)


## Session fixation in the login flow ## { #CVE-2026-78114 }

CVE-2026-78114 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78114) [\[CVE json\]](./CVE-2026-78114.cve.json) [\[OSV json\]](./CVE-2026-78114.osv.json)



_Last updated: 2026-11-25T10:22:15.166Z_

### Affected

* Apache JSPWiki from 2.10.0 through 3.0.0


### Description

<p>Session Fixation in the login flow of Apache JSPWiki versions 2.10 through 3.0.0 on all platforms. The session identifier was not replaced when a user authenticated, so an attacker who could set a known session identifier in the browser of a victim could use the same identifier after the victim logged in.</p><p>Users are recommended to upgrade to version 3.0.1 (3.x) or 2.12.6 (2.x), which fix this issue.</p>

### References
* https://lists.apache.org/thread.html/n43zhkpnphlksm12w7ndx4d87s7wdffv


## Token exposure ## { #CVE-2026-78111 }

CVE-2026-78111 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78111) [\[CVE json\]](./CVE-2026-78111.cve.json) [\[OSV json\]](./CVE-2026-78111.osv.json)



_Last updated: 2026-11-25T10:02:57.876Z_

### Affected

* Apache JSPWIKI from 2.10.0 through 3.0.0


### Description

<div>Token Exposure in AttachmentTab.jsp in Apache JSPWIKI in the effected version on all platforms exposes the Cross Site Request Forgery protected token via the address bar.</div><div><br></div>Users are recommended to upgrade to version 3.0.1 which fixes this issue.

### References
* https://lists.apache.org/thread.html/o9o3chszhj17gs5rd689dhc020dpsh46


## Stored CSS injection ImagePlugin ## { #CVE-2026-78110 }

CVE-2026-78110 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78110) [\[CVE json\]](./CVE-2026-78110.cve.json) [\[OSV json\]](./CVE-2026-78110.osv.json)



_Last updated: 2026-11-25T10:00:44.618Z_

### Affected

* Apache JSPWIKI from 2.1.4 before 3.0.0


### Description

<div>Cascading Style Sheet injection in Image plugin in Apache JSPWIKI versions 2.1.4 through 3.0.0 on all platforms allows an authenticated attacker to edit an page and fool users into clickjacking/phishing attacks.</div><div><br></div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/xdzbn4gd1zy3969o5hht52o513z1d9qq


## Tika indexing causing resource exhaustion ## { #CVE-2026-78108 }

CVE-2026-78108 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78108) [\[CVE json\]](./CVE-2026-78108.cve.json) [\[OSV json\]](./CVE-2026-78108.osv.json)



_Last updated: 2026-11-25T09:59:45.629Z_

### Affected

* Apache JSPWIKI from 2.11.0.M7 before 3.0.0


### Description

Resource Exhaustion in Tika Search provider in Apache JSPWIKI versions 2.11.0.M7 through 3.0.0 on all platforms allows attackers to upload specifically crafted attachments that expiolt a known issue with Tika that leads to resource (system memory) exhaustion, causing denial of service.<br>Users are recommended to either stop using the Tika provider in favor of another available provider or ti upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/46mxhmco5d64gk8qylrcvpp99dkbor57


## WYSIWYG editors XSS ## { #CVE-2026-78105 }

CVE-2026-78105 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78105) [\[CVE json\]](./CVE-2026-78105.cve.json) [\[OSV json\]](./CVE-2026-78105.osv.json)



_Last updated: 2026-11-25T09:48:52.092Z_

### Affected

* Apache JSPWIKI from 2.10.0 through 3.0.0


### Description

Cross Site Scripting/injection in WYSIWYG editor in Apache JSPWIKI from 2.10 through 3.0.0 on all platforms allows attacker to inject html or javascript outside of the textarea bounds used for rendering.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/x9qc2k11q1yhf10zrcjkzbnn646dtyj9


## Unsafe reflection causes Denial of Service ## { #CVE-2026-78102 }

CVE-2026-78102 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78102) [\[CVE json\]](./CVE-2026-78102.cve.json) [\[OSV json\]](./CVE-2026-78102.osv.json)



_Last updated: 2026-11-25T10:15:50.257Z_

### Affected

* Apache JSPWiki from 1.6.1 through 3.0.0


### Description

Denial of Service in DefaultPluginManager in Apache JSPWIKI versions prior to the fixed version on all platforms allows an attacker to spawn multiple threads until resource exhaustion or to class load any class on the classpath and creating an instance of it.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/2m3h6gq294w8x3lhcnvml9414k916oht


### Credits
* MopMonk-AI (finder)


## CsrfProtectionFilter improperly implemented on specific pages ## { #CVE-2026-78099 }

CVE-2026-78099 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78099) [\[CVE json\]](./CVE-2026-78099.cve.json) [\[OSV json\]](./CVE-2026-78099.osv.json)



_Last updated: 2026-11-25T10:18:50.098Z_

### Affected

* Apache JSPWIKI from 2.11.0 through 3.0.0


### Description

Cross Site Request Forgery in multiple components in Apache JSPWIKI on the specified versions on all platforms allows an attacker to bypass CSRF protections under specific conditions and http methods.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/krqnqr38j2b38dr2y0j236oyt0ldoc57


## Page level ACL bypass ## { #CVE-2026-78098 }

CVE-2026-78098 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78098) [\[CVE json\]](./CVE-2026-78098.cve.json) [\[OSV json\]](./CVE-2026-78098.osv.json)



_Last updated: 2026-11-25T10:20:40.594Z_

### Affected

* Apache JSPWIKI from 2.5.54 through 3.0.0


### Description

Wiki page level access control list bypass in Apache JSPWIKI versions prior to 3.0.1 on all platforms allows an attacker to bypass page level access controls through a specifically crafted wiki page.<br>Users are recommended to upgrade to version 3.0.1 which fixes this issue.

### References
* https://lists.apache.org/thread.html/w3nfhklgoxlg2nspvvwnmnb19sgvr4vq


## Cross Site Scripting in PageTab ## { #CVE-2026-78096 }

CVE-2026-78096 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78096) [\[CVE json\]](./CVE-2026-78096.cve.json) [\[OSV json\]](./CVE-2026-78096.osv.json)



_Last updated: 2026-11-25T10:26:34.684Z_

### Affected

* Apache JSPWIKI from 2.10.0 through 3.0.0


### Description

<div>Cross Site Scripting/Injection in PageTab.jsp in Apache JSPWIKI versions 2.10 through 3.0.0 on all platforms allows an attacker to make a specially crafted wiki page and share a custom URL that bypasses html and javascript encoding techniques, enabling render and execution in the browser.</div><div><br></div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/4hhd1z5rkvd237vfp1s34wj99vr0hvr8


### Credits
* CyanM0un (GitHub: CyanM0un) (finder)


## XSS in Markdown PluginContent ## { #CVE-2026-78095 }

CVE-2026-78095 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78095) [\[CVE json\]](./CVE-2026-78095.cve.json) [\[OSV json\]](./CVE-2026-78095.osv.json)



_Last updated: 2026-11-25T10:29:35.751Z_

### Affected

* Apache JSPWIKI from 2.4.0 through 3.0.0


### Description

Cross Site Scripting in Markdown renderer in Apache JSPWIKI 2.4 through 3.0.0 on all platforms allows attacker to bypass html encoding techniques to potentially render raw html or javascript in the browser.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/vwfnpv4wfoh7768g4bmdsng55bj8c1rv


## XSS in SampleAjaxPlugin ## { #CVE-2026-78094 }

CVE-2026-78094 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78094) [\[CVE json\]](./CVE-2026-78094.cve.json) [\[OSV json\]](./CVE-2026-78094.osv.json)



_Last updated: 2026-11-25T10:31:10.907Z_

### Affected

* Apache JSPWIKI from 2.10.0 through 3.0.0


### Description

<div>Cross Site scripting/injection in SampleAjaxPlugin in Apache JSPWIKI on all versions prior to 3.0.1 on all platforms allows attacker to bypass page encoding, potentially rendering raw html or javascript on the page</div><div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.</div>

### References
* https://lists.apache.org/thread.html/00x1lrqp3dy4xdb9465drqt7v040b0tl


### Credits
* Ivan "Steph" Iushkevich (finder)


## XSS in WeblogPlugin ## { #CVE-2026-78093 }

CVE-2026-78093 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78093) [\[CVE json\]](./CVE-2026-78093.cve.json) [\[OSV json\]](./CVE-2026-78093.osv.json)



_Last updated: 2026-11-25T10:34:05.752Z_

### Affected

* Apache JSPWIKI from 1.0.0 through 3.0.0


### Description

Cross Site Scripting/injection in WeblogPlugin in Apache JSPWIKI on all versions previous to 3.0.1 on all platforms allows an attack to bypass content encodingf mechanisms to render raw html or javascript onto the page.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/qkor5jn3kwr3s9lzf7sr42cxppxhwh7q


### Credits
* mhsn.iranmanesh@gmail.com (finder)


## XSS in AttachmentServlet ## { #CVE-2026-78092 }

CVE-2026-78092 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78092) [\[CVE json\]](./CVE-2026-78092.cve.json) [\[OSV json\]](./CVE-2026-78092.osv.json)



_Last updated: 2026-11-25T10:36:06.265Z_

### Affected

* Apache JSPWIKI from 1.0.0 through 3.0.0


### Description

<div>Stored XSS/Cross Site Scripting/Injection in the attachment servlet in Apache JSPWIKI on all platforms, all previous versions allows an attacker to upload a malicious HTML file and then potentially have it rendered in browser due to lax rules of rendering inline vs a file download.</div><div><br></div>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/vbc918nl5md077l09sbgqf2mog85ry61


## XSS in ReferringUndefinedPagesPlugin ## { #CVE-2026-78091 }

CVE-2026-78091 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78091) [\[CVE json\]](./CVE-2026-78091.cve.json) [\[OSV json\]](./CVE-2026-78091.osv.json)



_Last updated: 2026-11-25T10:36:50.613Z_

### Affected

* Apache JSPWIKI from 2.10 through 3.0.0


### Description

Cross Site scripting/injection in ReferringUndefinedPagesPlugin in Apache JSPWIKI on all platforms allows specific fields in the plugin to render unescaped content to the browser.<br>Users are recommended to upgrade to version 3.0.1 which fixes this issue.

### References
* https://lists.apache.org/thread.html/l9rj2675dy4bk1tzd6psq5trc5kylqt5


## XSS InsertPage ## { #CVE-2026-78090 }

CVE-2026-78090 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78090) [\[CVE json\]](./CVE-2026-78090.cve.json) [\[OSV json\]](./CVE-2026-78090.osv.json)



_Last updated: 2026-11-25T10:37:54.746Z_

### Affected

* Apache JSPWiki from 2.1.37 through 3.0.0


### Description

Cross Site Scripting/Injection in Apache JSPWIKI versions 2.X to 3.0.0 inclusive on all platforms allows an attacker to potentially render unescaped inputs to the browser when creating a new page.<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.



### References
* https://lists.apache.org/thread.html/7c73185f3jd9tdj65fsk71thojjd3o4d


## XSS in SvnStyleDiffProvider ## { #CVE-2026-78089 }

CVE-2026-78089 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78089) [\[CVE json\]](./CVE-2026-78089.cve.json) [\[OSV json\]](./CVE-2026-78089.osv.json)



_Last updated: 2026-11-25T10:39:14.863Z_

### Affected

* Apache JSPWiki at 3.0.0


### Description

Injection/Cross Site Scripting potential in SvnStyleDiffProvider in Apache JSPWIKI 3.0.0 on all platforms allows improperly formatted content to render within the browser, potentially exposing javascript based exploits.&nbsp;<br>Users are recommended to upgrade to version 3.0.1, which fixes this issue.

### References
* https://lists.apache.org/thread.html/cgmvt5w74jjg3tw7oltn178zym8q57zr


### Credits
* CyanM0un (GitHub: CyanM0un) (finder)


## Stored XSS via Image Plugin ## { #CVE-2026-71903 }

CVE-2026-71903 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71903) [\[CVE json\]](./CVE-2026-71903.cve.json) [\[OSV json\]](./CVE-2026-71903.osv.json)



_Last updated: 2026-12-11T20:37:19.331Z_

### Affected

* Apache JSPWiki through 2.12.4


### Description

Cross Site Scripting (XSS) in JSPWIKI in versions 2.12.4 and older. allows attacker to execute javascript via injection using the image plugin.<br>Users are recommended to upgrade to version 2.12.5, which fixes this issue.

### References
* https://lists.apache.org/thread.html/c12o65gmqxp0qxcqknlymlrrmqtxpryv


### Credits
* Geo <cve@sageby.com> (finder)
* Justin Ng from Cyber Security Agency of Singapore / Inland Reveue Authority of Singapore (finder)


## XSS vulnerability (Group.jsp) ## { #CVE-2026-71902 }

CVE-2026-71902 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71902) [\[CVE json\]](./CVE-2026-71902.cve.json) [\[OSV json\]](./CVE-2026-71902.osv.json)



_Last updated: 2026-11-25T10:42:50.576Z_

### Affected

* Apache JSPWiki through 2.12.4


### Description

Cross Site Scripting (XSS) in Group.jsp in Apache JSPWIKI on versions older than 2.12.5 allows attacker to execute javascript via a specially crafted url<br>Users are recommended to upgrade to version 2.12.5, which fixes this issue.

### References
* https://lists.apache.org/thread.html/6hogo38zn83b4q4jm5y8yd8788c6gdvj


### Credits
* Keith Lee from Foregenix (finder)


## XSS vulnerability on Edit.jsp ## { #CVE-2026-71501 }

CVE-2026-71501 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71501) [\[CVE json\]](./CVE-2026-71501.cve.json) [\[OSV json\]](./CVE-2026-71501.osv.json)



_Last updated: 2026-11-25T10:44:38.339Z_

### Affected

* Apache JSPWiki through 2.12.4


### Description

<p>Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Apache JSPWiki.</p><p>This issue affects Apache JSPWiki: through 2.12.4.</p><p>Users are recommended to upgrade to version 2.12.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/dlzoopv20jl1try8l92q67ztcbsrjs1v


### Credits
* Keith Lee from Foregenix (finder)


## Markdown parser allows XSS injection in Markdown error processing ## { #CVE-2026-48910 }

CVE-2026-48910 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48910) [\[CVE json\]](./CVE-2026-48910.cve.json) [\[OSV json\]](./CVE-2026-48910.osv.json)



_Last updated: 2026-07-30T12:19:35.157Z_

### Affected

* Apache JSPWiki through 2.12.3


### Description

<p>A carefully crafted editing request could trigger an XSS vulnerability 
on Apache JSPWiki when parsing errors on the markdown renderer, which 
could allow the attacker to execute javascript in the victim's browser 
and get some sensitive information about the victim.
</p><p>This issue affects Apache JSPWiki: through 2.12.3.</p><p>Users are recommended to upgrade to version 2.12.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/yvbdjnocw5qq3xkbjs9h77ghlg0bsw2c


### Credits
* Justin Ng from Cyver Security Agency of Singapore / Inland Reveue Authority of Singapore (finder)


## Pre-Authentication Arbitrary Wiki Markup Rendering ## { #CVE-2026-28814 }

CVE-2026-28814 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28814) [\[CVE json\]](./CVE-2026-28814.cve.json) [\[OSV json\]](./CVE-2026-28814.osv.json)



_Last updated: 2026-07-30T12:19:01.429Z_

### Affected

* Apache JSPWiki before 2.12.4


### Description

Arbitrary Wiki Markup rendering due to lack of authentication in Apache JSPWiki up to 2.12.3 allows attacker to obtain sensitive data stored in JSPWiki variables.<br>Users are recommended to upgrade to version 2.12.4 or 3.0.0, which fixes this issue.

### References
* https://lists.apache.org/thread/8vv0311bvrrqxsyn913pcwf7pctyk52w


### Credits
* Miguel Regala (Fisher) - Hadrian.io (finder)


## JSPWiki vulnerable to JSON hijacking ## { #CVE-2026-28813 }

CVE-2026-28813 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28813) [\[CVE json\]](./CVE-2026-28813.cve.json) [\[OSV json\]](./CVE-2026-28813.osv.json)



_Last updated: 2026-07-30T12:18:27.400Z_

### Affected

* Apache JSPWiki before 2.12.4


### Description

Apache JSPWiki, up to 2.12.3, is vulnerable to JSON Hijacking, which leads to csrf vulnerabilities.<br>Users are recommended to upgrade to version 2.12.4, which fixes this issue.

### References
* https://lists.apache.org/thread/56440mymwkxt1hf3j8hjpo41yco7gotv


### Credits
* Janne Jalkannen from Apache JSPWiki (finder)


## UserManager does not sanity-check user database at startup ## { #CVE-2026-28812 }

CVE-2026-28812 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28812) [\[CVE json\]](./CVE-2026-28812.cve.json) [\[OSV json\]](./CVE-2026-28812.osv.json)



_Last updated: 2026-07-30T12:17:53.394Z_

### Affected

* Apache JSPWiki before 2.12.4


### Description

UserManager lack of checks allows impersonation in Apache JSPWiki up to 2.12.3 which may allow attackers to escalate privileges.<br>Users are recommended to upgrade to version 2.12.4 or newer which fixes this issue.

### References
* https://lists.apache.org/thread/n3m666d6t6871dldvz3ct49ooqkbgw2p


### Credits
* Florian Holeczek from Apache JSPWiki (finder)


## Error Handling - Reveals Error Details ## { #CVE-2026-28811 }

CVE-2026-28811 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28811) [\[CVE json\]](./CVE-2026-28811.cve.json) [\[OSV json\]](./CVE-2026-28811.osv.json)



_Last updated: 2026-07-30T12:17:16.969Z_

### Affected

* Apache JSPWiki before up to 3.0.0


### Description

Debug Messages Revealing Unnecessary Information in Apache JSPWiki up to 2.12.3.<br>Users are recommended to upgrade to version 2.12.4, which fixes this issue.

### References
* https://lists.apache.org/thread/2dm414zzjo3pvhjz6mvqy3b5yhvnkcg5
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2026-28811


### Credits
* Cristian Borlovan from Ounce Labs (finder)


## Cross-Site Scripting (XSS) in JSPWiki Image plugin ## { #CVE-2025-24854 }

CVE-2025-24854 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-24854) [\[CVE json\]](./CVE-2025-24854.cve.json) [\[OSV json\]](./CVE-2025-24854.osv.json)



_Last updated: 2025-07-31T08:43:17.113Z_

### Affected

* Apache JSPWiki through 2.12.2


### Description

<div>A carefully crafted request using the Image plugin could trigger an XSS 
vulnerability on Apache JSPWiki, which could allow the attacker to 
execute javascript in the victim's browser and get some sensitive 
information about the victim.<br></div><div><br></div><div>Apache JSPWiki users should upgrade to 2.12.3 or later.<br></div>

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2025-24854


### Credits
* The issue was separately discovered by both XBOW (https://github.com/xbow-security, https://xbow.com) and Hamed Kohi <0x.hamy.1ATgmailDOTcom> (finder)


## Cross-Site Scripting (XSS) in JSPWiki Header Link processing ## { #CVE-2025-24853 }

CVE-2025-24853 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-24853) [\[CVE json\]](./CVE-2025-24853.cve.json) [\[OSV json\]](./CVE-2025-24853.osv.json)



_Last updated: 2025-07-31T08:42:03.970Z_

### Affected

* Apache JSPWiki through 2.12.2


### Description

<p>A carefully crafted request when creating a header link using the 
wiki markup syntax, which could allow the attacker to execute javascript
 in the victim's browser and get some sensitive information about the 
victim.
</p>
<p>Further research by the JSPWiki team showed that the markdown parser allowed this kind of attack too.</p><p>Apache JSPWiki users should upgrade to 2.12.3 or later.<br></p><br>

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2025-24853


### Credits
* The issue was discovered by XBOW (https://github.com/xbow-security, https://xbow.com) (finder)


## Cross-site scripting vulnerability on upload page ## { #CVE-2024-27136 }

CVE-2024-27136 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-27136) [\[CVE json\]](./CVE-2024-27136.cve.json) [\[OSV json\]](./CVE-2024-27136.osv.json)



_Last updated: 2024-06-24T07:44:28.700Z_

### Affected

* Apache JSPWiki through 2.12.1


### Description

XSS in Upload page in Apache JSPWiki 2.12.1 and priors allows the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.  Apache JSPWiki users should upgrade to 2.12.2 or later. 

### References
* https://lists.apache.org/thread/gfms8gbncqqkj52p861b8fnsypwsl1d5
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2024-27136


### Credits
* This issue was discovered by sonnh from Vietnam National Cyber security technology corporation (finder)


## XSS Injection points in several plugins ## { #CVE-2022-46907 }

CVE-2022-46907 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-46907) [\[CVE json\]](./CVE-2022-46907.cve.json) [\[OSV json\]](./CVE-2022-46907.osv.json)



_Last updated: 2023-05-25T06:58:08.238Z_

### Affected

* Apache JSPWiki before Apache JSPWiki up to 2.12.0 


### Description

A carefully crafted request on several JSPWiki plugins could trigger an XSS vulnerability on Apache JSPWiki, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.  Apache JSPWiki users should upgrade to 2.12.0 or later.<br>

### References
* https://lists.apache.org/thread/1m0mkq2nttx8tn94m11mytn4f0tv1504


### Credits
* This issue was discovered by Eugene Lim and Sng Jay Kai from Government Technology Agency of Singapore (finder)


## User Group Privilege Escalation ## { #CVE-2022-34158 }

CVE-2022-34158 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-34158) [\[CVE json\]](./CVE-2022-34158.cve.json) [\[OSV json\]](./CVE-2022-34158.osv.json)



_Last updated: 2022-08-04T06:10:42.676Z_

### Affected

* Apache JSPWiki from unspecified through Apache JSPWiki up to 2.11.2


### Description

A carefully crafted invocation on the Image plugin could trigger an CSRF vulnerability on Apache JSPWiki before 2.11.3, which could allow a group privilege escalation of the attacker's account. Further examination of this issue established that it could also be used to modify the email associated with the attacked account, and then a reset password request from the login page. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2022-34158


### Credits
* This issue was discovered by Huiseong Seo (t0rchwo0d), <awdr1624AT gmail DOT com>


## Apache JSPWiki Cross-site scripting vulnerability on WeblogPlugin ## { #CVE-2022-28732 }

CVE-2022-28732 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-28732) [\[CVE json\]](./CVE-2022-28732.cve.json) [\[OSV json\]](./CVE-2022-28732.osv.json)



_Last updated: 2022-08-04T06:09:44.097Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through Apache JSPWiki up to 2.11.2


### Description

A carefully crafted request on WeblogPlugin could trigger an XSS vulnerability on Apache JSPWiki, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.  Apache JSPWiki users should upgrade to 2.11.3 or later. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2022-28732


### Credits
* This issue was discovered by Wang Ran, from JDArmy, @jd.com 


## Apache JSPWiki CSRF in UserPreferences.jsp ## { #CVE-2022-28731 }

CVE-2022-28731 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-28731) [\[CVE json\]](./CVE-2022-28731.cve.json) [\[OSV json\]](./CVE-2022-28731.osv.json)



_Last updated: 2022-08-04T06:11:26.241Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through Apache JSPWiki up to 2.11.2


### Description

A carefully crafted request on UserPreferences.jsp could trigger an CSRF vulnerability on Apache JSPWiki before 2.11.3, which could allow the attacker to modify the email associated with the attacked account, and then a reset password request from the login page. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2022-28732


### Credits
* This issue was discovered by Fabrice Perez, <fabioperez AT gmail DOT com> 


## Apache JSPWiki Cross-site scripting vulnerability on AJAXPreview.jsp ## { #CVE-2022-28730 }

CVE-2022-28730 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-28730) [\[CVE json\]](./CVE-2022-28730.cve.json) [\[OSV json\]](./CVE-2022-28730.osv.json)



_Last updated: 2022-08-04T06:07:39.234Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through Apache JSPWiki up to 2.11.2


### Description

A carefully crafted request on AJAXPreview.jsp could trigger an XSS vulnerability on Apache JSPWiki, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.

This vulnerability leverages CVE-2021-40369, where the Denounce plugin dangerously renders user-supplied URLs. Upon re-testing CVE-2021-40369, it appears that the patch was incomplete as it was still possible to insert malicious input via the Denounce plugin.  

Apache JSPWiki users should upgrade to 2.11.3 or later. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2022-28732


### Credits
* This issue was discovered by Poh Jia Hao, from Star Labs <info AT starlabs DOT sg>


## XSS vulnerability on XHRHtml2Markup.jsp in JSPWiki 2.11.2 ## { #CVE-2022-27166 }

CVE-2022-27166 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-27166) [\[CVE json\]](./CVE-2022-27166.cve.json) [\[OSV json\]](./CVE-2022-27166.osv.json)



_Last updated: 2022-08-04T06:09:11.060Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through Apache JSPWiki up to 2.11.2


### Description

A carefully crafted request on XHRHtml2Markup.jsp could trigger an XSS vulnerability on Apache JSPWiki up to and including 2.11.2, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2022-28732


### Credits
* Issue was discovered by Salt, <saltnekoko AT gmail DOT com>


## Apache JSPWiki Cross-site scripting vulnerability on User Preferences screen ## { #CVE-2022-24948 }

CVE-2022-24948 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-24948) [\[CVE json\]](./CVE-2022-24948.cve.json) [\[OSV json\]](./CVE-2022-24948.osv.json)



_Last updated: 2022-02-25T08:23:32.881Z_

### Affected

* Apache JSPWiki at Apache JSPWiki up to 2.11.1 


### Description

A carefully crafted user preferences for submission could trigger an XSS vulnerability on Apache JSPWiki, related to the user preferences screen, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.  Apache JSPWiki users should upgrade to 2.11.2 or later. 

### References
* https://lists.apache.org/thread/86p0yzopc4mw2h5bkwpt927b2c8tfq3b


### Credits
* This issue was discovered by Paulos Yibelo, from Octagon Networks. 


## Apache JSPWiki CSRF Account Takeover ## { #CVE-2022-24947 }

CVE-2022-24947 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-24947) [\[CVE json\]](./CVE-2022-24947.cve.json) [\[OSV json\]](./CVE-2022-24947.osv.json)



_Last updated: 2022-02-25T08:22:54.524Z_

### Affected

* Apache JSPWiki at Apache JSPWiki up to 2.11.1 


### Description

Apache JSPWiki user preferences form is vulnerable to CSRF attacks, which can lead to account takeover.   Apache JSPWiki users should upgrade to 2.11.2 or later. 

### References
* https://lists.apache.org/thread/txrgykjkpt80t57kzpbjo8kfrv8ss02c


### Credits
* This issue was discovered initially by Cristian Borlovan from Ounce Labs Security (ref. JSPWIKI-79), and later on and independently from this by Paulos Yibelo, from Octagon Networks. 


## Arbitrary file deletion on logout ## { #CVE-2021-44140 }

CVE-2021-44140 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-44140) [\[CVE json\]](./CVE-2021-44140.cve.json) [\[OSV json\]](./CVE-2021-44140.osv.json)



_Last updated: 2021-11-23T11:34:55.319Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through 2.11.0.M8


### Description

Remote attackers may delete arbitrary files in a system hosting a JSPWiki instance, versions up to 2.11.0.M8, by using a carefuly crafted http request on logout, given that those files are reachable to the user running the JSPWiki instance. Apache JSPWiki users should upgrade to 2.11.0 or later. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2021-44140
* https://lists.apache.org/thread/5qglpjdhvobppx7j550lf1sk28f6011t


### Credits
* Apache JSPWiki would like to thank haby0 (forhaby0@gmail.com) from Duxiaoman Financial Security Team for discovering and proposing the fix for this issue.


## XSS vulnerability on Denounce plugin ## { #CVE-2021-40369 }

CVE-2021-40369 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-40369) [\[CVE json\]](./CVE-2021-40369.cve.json) [\[OSV json\]](./CVE-2021-40369.osv.json)



_Last updated: 2021-11-23T11:34:08.535Z_

### Affected

* Apache JSPWiki from Apache JSPWiki through 2.11.0.M8


### Description

A carefully crafted plugin link invocation could trigger an XSS vulnerability on Apache JSPWiki, related to the Denounce plugin, which could allow the attacker to execute javascript in the victim's browser and get some sensitive information about the victim.  Apache JSPWiki users should upgrade to 2.11.0 or later. 

### References
* https://jspwiki-wiki.apache.org/Wiki.jsp?page=CVE-2021-40369
* https://lists.apache.org/thread/r2j00nrnpjgcmoxvlv3pgfoq9kzrcsfh


### Credits
* Apache JSPWiki would like to thank map1e (root@lazymaple.pw) for discovering this issue.
