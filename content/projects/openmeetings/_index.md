---
title: Apache OpenMeetings security advisories
description: Security information for Apache OpenMeetings
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache OpenMeetings? Send your report to the [Apache OpenMeetings Security Team](mailto:security@openmeetings.apache.org?subject=OpenMeetings).

You can read more about the security policy on:

- [Apache OpenMeetings security model](https://openmeetings.apache.org/security.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Unauthorized access to private audio/video streams ## { #CVE-2026-135119 }

CVE-2026-135119 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135119) [\[CVE json\]](./CVE-2026-135119.cve.json) [\[OSV json\]](./CVE-2026-135119.osv.json)



_Last updated: 2026-11-29T12:48:44.065Z_

### Affected

* Apache OpenMeetings from 6.0.0 before 9.2.0
* Apache OpenMeetings Docker from 6.0.0 before 9.2.0


### Description

<p>Improper Restriction of Communication Channel to Intended Endpoints vulnerability in Apache OpenMeetings, Apache OpenMeetings Docker.</p><p>This issue affects Apache OpenMeetings: from 6.0.0 before 9.2.0; Apache OpenMeetings Docker: from 6.0.0 before 9.2.0.</p><p>Knowledge of a valid stream UID is sufficient to access the media stream. Because UIDs are unguessable, this affects anyone with prior room access — a current participant, a user who left the room, or one who was kicked.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/w6mtvpqofjh0gkl1932z92x2fxqrxt4p


### Credits
* Zept (finder)


## Any room can be modified by any authenticated user ## { #CVE-2026-134747 }

CVE-2026-134747 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134747) [\[CVE json\]](./CVE-2026-134747.cve.json) [\[OSV json\]](./CVE-2026-134747.osv.json)



_Last updated: 2026-11-29T12:47:08.016Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache OpenMeetings, Apache OpenMeetings Docker.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0; Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</p><p>Any OM user can modify any Room in a system via crafted webservice call.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/8wh5h0vxo68skz669n969o6k81q84sjw


### Credits
* Zept (finder)


## Stored XSS via unvalidated profilePictureUri ## { #CVE-2026-115626 }

CVE-2026-115626 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115626) [\[CVE json\]](./CVE-2026-115626.cve.json) [\[OSV json\]](./CVE-2026-115626.osv.json)



_Last updated: 2026-11-29T12:45:06.245Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Apache OpenMeetings, Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0</p><p>Prerequisite: Attacker got SOAP level access and set pictureUri of any user to have javascript in it.</p><p><span>As a result injected javascript will be executed in browser of any loggen-in OM user</span></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/268k7z8j3h6go6qokcdc6rk107332v74


### Credits
* NGUYỄN DUY THẢO | https://github.com/duythao2004 (finder)


## Profile Image `pictureUri` Path Traversal Allows Arbitrary File Read ## { #CVE-2026-115625 }

CVE-2026-115625 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115625) [\[CVE json\]](./CVE-2026-115625.cve.json) [\[OSV json\]](./CVE-2026-115625.osv.json)



_Last updated: 2026-11-29T12:43:17.134Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Relative path traversal vulnerability in Apache OpenMeetings, Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Prerequisite: Attacker got SOAP level access and set pictureUri of any user to be relative path to desired resource.</p><p>A logged-in user can read arbitrary files readable by the JVM once a traversal `pictureUri` is present, including configuration files, database files, keystores, and other secrets.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/svooszhxkkpt1nzklnz0ch04cmjv14mf


### Credits
* meifukun (finder)


## LDAP authentication bypass via empty password ## { #CVE-2026-112162 }

CVE-2026-112162 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-112162) [\[CVE json\]](./CVE-2026-112162.cve.json) [\[OSV json\]](./CVE-2026-112162.osv.json)



