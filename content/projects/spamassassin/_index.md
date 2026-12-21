---
title: Apache SpamAssassin security advisories
description: Security information for Apache SpamAssassin
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache SpamAssassin? Send your report to the [Apache SpamAssassin Security Team](mailto:security@spamassassin.apache.org?subject=SpamAssassin).

You can read more about the security policy on:

- [Apache SpamAssassin security model](https://cwiki.apache.org/confluence/display/SPAMASSASSIN/SecurityPolicy)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Excessive spamd processing time from crafted Message-ID header fields ## { #CVE-2026-150048 }

CVE-2026-150048 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150048) [\[CVE json\]](./CVE-2026-150048.cve.json) [\[OSV json\]](./CVE-2026-150048.osv.json)



_Last updated: 2026-12-17T16:10:38.446Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin's spamd by sending a message with crafted Message-ID header fields.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Forged mail matches SPF welcomelist entries through crafted envelope addresses ## { #CVE-2026-145774 }

CVE-2026-145774 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145774) [\[CVE json\]](./CVE-2026-145774.cve.json) [\[OSV json\]](./CVE-2026-145774.osv.json)



_Last updated: 2026-12-17T16:10:13.264Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can get SPF welcomelist and DMARC passes for forged mail in SpamAssassin by sending a message with a crafted HELO name or crafted envelope addresses.<br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Forged mail matches DKIM welcomelist entries through a crafted DKIM signature ## { #CVE-2026-145765 }

CVE-2026-145765 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145765) [\[CVE json\]](./CVE-2026-145765.cve.json) [\[OSV json\]](./CVE-2026-145765.osv.json)



_Last updated: 2026-12-17T16:10:07.123Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can get DKIM author signature and welcomelist passes for forged mail in SpamAssassin by sending a message with a crafted DKIM signature.<br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Özgün Kültekin, Wakefield (wakefield.co) (finder)


## Bypass of DNS blocklist and sender authentication checks through crafted envelope addresses ## { #CVE-2026-141153 }

CVE-2026-141153 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141153) [\[CVE json\]](./CVE-2026-141153.cve.json) [\[OSV json\]](./CVE-2026-141153.osv.json)



_Last updated: 2026-12-17T16:09:14.396Z_

### Affected

* Apache SpamAssassin from 3.0.2 before 4.0.3


### Description

<p>A remote attacker can bypass DNS blocklist checks and get SPF, DMARC, and welcomelist passes for forged mail in SpamAssassin by sending a message with crafted envelope addresses or with a crafted TLS client certificate.<br><span>This issue affects Apache SpamAssassin: from 3.0.2 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Özgün Kültekin, Wakefield (wakefield.co) (finder)


## World-writable user preference files after a failed AWL database open ## { #CVE-2026-140458 }

CVE-2026-140458 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140458) [\[CVE json\]](./CVE-2026-140458.cve.json) [\[OSV json\]](./CVE-2026-140458.osv.json)



_Last updated: 2026-12-17T16:02:39.936Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A local user can make spamd create other users' preference files world-writable when spamd runs with --create-prefs and the auto-welcomelist database is shared between users with a permissive auto_welcomelist_file_mode.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## SQL injection through the spamd user name with SQL user preferences ## { #CVE-2026-140344 }

CVE-2026-140344 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140344) [\[CVE json\]](./CVE-2026-140344.cve.json) [\[OSV json\]](./CVE-2026-140344.osv.json)



_Last updated: 2026-12-17T16:03:24.077Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can choose the user preferences applied to a message, or have it passed unscanned, by sending it to a crafted recipient address. This affects spamd reading user preferences from an SQL database through a driver that does not escape backslashes, such as DBD::ODBC with MySQL or MariaDB, at sites that pass recipient addresses to spamc as user names.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted Received header fields ## { #CVE-2026-138680 }

CVE-2026-138680 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138680) [\[CVE json\]](./CVE-2026-138680.cve.json) [\[OSV json\]](./CVE-2026-138680.osv.json)



_Last updated: 2026-12-17T16:15:27.731Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption<span>&nbsp;</span><span>and bypass of spam scoring</span><span>&nbsp;in SpamAssassin by sending a message with crafted headers.</span><br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted address headers ## { #CVE-2026-138601 }

CVE-2026-138601 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138601) [\[CVE json\]](./CVE-2026-138601.cve.json) [\[OSV json\]](./CVE-2026-138601.osv.json)



_Last updated: 2026-12-17T16:16:13.575Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption<span>&nbsp;</span><span>and bypass of spam scoring</span><span>&nbsp;in SpamAssassin by sending a message with crafted address headers.</span><br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted HTML meta refresh tag ## { #CVE-2026-138587 }

CVE-2026-138587 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138587) [\[CVE json\]](./CVE-2026-138587.cve.json) [\[OSV json\]](./CVE-2026-138587.osv.json)



_Last updated: 2026-12-17T16:19:09.077Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption<span>&nbsp;</span><span>and bypass of spam scoring</span><span>&nbsp;in SpamAssassin by sending a message with a crafted HTML meta refresh tag.</span><br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Denial of service in spamd from hosts outside --allowed-ips ## { #CVE-2026-138548 }

CVE-2026-138548 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138548) [\[CVE json\]](./CVE-2026-138548.cve.json) [\[OSV json\]](./CVE-2026-138548.osv.json)



_Last updated: 2026-12-17T16:10:30.088Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker who can connect to spamd from a host that --allowed-ips does not allow can cause a denial of service in SpamAssassin's spamd daemon by opening connections to it.<br>              This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>              Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive resource consumption from crafted nested MIME parts ## { #CVE-2026-138260 }

CVE-2026-138260 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138260) [\[CVE json\]](./CVE-2026-138260.cve.json) [\[OSV json\]](./CVE-2026-138260.osv.json)



_Last updated: 2026-12-17T16:20:52.045Z_

### Affected

* Apache SpamAssassin from 3.4.3 before 4.0.3


### Description

A remote attacker can cause excessive CPU and memory consumption in SpamAssassin by sending a message with crafted MIME parts.<br>  This issue affects Apache SpamAssassin: from 3.4.3 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive memory consumption from crafted From header fields ## { #CVE-2026-138234 }

CVE-2026-138234 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138234) [\[CVE json\]](./CVE-2026-138234.cve.json) [\[OSV json\]](./CVE-2026-138234.osv.json)



_Last updated: 2026-12-17T16:20:38.856Z_

### Affected

* Apache SpamAssassin from 4.0.2 before 4.0.3


### Description

A remote attacker can cause excessive memory consumption in SpamAssassin by sending a message with crafted From header fields.<br>  This issue affects Apache SpamAssassin: from 4.0.2 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive memory consumption from crafted address header fields ## { #CVE-2026-138233 }

CVE-2026-138233 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138233) [\[CVE json\]](./CVE-2026-138233.cve.json) [\[OSV json\]](./CVE-2026-138233.osv.json)



_Last updated: 2026-12-17T16:20:31.562Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive memory consumption in SpamAssassin by sending a message with crafted address header fields, where Bayes is in use.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive DNS queries from a crafted message ## { #CVE-2026-138228 }

CVE-2026-138228 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138228) [\[CVE json\]](./CVE-2026-138228.cve.json) [\[OSV json\]](./CVE-2026-138228.osv.json)



_Last updated: 2026-12-17T16:20:45.356Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can use SpamAssassin to flood DNS blocklists and other name servers with queries by sending a crafted message.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted message header fields ## { #CVE-2026-138116 }

CVE-2026-138116 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138116) [\[CVE json\]](./CVE-2026-138116.cve.json) [\[OSV json\]](./CVE-2026-138116.osv.json)



_Last updated: 2026-12-17T16:17:15.368Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.<br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive memory consumption from crafted messages ## { #CVE-2026-137808 }

CVE-2026-137808 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137808) [\[CVE json\]](./CVE-2026-137808.cve.json) [\[OSV json\]](./CVE-2026-137808.osv.json)