_Last updated: 2026-11-29T12:39:07.492Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authentication bypass using an alternate path or channel vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Precondition: this works only against a directory that accepts an&nbsp;unauthenticated bind (RFC 4513 5.1.2 - simple bind, non-empty DN,&nbsp;zero-length password).&nbsp;<span>An unauthenticated remote attacker can log in as any existing&nbsp;</span><span>LDAP-backed user by submitting that user's login with an EMPTY password.</span></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/pmw9gto6pc9f05oy6hr4v8vbs56fx5vc


### Credits
* Dilrevx NSSL, SJTU (finder)


## Group admin can manage other groups ## { #CVE-2026-107933 }

CVE-2026-107933 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107933) [\[CVE json\]](./CVE-2026-107933.cve.json) [\[OSV json\]](./CVE-2026-107933.osv.json)



_Last updated: 2026-11-29T12:37:18.892Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Incorrect Authorization vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>User with GROUP_ADMIN rights can edit any user in managed group including: remove ADMIN rights, remove user from any group (included unmanaged), change personal data.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/rmpk0d2bo9lsp4181xh64pw2w7f86qpx


### Credits
* Dilrevx NSSL, SJTU (finder)


## Whiteboard File References Allow Cross-User File Reads ## { #CVE-2026-92840 }

CVE-2026-92840 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92840) [\[CVE json\]](./CVE-2026-92840.cve.json) [\[OSV json\]](./CVE-2026-92840.osv.json)



_Last updated: 2026-11-29T12:28:30.530Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>A room participant with WHITEBOARD or PRESENTER rights can plant a whiteboard object that references another user's file id. The download endpoint fetches the file by unscoped id and only checks that the attacker's own whiteboard contains a matching reference, allowing the attacker to download private files.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/hg82k5thhsn7qcw25bt8c8jkwcn43p46


### Credits
* meifukun (finder)
* n0mi1k (finder)
* Zept (finder)


## Room file upload places files into arbitrary storage ## { #CVE-2026-92089 }

CVE-2026-92089 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92089) [\[CVE json\]](./CVE-2026-92089.cve.json) [\[OSV json\]](./CVE-2026-92089.osv.json)



_Last updated: 2026-11-29T12:26:33.770Z_

### Affected

* Apache OpenMeetings from 5.0.1 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>External control of Assumed-Immutable web parameter vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 5.0.1 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Authenticated attacker with PRESENTER right in any room can upload file to the&nbsp;</p><p></p><ul><li>private room files of any user</li><li>room private files of any room</li><li>group specific files of any group</li></ul><p></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/zrqtf7nqngnf47ktdzq8ydk19d2h6k8h


### Credits
* n0mi1k (finder)


## WebSession for password protected invitation is created without password check ## { #CVE-2026-89194 }

CVE-2026-89194 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-89194) [\[CVE json\]](./CVE-2026-89194.cve.json) [\[OSV json\]](./CVE-2026-89194.osv.json)



_Last updated: 2026-11-29T12:23:46.914Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Improper Authentication vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>An attacker can get authenticated WebSession by following password-protected invitation link without entering password. As a result room files and/or recordings can be accessed by "guessing"&nbsp; their ID.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/k4kwtjgbq0910wfc9qm0o6kpr3rojt5w


### Credits
* n0mi1k (finder)


## Any authenticated user can read private appointment details ## { #CVE-2026-88468 }

CVE-2026-88468 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-88468) [\[CVE json\]](./CVE-2026-88468.cve.json) [\[OSV json\]](./CVE-2026-88468.osv.json)



_Last updated: 2026-11-29T12:21:55.080Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Any authenticated user can read private appointment details for arbitrary appointments by id, bypassing the calendar visibility model.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/fo1xt1gp5cgxkozblkombk88l529mkm6


### Credits
* meifukun (finder)


## Appointment ownership can be taken by any authenticated user ## { #CVE-2026-87728 }

CVE-2026-87728 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-87728) [\[CVE json\]](./CVE-2026-87728.cve.json) [\[OSV json\]](./CVE-2026-87728.osv.json)