_Last updated: 2026-12-17T16:19:39.479Z_

### Affected

* Apache SpamAssassin from 3.4.2 before 4.0.3


### Description

A remote attacker can cause excessive memory consumption in SpamAssassin by sending crafted messages.<br>  This issue affects Apache SpamAssassin: from 3.4.2 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted From and Reply-To header fields ## { #CVE-2026-137712 }

CVE-2026-137712 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137712) [\[CVE json\]](./CVE-2026-137712.cve.json) [\[OSV json\]](./CVE-2026-137712.osv.json)



_Last updated: 2026-12-17T16:16:27.855Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.<br>  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted MIME part header ## { #CVE-2026-137332 }

CVE-2026-137332 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137332) [\[CVE json\]](./CVE-2026-137332.cve.json) [\[OSV json\]](./CVE-2026-137332.osv.json)



_Last updated: 2026-12-17T16:17:27.082Z_

### Affected

* Apache SpamAssassin from 3.1.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted MIME part header.<br>  This issue affects Apache SpamAssassin: from 3.1.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive memory use from a crafted HTML message ## { #CVE-2026-137282 }

CVE-2026-137282 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137282) [\[CVE json\]](./CVE-2026-137282.cve.json) [\[OSV json\]](./CVE-2026-137282.osv.json)



_Last updated: 2026-12-17T16:19:27.210Z_

### Affected

* Apache SpamAssassin from 3.2.0 before 4.0.3


### Description

A remote attacker can cause excessive memory consumption and bypass of spam scanning in SpamAssassin by sending a message with a crafted HTML part.<br>  This issue affects Apache SpamAssassin: from 3.2.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## File writes with other users' groups or root's group through spamd started as root ## { #CVE-2026-134926 }

CVE-2026-134926 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134926) [\[CVE json\]](./CVE-2026-134926.cve.json) [\[OSV json\]](./CVE-2026-134926.osv.json)



_Last updated: 2026-12-17T16:02:13.846Z_

### Affected

* Apache SpamAssassin from 3.4.2 before 4.0.3


### Description

A local user whose mail is scanned by spamd started as root can write to and read files of other users' groups, and of root's group if spamd was started with it, in SpamAssassin.<br>  This issue affects Apache SpamAssassin: from 3.4.2 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Rules removed from other users' scans through one user's spamd preferences ## { #CVE-2026-134738 }

CVE-2026-134738 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134738) [\[CVE json\]](./CVE-2026-134738.cve.json) [\[OSV json\]](./CVE-2026-134738.osv.json)



_Last updated: 2026-12-17T16:07:24.489Z_

### Affected

* Apache SpamAssassin from 3.4.3 before 4.0.3


### Description

A user who can set their own preferences for spamd can stop rules from running on other users' mail in SpamAssassin.<br>  This issue affects Apache SpamAssassin: from 3.4.3 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time and memory use from crafted links ## { #CVE-2026-134737 }

CVE-2026-134737 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134737) [\[CVE json\]](./CVE-2026-134737.cve.json) [\[OSV json\]](./CVE-2026-134737.osv.json)



_Last updated: 2026-12-17T16:19:21.083Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU and memory consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted links.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Scan time limits reached through DNS lookups for crafted header fields ## { #CVE-2026-134736 }

CVE-2026-134736 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134736) [\[CVE json\]](./CVE-2026-134736.cve.json) [\[OSV json\]](./CVE-2026-134736.osv.json)



_Last updated: 2026-12-17T16:10:52.835Z_

### Affected

* Apache SpamAssassin from 3.3.0 before 4.0.3


### Description

A remote attacker can tie up SpamAssassin's scanning processes and bypass spam scoring by sending a message with crafted header fields.<br>  This issue affects Apache SpamAssassin: from 3.3.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Spam scoring bypassed by a crafted MIME parameter with Perl Encode before 2.77 ## { #CVE-2026-134726 }

CVE-2026-134726 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134726) [\[CVE json\]](./CVE-2026-134726.cve.json) [\[OSV json\]](./CVE-2026-134726.osv.json)



_Last updated: 2026-12-17T16:08:20.983Z_

### Affected

* Apache SpamAssassin from 4.0.2 before 4.0.3


### Description

A remote attacker can make SpamAssassin pass a message unscored, on systems with a version of Perl's Encode module before 2.77 (the version included with Perl 5.22 and older), by sending a message with a crafted MIME header field.<br>  This issue affects Apache SpamAssassin: from 4.0.2 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Regular expression injection from a crafted X-Spam-Prev- header field ## { #CVE-2026-134724 }

CVE-2026-134724 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134724) [\[CVE json\]](./CVE-2026-134724.cve.json) [\[OSV json\]](./CVE-2026-134724.osv.json)



_Last updated: 2026-12-17T16:05:42.648Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive memory and CPU consumption in SpamAssassin's learning and markup removal tools, stopping learning runs, by sending a message with an X-Spam-Prev- header field whose name SpamAssassin uses as a regular expression.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted address in a header field ## { #CVE-2026-134723 }

CVE-2026-134723 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134723) [\[CVE json\]](./CVE-2026-134723.cve.json) [\[OSV json\]](./CVE-2026-134723.osv.json)



_Last updated: 2026-12-17T16:15:39.095Z_

### Affected

* Apache SpamAssassin from 3.3.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.<br>  This issue affects Apache SpamAssassin: from 3.3.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Regular expression injection from a crafted To header field ## { #CVE-2026-134653 }

CVE-2026-134653 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134653) [\[CVE json\]](./CVE-2026-134653.cve.json) [\[OSV json\]](./CVE-2026-134653.osv.json)



_Last updated: 2026-12-17T16:05:36.677Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive memory and CPU consumption in SpamAssassin, ending scans, stopping spamd and bypassing spam scanning, by sending a message with a To header field that SpamAssassin uses as a regular expression.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted Received header field ## { #CVE-2026-134621 }

CVE-2026-134621 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-134621) [\[CVE json\]](./CVE-2026-134621.cve.json) [\[OSV json\]](./CVE-2026-134621.osv.json)



_Last updated: 2026-12-17T16:15:20.283Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.<br>  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## spamd functions called through one user's preferences ## { #CVE-2026-133962 }

CVE-2026-133962 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133962) [\[CVE json\]](./CVE-2026-133962.cve.json) [\[OSV json\]](./CVE-2026-133962.osv.json)



_Last updated: 2026-12-17T16:02:05.429Z_

### Affected

* Apache SpamAssassin from 3.4.0 before 4.0.3


### Description

A user who can set their own preferences for spamd can call internal functions of spamd, and so end scans of other users' mail, in SpamAssassin.<br>  This issue affects Apache SpamAssassin: from 3.4.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Code execution from crafted rule configuration files in sa-compile ## { #CVE-2026-133550 }

CVE-2026-133550 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133550) [\[CVE json\]](./CVE-2026-133550.cve.json) [\[OSV json\]](./CVE-2026-133550.osv.json)



_Last updated: 2026-12-17T16:01:42.661Z_

### Affected

* Apache SpamAssassin from 3.4.0 before 4.0.3


### Description

Malicious rule configuration files can make sa-compile run arbitrary code in SpamAssassin.<br>  This issue affects Apache SpamAssassin: from 3.4.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Plugin restriction of sa-update bypassed by a rules channel ## { #CVE-2026-133529 }

CVE-2026-133529 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133529) [\[CVE json\]](./CVE-2026-133529.cve.json) [\[OSV json\]](./CVE-2026-133529.osv.json)



_Last updated: 2026-12-17T16:01:57.946Z_

### Affected

* Apache SpamAssassin from 3.2.0 before 4.0.3


### Description

A rules update channel can make SpamAssassin load and run code from its update even when sa-update is run without the option that allows plugins.<br>  This issue affects Apache SpamAssassin: from 3.2.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Installed rule files replaced through tampered DNS answers to sa-update ## { #CVE-2026-133506 }