_Last updated: 2026-11-29T12:17:51.363Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.</p><p>Any OM user can take ownership of any calendar appointment via crafted webservice call</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/rk6pons869zvoo6nhonoqyxnc4z60soy


### Credits
* n0mi1k (finder)
* Dilrevx (finder)
* Ivan Iushkevich (finder)


## OAuth2 Login Flow Does Not Validate the `state` Parameter ## { #CVE-2026-86549 }

CVE-2026-86549 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86549) [\[CVE json\]](./CVE-2026-86549.cve.json) [\[OSV json\]](./CVE-2026-86549.osv.json)



_Last updated: 2026-11-29T12:16:06.577Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Cross-Site request forgery (CSRF) vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>When OAuth2 login is enabled,&nbsp; `state` value for the authorization request is not used.&nbsp;<span>An attacker can force a victim browser to complete login into an attacker-controlled OAuth-linked account. This is login CSRF and can support phishing, data confusion, or actions performed under the wrong account context.</span></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/fpbjnl4z2yj2vntsf4qx7wd66y4qb769


### Credits
* meifukun (finder)


## SIP Dialer AMI Command Injection ## { #CVE-2026-86459 }

CVE-2026-86459 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86459) [\[CVE json\]](./CVE-2026-86459.cve.json) [\[OSV json\]](./CVE-2026-86459.osv.json)



_Last updated: 2026-11-29T12:13:10.263Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Improper neutralization of CRLF sequences ('CRLF injection') vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>If server has active Asterisk integration. An attacker can inject custom command via extension number with CRLF delimited payload</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d02jzjdd5k8y63blgdp8tfk76h7b43bp


### Credits
* MopMonk AI (finder)


## User with extended rights in one room can perform admin actions in other rooms ## { #CVE-2026-81037 }

CVE-2026-81037 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-81037) [\[CVE json\]](./CVE-2026-81037.cve.json) [\[OSV json\]](./CVE-2026-81037.osv.json)



_Last updated: 2026-11-29T12:10:21.610Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Incorrect Authorization vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Any user is moderator in their private room. As moderator they can grant/deny rights (and kick/mute) participants in any other room.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d36xp08xvx5q7tkdzk3tbt7t39041hp5


### Credits
* meifukun (finder)
* n0mi1k (finder)


## Authenticated user can export/delete any other user's entire private-chat history ## { #CVE-2026-80334 }

CVE-2026-80334 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80334) [\[CVE json\]](./CVE-2026-80334.cve.json) [\[OSV json\]](./CVE-2026-80334.osv.json)



_Last updated: 2026-11-29T12:07:43.110Z_

### Affected

* Apache OpenMeetings from 4.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Incomplete filtering of special elements vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 4.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Any&nbsp;authenticated user can export and delete any other user's entire private-chat history</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/8omfy23cbc36d41bvlzz6nz33vocg3k4


### Credits
* meifukun (finder)
* n0mi1k (finder)


## User impersonation via "Generate URL" functionality ## { #CVE-2026-80257 }

CVE-2026-80257 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80257) [\[CVE json\]](./CVE-2026-80257.cve.json) [\[OSV json\]](./CVE-2026-80257.osv.json)



_Last updated: 2026-11-29T12:06:22.759Z_

### Affected

* Apache OpenMeetings from 2.0.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authentication bypass by capture-replay vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 2.0.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p>Attacker can use "Generate URL" UI dialog to capture valid request and resend it with modified parameters to get invitation URL and be authorized as any other OM user.</p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/6zngxzy1428k42tgntrb2v0ccgj2lw23


### Credits
* Dilrevx NSSL, SJTU (finder)


## Room private files are accessible to any authenticated user ## { #CVE-2026-80232 }

CVE-2026-80232 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80232) [\[CVE json\]](./CVE-2026-80232.cve.json) [\[OSV json\]](./CVE-2026-80232.osv.json)



_Last updated: 2026-11-29T12:02:17.251Z_

### Affected