CVE-2026-133506 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133506) [\[CVE json\]](./CVE-2026-133506.cve.json) [\[OSV json\]](./CVE-2026-133506.osv.json)



_Last updated: 2026-12-17T16:01:52.042Z_

### Affected

* Apache SpamAssassin from 3.4.0 before 4.0.3


### Description

An attacker who can tamper with the DNS answers that sa-update receives can make it install unsigned rule files in SpamAssassin.<br>  This issue affects Apache SpamAssassin: from 3.4.0 before 4.0.3.<br>  Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Code execution as root through one user's spamd preferences ## { #CVE-2026-133485 }

CVE-2026-133485 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133485) [\[CVE json\]](./CVE-2026-133485.cve.json) [\[OSV json\]](./CVE-2026-133485.osv.json)



_Last updated: 2026-12-17T16:01:27.302Z_

### Affected

* Apache SpamAssassin from 3.4.2 before 4.0.3


### Description

<p>A user who can set their own preferences for spamd can change the settings used to scan other users' mail in SpamAssassin from 3.4.2, and from 4.0.0 can run arbitrary code in spamd, as root when spamd is started as root.<br><span>This issue affects Apache SpamAssassin: from 3.4.2 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Locking of shared databases changed through one user's spamd preferences ## { #CVE-2026-120396 }

CVE-2026-120396 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120396) [\[CVE json\]](./CVE-2026-120396.cve.json) [\[OSV json\]](./CVE-2026-120396.osv.json)



_Last updated: 2026-12-17T16:06:20.628Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A user who can set their own preferences for spamd can make other users' scans lock shared databases in a way that does not exclude other processes in SpamAssassin.<br>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Spam scoring of other users' mail changed through one user's spamd preferences ## { #CVE-2026-120395 }

CVE-2026-120395 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120395) [\[CVE json\]](./CVE-2026-120395.cve.json) [\[OSV json\]](./CVE-2026-120395.osv.json)



_Last updated: 2026-12-17T16:06:10.181Z_

### Affected

* Apache SpamAssassin from 3.3.0 before 4.0.3


### Description

A user who can set their own preferences for spamd can change how other users' mail is scored in SpamAssassin.<br>This issue affects Apache SpamAssassin: from 3.3.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Other users' DNS lookups controlled through one user's spamd preferences ## { #CVE-2026-120393 }

CVE-2026-120393 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120393) [\[CVE json\]](./CVE-2026-120393.cve.json) [\[OSV json\]](./CVE-2026-120393.osv.json)



_Last updated: 2026-12-17T16:05:55.358Z_

### Affected

* Apache SpamAssassin from 3.3.1 before 4.0.3


### Description

A user who can set their own preferences for spamd can control or disable the DNS-based tests applied to other users' mail in SpamAssassin.<br>This issue affects Apache SpamAssassin: from 3.3.1 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Other users' welcomelists changed through one user's spamd preferences ## { #CVE-2026-120392 }

CVE-2026-120392 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120392) [\[CVE json\]](./CVE-2026-120392.cve.json) [\[OSV json\]](./CVE-2026-120392.osv.json)



_Last updated: 2026-12-17T16:05:48.236Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A user who can set their own preferences for spamd can add senders to other users' welcomelists in SpamAssassin.<br>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Scan time limits bypassed by crafted message header fields ## { #CVE-2026-120193 }

CVE-2026-120193 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120193) [\[CVE json\]](./CVE-2026-120193.cve.json) [\[OSV json\]](./CVE-2026-120193.osv.json)



_Last updated: 2026-12-17T16:10:44.466Z_

### Affected

* Apache SpamAssassin from 3.4.0 before 4.0.3


### Description

A remote attacker can make SpamAssassin take much longer than its configured time limits to scan a message, tying up its processes, by sending a message with crafted header fields.<br>This issue affects Apache SpamAssassin: from 3.4.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted quoted-printable content ## { #CVE-2026-120183 }

CVE-2026-120183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120183) [\[CVE json\]](./CVE-2026-120183.cve.json) [\[OSV json\]](./CVE-2026-120183.osv.json)



_Last updated: 2026-12-17T16:17:53.049Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted quoted-printable content.<br>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## spamc delivers a message unscanned when spamd's reply is too large ## { #CVE-2026-120182 }

CVE-2026-120182 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120182) [\[CVE json\]](./CVE-2026-120182.cve.json) [\[OSV json\]](./CVE-2026-120182.osv.json)



_Last updated: 2026-12-17T16:07:56.191Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

A remote attacker can make spamc pass a spam message through unscanned, even when spamc is set not to fail open, by sending a large message with a long Subject header.<br>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted MIME part header ## { #CVE-2026-120181 }

CVE-2026-120181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120181) [\[CVE json\]](./CVE-2026-120181.cve.json) [\[OSV json\]](./CVE-2026-120181.osv.json)



_Last updated: 2026-12-17T16:17:21.254Z_

### Affected

* Apache SpamAssassin from 4.0.2 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption in SpamAssassin by sending a message with a crafted MIME part header.<br>This issue affects Apache SpamAssassin: from 4.0.2 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted HTML style ## { #CVE-2026-120137 }

CVE-2026-120137 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120137) [\[CVE json\]](./CVE-2026-120137.cve.json) [\[OSV json\]](./CVE-2026-120137.osv.json)



_Last updated: 2026-12-17T16:19:03.977Z_

### Affected

* Apache SpamAssassin from 3.2.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted HTML style.<br>This issue affects Apache SpamAssassin: from 3.2.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted HTML attribute ## { #CVE-2026-119464 }

CVE-2026-119464 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-119464) [\[CVE json\]](./CVE-2026-119464.cve.json) [\[OSV json\]](./CVE-2026-119464.osv.json)



_Last updated: 2026-12-17T16:18:57.762Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

<p>A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted HTML attribute.<br>This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted message header ## { #CVE-2026-119456 }

CVE-2026-119456 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-119456) [\[CVE json\]](./CVE-2026-119456.cve.json) [\[OSV json\]](./CVE-2026-119456.osv.json)



_Last updated: 2026-12-17T16:16:51.063Z_

### Affected

* Apache SpamAssassin from 3.1.2 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header.<br>This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted message header fields ## { #CVE-2026-119455 }

CVE-2026-119455 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-119455) [\[CVE json\]](./CVE-2026-119455.cve.json) [\[OSV json\]](./CVE-2026-119455.osv.json)



_Last updated: 2026-12-17T16:16:42.673Z_

### Affected

* Apache SpamAssassin from 3.1.2 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption in SpamAssassin by sending a message with crafted header fields.<br>This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted message header field ## { #CVE-2026-119454 }

CVE-2026-119454 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-119454) [\[CVE json\]](./CVE-2026-119454.cve.json) [\[OSV json\]](./CVE-2026-119454.osv.json)



_Last updated: 2026-12-17T16:16:36.813Z_

### Affected

* Apache SpamAssassin from 3.1.2 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.<br>This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.<br>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted attachment with ExtractText enabled ## { #CVE-2026-118980 }

CVE-2026-118980 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118980) [\[CVE json\]](./CVE-2026-118980.cve.json) [\[OSV json\]](./CVE-2026-118980.osv.json)



_Last updated: 2026-12-17T16:18:16.906Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin, when the ExtractText plugin is enabled, by sending a message with a crafted attachment.<br>This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br>Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted address header field ## { #CVE-2026-118473 }

CVE-2026-118473 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118473) [\[CVE json\]](./CVE-2026-118473.cve.json) [\[OSV json\]](./CVE-2026-118473.osv.json)



_Last updated: 2026-12-17T16:15:33.848Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

<p>A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted address header field.<br><span>This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from a crafted Received header field ## { #CVE-2026-118416 }

CVE-2026-118416 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118416) [\[CVE json\]](./CVE-2026-118416.cve.json) [\[OSV json\]](./CVE-2026-118416.osv.json)



_Last updated: 2026-12-17T16:15:11.680Z_

### Affected