* Apache OpenMeetings from 3.3.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 3.3.0 before 9.2.0.&nbsp;<span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p><span>A regular authenticated user can list private-room root file metadata for a room they are not authorized to enter by requesting the room file listing endpoint with parentId=-2. File contents can be retrieved by calling room file web service with manually changed uid field</span></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/cmg3t8c3bxzwtm8r7d4847ll62180c8b


### Credits
* Dilrevx NSSL, SJTU (finder)
* n0mi1k (finder)
* Muted Cybersecurity (finder)


## Missing Event description sanitizing during CalDAV import ## { #CVE-2026-79096 }

CVE-2026-79096 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79096) [\[CVE json\]](./CVE-2026-79096.cve.json) [\[OSV json\]](./CVE-2026-79096.osv.json)



_Last updated: 2026-11-30T01:08:28.205Z_

### Affected

* Apache OpenMeetings from 3.3.0 before 9.2.0
* Apache OpenMeetings Docker from 5.1.0 before 9.2.0


### Description

<p>Improper neutralization of alternate XSS syntax vulnerability in Apache OpenMeetings.</p><p><span>This issue affects Apache OpenMeetings: from 3.3.0 before 9.2.0.&nbsp;</span><span>Apache OpenMeetings Docker: from 5.1.0 before 9.2.0.</span></p><p><span>The attacker can create an appointment with XSS in description and it will be imported to OM as-is via CalDAV import.&nbsp;</span><span>XSS may bypass the same-origin policy and can steal sensitive browser data like cookies or session tokens, redirect users, or let attackers rewrite page content.&nbsp;</span><span>Severity is low due this functionality seems to be (almost) unused (no feedback/issues since it was introduced).</span></p><p>Users are recommended to upgrade to version 9.2.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/v8fqp2sqb64cy9vlfkwycn23v6g7blmq


### Credits
* Arpit Jain (GitHub handle: arpitjain099) (finder)


## Arbitrary File Read ## { #CVE-2026-49488 }

CVE-2026-49488 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49488) [\[CVE json\]](./CVE-2026-49488.cve.json) [\[OSV json\]](./CVE-2026-49488.osv.json)



_Last updated: 2026-07-14T09:51:40.069Z_

### Affected

* Apache OpenMeetings from 5.0.0 before 9.1.0


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache OpenMeetings.</p><p>This issue affects Apache OpenMeetings: from 5.0.0 before 9.1.0.<br><span style="background-color: rgb(255, 255, 255);">An attacker with moderator rights in any room can read arbitrary files accessible to the OS account running the OM server, including credentials and secrets, via a crafted download request.</span></p><p>Users are recommended to upgrade to version 9.1.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/74zf32shox9oy62b7t55mvcj874bxqnj


### Credits
* follycat and Y0n3er (finder)


## Login Credentials Passed via GET Query Parameters ## { #CVE-2026-34020 }

CVE-2026-34020 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34020) [\[CVE json\]](./CVE-2026-34020.cve.json) [\[OSV json\]](./CVE-2026-34020.osv.json)



_Last updated: 2026-04-09T15:52:02.110Z_

### Affected

* Apache OpenMeetings from 3.1.3 before 9.0.0


### Description

<p>Use of GET Request Method With Sensitive Query Strings vulnerability in Apache OpenMeetings.</p><p>The REST login endpoint uses HTTP GET method with username and password passed as query parameters.&nbsp;<span style="background-color: rgb(255, 255, 255);">Please check references regarding possible impact</span><br></p><p>This issue affects Apache OpenMeetings: from 3.1.3 before 9.0.0.</p><p>Users are recommended to upgrade to version 9.0.0, which fixes the issue.</p>

### References
* https://owasp.org/www-community/vulnerabilities/Information_exposure_through_query_strings_in_url
* https://lists.apache.org/thread/2h3h9do5tp17xldr0nps1yjmkx4vs3db


### Credits
* 4ra2n (A code security AI agent) (finder)


## Hardcoded Remember-Me Cookie Encryption Key and Salt ## { #CVE-2026-33266 }

CVE-2026-33266 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33266) [\[CVE json\]](./CVE-2026-33266.cve.json) [\[OSV json\]](./CVE-2026-33266.osv.json)



_Last updated: 2026-04-09T15:52:32.475Z_

### Affected

* Apache OpenMeetings from 6.1.0 before 9.0.0


### Description

<p>Use of Hard-coded Cryptographic Key vulnerability in Apache OpenMeetings.</p><p>The remember-me cookie encryption key is set to default value in openmeetings.properties and not being auto-rotated. <span style="background-color: rgb(255, 255, 255);">In case OM admin hasn't changed the default encryption key, an attacker who has stolen a cookie from a logged-in user can get full user credentials.</span><br></p><p>This issue affects Apache OpenMeetings: from 6.1.0 before 9.0.0.</p><p>Users are recommended to upgrade to version 9.0.0, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/b05jnp9563v49zq494lox9kjbhhf2w66


### Credits
* 4ra2n (A code security AI agent) (finder)


## Insufficient checks in FileWebService ## { #CVE-2026-33005 }

CVE-2026-33005 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33005) [\[CVE json\]](./CVE-2026-33005.cve.json) [\[OSV json\]](./CVE-2026-33005.osv.json)



_Last updated: 2026-04-09T15:52:49.573Z_

### Affected

* Apache OpenMeetings from 3.1.0 before 9.0.0


### Description

<p>Improper Handling of Insufficient Privileges vulnerability in Apache OpenMeetings.</p><p>Any registered user can query web service with their credentials and get files/sub-folders of any folder by ID (metadata only NOT contents). Metadata includes id, type, name and some other field. Full list of fields get be checked at&nbsp;FileItemDTO&nbsp;object.</p><p>This issue affects Apache OpenMeetings: from 3.10 before 9.0.0.</p><p>Users are recommended to upgrade to version 9.0.0, which fixes the issue.</p>

### References
* https://openmeetings.apache.org/openmeetings-db/apidocs/org.apache.openmeetings.db/org/apache/openmeetings/db/dto/file/FileItemDTO.html
* https://lists.apache.org/thread/pttoprd628g3xr6lpp3bm1z8m3z8t4p7


### Credits
* 4ra2n (A code security AI agent) (finder)


## Deserialisation of untrusted data in cluster mode ## { #CVE-2024-54676 }

CVE-2024-54676 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-54676) [\[CVE json\]](./CVE-2024-54676.cve.json) [\[OSV json\]](./CVE-2024-54676.osv.json)



_Last updated: 2025-01-08T08:40:01.385Z_

### Affected

* Apache OpenMeetings from 2.1 before 8.0.0


### Description

<p>Vendor: The Apache Software Foundation</p><p>Versions Affected: Apache OpenMeetings from 2.1.0 before 8.0.0</p>Description: Default clustering instructions at <a target="_blank" rel="nofollow" href="https://openmeetings.apache.org/Clustering.html">https://openmeetings.apache.org/Clustering.html</a>&nbsp;doesn't specify white/black lists for OpenJPA this leads to possible <span style="background-color: rgb(255, 255, 255);">deserialisation of untrusted data</span>.<br>Users are recommended to upgrade to version 8.0.0 and <span style="background-color: rgb(255, 255, 255);">update their startup scripts to include the relevant </span><code>'openjpa.serialization.class.blacklist' and 'openjpa.serialization.class.whitelist' configurations as shown in the documentation</code>.

### References
* https://lists.apache.org/thread/o0k05jxrt5tp4nm45lj14yfjxmg67m95


### Credits
* m0d9 from Tencent Yunding Lab (reporter)


## allows null-byte Injection ## { #CVE-2023-29246 }

CVE-2023-29246 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-29246) [\[CVE json\]](./CVE-2023-29246.cve.json) [\[OSV json\]](./CVE-2023-29246.osv.json)