* Apache SpamAssassin from 3.0.2 before 4.0.3


### Description

<p>A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted Received header field.<br><span>This issue affects Apache SpamAssassin: from 3.0.2 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted Received header fields ## { #CVE-2026-118362 }

CVE-2026-118362 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118362) [\[CVE json\]](./CVE-2026-118362.cve.json) [\[OSV json\]](./CVE-2026-118362.osv.json)



_Last updated: 2026-12-17T16:12:13.341Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<p>A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.<br><span>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## spamc protocol header injection ## { #CVE-2026-117484 }

CVE-2026-117484 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117484) [\[CVE json\]](./CVE-2026-117484.cve.json) [\[OSV json\]](./CVE-2026-117484.osv.json)



_Last updated: 2026-12-17T16:05:29.262Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<div><div><span>Improper neutralization of CRLF sequences ('CRLF Injection') vulnerability in Apache SpamAssassin spamc.<br>A username containing CR/LF characters can inject additional headers into the spamd protocol request.</span></div></div><p></p><p>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.</p><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## denial of service in OLEVBMacro plugin ## { #CVE-2026-117483 }

CVE-2026-117483 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117483) [\[CVE json\]](./CVE-2026-117483.cve.json) [\[OSV json\]](./CVE-2026-117483.osv.json)



_Last updated: 2026-12-17T16:21:01.086Z_

### Affected

* Apache SpamAssassin from 3.4.3 before 4.0.3


### Description

<div><div><span>Improper handling of highly compressed data ('Data Amplification') vulnerability in the Apache SpamAssassin OLEVBMacro plugin.<br>A crafted email attachment can cause excessive cpu consumption during scanning.</span></div></div><p></p><p>This issue affects Apache SpamAssassin: from 3.4.3 before 4.0.3.</p><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Giovanni Bechis (finder)


## Path traversal in `spamd --virtual-config-dir` ## { #CVE-2026-117482 }

CVE-2026-117482 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117482) [\[CVE json\]](./CVE-2026-117482.cve.json) [\[OSV json\]](./CVE-2026-117482.osv.json)



_Last updated: 2026-12-17T16:03:07.508Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<div><div><span>Improper limitation of a pathname to a restricted directory ('Path Traversal') vulnerability in Apache SpamAssassin spamd.</span></div><div><span>When --virtual-config-dir is used, a crafted username can make spamd read preferences from, and store per-user data in, directories outside the configured tree.</span></div></div><p></p><p>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.</p><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Giovanni Bechis (finder)


## LDAP filter injection in spamd user preferences lookup ## { #CVE-2026-117481 }

CVE-2026-117481 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117481) [\[CVE json\]](./CVE-2026-117481.cve.json) [\[OSV json\]](./CVE-2026-117481.osv.json)



_Last updated: 2026-12-17T16:05:03.842Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<div><div><span>Improper neutralization of special elements used in an LDAP query ('LDAP Injection') vulnerability in Apache SpamAssassin spamd.<br>When user preferences are loaded from LDAP, a crafted username can alter the search filter and cause the preferences of other users to be loaded.</span></div><br><div><span>This issue affects Apache SpamAssassin: from 3.0.0 through 4.0.2.</span></div><br></div><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Giovanni Bechis (finder)


## SQL injection in spamd user preferences with user_scores_sql_custom_query ## { #CVE-2026-117480 }

CVE-2026-117480 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117480) [\[CVE json\]](./CVE-2026-117480.cve.json) [\[OSV json\]](./CVE-2026-117480.osv.json)



_Last updated: 2026-12-17T16:03:16.231Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<div><div><span>Improper neutralization of special elements used in an SQL command ('SQL Injection') vulnerability in Apache SpamAssassin spamd.<br>When a custom user preferences SQL query is configured, a crafted username can inject SQL, allowing access to other users' preferences or execution of arbitrary SQL statements with the privileges of the preferences database account.</span></div><br><div><span>This issue affects Apache SpamAssassin: from 3.0.0 through 4.0.2.<br><br></span></div></div><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Giovanni Bechis (finder)