_Last updated: 2023-05-12T01:21:14.732Z_

### Affected

* Apache OpenMeetings from 2.0.0 before 7.1.0


### Description

<span style="background-color: rgb(255, 255, 255);">An attacker who has gained access to an admin account can perform RCE via null-byte injection</span><br><br>Vendor: The Apache Software Foundation<br><br>Versions Affected: Apache OpenMeetings from 2.0.0 before 7.1.0

### References
* https://lists.apache.org/thread/230plvhbdx26m43b0sy942wlwt6kkmmr


### Credits
* Stefan Schiller (reporter)


## allows bypass authentication ## { #CVE-2023-29032 }

CVE-2023-29032 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-29032) [\[CVE json\]](./CVE-2023-29032.cve.json) [\[OSV json\]](./CVE-2023-29032.osv.json)



_Last updated: 2023-05-12T01:19:51.993Z_

### Affected

* Apache OpenMeetings from 3.1.3 before 7.1.0


### Description

<span style="background-color: rgb(255, 255, 255);">An attacker that has gained access to certain private information can use this to act as other user.</span><br><br>Vendor: The Apache Software Foundation<br><br>Versions Affected: Apache OpenMeetings from 3.1.3 before 7.1.0

### References
* https://lists.apache.org/thread/j2d6mg3rzcphfd8vvvk09d8p4o9lvnqp


### Credits
* Stefan Schiller (reporter)


## insufficient check of invitation hash ## { #CVE-2023-28936 }

CVE-2023-28936 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28936) [\[CVE json\]](./CVE-2023-28936.cve.json) [\[OSV json\]](./CVE-2023-28936.osv.json)



_Last updated: 2023-05-12T01:19:31.368Z_

### Affected

* Apache OpenMeetings from 2.0.0 before 7.1.0


### Description

Attacker can access arbitrary recording/room<br><br>Vendor: The Apache Software Foundation<br><br>Versions&nbsp;Affected: Apache OpenMeetings from 2.0.0 before 7.1.0<br>

### References
* https://lists.apache.org/thread/y6vng44c22ll221rtvsv208x1pbjmdoc


### Credits
* Stefan Schiller (reporter)


## allows user impersonation ## { #CVE-2023-28326 }

CVE-2023-28326 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28326) [\[CVE json\]](./CVE-2023-28326.cve.json) [\[OSV json\]](./CVE-2023-28326.osv.json)



_Last updated: 2023-03-28T14:34:57.762Z_

### Affected

* Apache OpenMeetings from 2.0.0 before 7.0.0


### Description

<p>Vendor: The Apache Software Foundation</p><p>Versions Affected: Apache OpenMeetings from 2.0.0 before 7.0.0</p><p>Description: Attacker can elevate their privileges in any room</p><br>

### References
* https://lists.apache.org/thread/r9vn12dp5yofn1h3wd5x4h7c3vmmr5d9


### Credits
* Dennis Zimmt (reporter)


## Apache OpenMeetings: bandwidth can be overloaded with public web service ## { #CVE-2021-27576 }

CVE-2021-27576 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-27576) [\[CVE json\]](./CVE-2021-27576.cve.json) [\[OSV json\]](./CVE-2021-27576.osv.json)



_Last updated: 2021-03-14T11:56:54.481Z_

### Affected

* Apache OpenMeetings from 4.0.0 before Apache OpenMeetings 4*
* Apache OpenMeetings from Apache OpenMeetings 5 through 5.1.0


### Description

If was found that the NetTest web service can be used to overload the bandwidth of a Apache OpenMeetings server.  This issue was addressed in Apache OpenMeetings 6.0.0

### References
* https://lists.apache.org/thread.html/r9bb615bd70a0197368f5f3ffc887162686caeb0b5fc30592a7a871e9%40%3Cuser.openmeetings.apache.org%3E


### Credits
* This issue was identified by Trung Le, Chi Tran, Linh Cua