## Denial of service in spamd when SSL is enabled ## { #CVE-2026-116373 }

CVE-2026-116373 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116373) [\[CVE json\]](./CVE-2026-116373.cve.json) [\[OSV json\]](./CVE-2026-116373.osv.json)



_Last updated: 2026-12-17T16:10:21.706Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<p>A remote attacker who can connect to spamd can cause a denial of service in SpamAssassin's spamd daemon, when it runs with SSL enabled, by opening SSL connections to it.<br><span>This issue affects Apache SpamAssassin: before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p><p><span>Until they can upgrade, users can use a firewall to allow connections to the spamd SSL port only from trusted IP addresses, which limits possible attackers to those addresses. spamd's own&nbsp;&nbsp;</span><span>--allowed-ips option does not provide this protection.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


## Excessive scan time from crafted message header fields ## { #CVE-2026-115944 }

CVE-2026-115944 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115944) [\[CVE json\]](./CVE-2026-115944.cve.json) [\[OSV json\]](./CVE-2026-115944.osv.json)



_Last updated: 2026-12-17T16:11:00.465Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.<div><p>This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.<br><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p></div>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Arno Pol (finder)


## Excessive scan time from crafted message content ## { #CVE-2026-115939 }

CVE-2026-115939 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115939) [\[CVE json\]](./CVE-2026-115939.cve.json) [\[OSV json\]](./CVE-2026-115939.osv.json)



_Last updated: 2026-12-17T16:17:35.276Z_

### Affected

* Apache SpamAssassin from 3.0.0 before 4.0.3


### Description

<p>A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted body or headers.<br><span>This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.<br></span><span>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</span></p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Arno Pol (finder)


## Excessive CPU and memory use from UTF-16 text parts ## { #CVE-2026-92875 }

CVE-2026-92875 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92875) [\[CVE json\]](./CVE-2026-92875.cve.json) [\[OSV json\]](./CVE-2026-92875.osv.json)



_Last updated: 2026-12-17T16:19:15.313Z_

### Affected

* Apache SpamAssassin from 3.4.2 before 4.0.3


### Description

<p>A remote attacker can cause extreme CPU and memory consumption in 
SpamAssassin by sending a crafted message containing a text part that declares a
 `UTF-16` charset.</p><p>This issue affects Apache SpamAssassin: from 3.4.2 before 4.0.3.</p><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Ho1aAs <xxy010605@gmail.com> (finder)


## Code execution from rulesets evading sa-update checks ## { #CVE-2026-92866 }

CVE-2026-92866 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92866) [\[CVE json\]](./CVE-2026-92866.cve.json) [\[OSV json\]](./CVE-2026-92866.osv.json)



_Last updated: 2026-12-17T16:01:04.246Z_

### Affected

* Apache SpamAssassin from 4.0.0 before 4.0.3


### Description

<p>`sa-update` is supposed to neutralize directives in downloaded rulesets 
that can load code or run commands unless `--allowplugins` is given, it's possible to evade the checks and execute code as root user.<br><br>This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.</p><p>Users are recommended to upgrade to version 4.0.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99


### Credits
* Ho1aAs <xxy010605@gmail.com> (finder)


## Apache SpamAssassin has an OS Command Injection vulnerability ## { #CVE-2020-1946 }

CVE-2020-1946 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-1946) [\[CVE json\]](./CVE-2020-1946.cve.json) [\[OSV json\]](./CVE-2020-1946.osv.json)



_Last updated: 2021-03-25T09:15:51.926Z_

### Affected

* Apache SpamAssassin from Apache SpamAssassin before 3.4.5


### Description

In Apache SpamAssassin before 3.4.5, malicious rule configuration (.cf) files can be configured to run system commands without any output or errors. With this, exploits can be injected in a number of scenarios.  In addition to upgrading to SA version 3.4.5, users should only use update channels or 3rd party .cf files from trusted places. 

### References
* https://s.apache.org/3r1wh


### Credits
* Apache SpamAssassin would like to thank Damian Lukowski at credativ for ethically reporting this issue.
