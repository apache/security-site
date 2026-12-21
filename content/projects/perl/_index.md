---
title: Apache mod_perl security advisories
description: Security information for Apache mod_perl
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache mod_perl? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=mod_perl).

# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## OOB read in $r->write($buf, $len, $offset) ## { #CVE-2026-116799 }

CVE-2026-116799 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116799) [\[CVE json\]](./CVE-2026-116799.cve.json) [\[OSV json\]](./CVE-2026-116799.osv.json)



_Last updated: 2026-11-23T15:14:58.476Z_

### Affected

* Apache Perl from 1.99_01 through 2.0.13


### Description

<p> OOB read vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_01 through 2.0.13.</p><p><span>Note: The over-read data can be returned to the client in the response.</span></p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/pgxx83sc8mjvlhy9vpg0zr99nnnrq07r


### Credits
* Satoru Yano (finder)


## OOB read ($@ read with raw SvPVX() when $@ is an object) ## { #CVE-2026-116772 }

CVE-2026-116772 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116772) [\[CVE json\]](./CVE-2026-116772.cve.json) [\[OSV json\]](./CVE-2026-116772.osv.json)



_Last updated: 2026-11-23T15:14:01.127Z_

### Affected

* Apache Perl from 1.99_07 through 2.0.13


### Description

<p>OOB read vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_07 through 2.0.13.</p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/zdtb1bxz75cljdlnnd5x8mbzhsrzcwop


### Credits
* Satoru Yano (finder)


## NULL-pointer dereference (worker crash) in per-request $/ save ## { #CVE-2026-116043 }

CVE-2026-116043 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116043) [\[CVE json\]](./CVE-2026-116043.cve.json) [\[OSV json\]](./CVE-2026-116043.osv.json)



_Last updated: 2026-11-23T15:12:24.700Z_

### Affected

* Apache Perl from 1.99_01 through 2.0.13


### Description

<p>NULL pointer dereference, Out-of-bounds read vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_01 through 2.0.13.</p><p><span>Also fixes an out-of-bounds read in per-request $/ save/restore for which CVE-2026-116021 (now rejected) had previously been assigned.</span></p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/d2cz5gbgcxbzdcvphqq23xmlrhg1bkjd


### Credits
* Satoru Yano (finder)


## Stack buffer overflow in Apache2::Module::loaded() ## { #CVE-2026-116032 }

CVE-2026-116032 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116032) [\[CVE json\]](./CVE-2026-116032.cve.json) [\[OSV json\]](./CVE-2026-116032.osv.json)



_Last updated: 2026-11-23T15:09:00.707Z_

### Affected

* Apache Perl from 1.99_01 through 2.0.13


### Description

<p> Stack buffer overflow vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_01 through 2.0.13.</p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/nb1hoo3dt96o5nmwr7yjf2f75wb1h9h1


### Credits
* Satoru Yano (finder)


## Fixed-size stack buffer overflow in $r->set_basic_credentials() ## { #CVE-2026-116005 }

CVE-2026-116005 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116005) [\[CVE json\]](./CVE-2026-116005.cve.json) [\[OSV json\]](./CVE-2026-116005.osv.json)



_Last updated: 2026-11-23T15:08:02.906Z_

### Affected

* Apache Perl from 1.99_01 through 2.0.13


### Description

<p> Fixed-size stack buffer overflow vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_01 through 2.0.13.</p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/f6vyw4jtddsshwz8t2p766op5w2r85k5


### Credits
* Satoru Yano (finder)


## NULL pointer dereference under memory allocation failure conditions ## { #CVE-2026-116001 }

CVE-2026-116001 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116001) [\[CVE json\]](./CVE-2026-116001.cve.json) [\[OSV json\]](./CVE-2026-116001.osv.json)



_Last updated: 2026-11-23T15:07:18.481Z_

### Affected

* Apache Perl from 1.99_04 through 2.0.13


### Description

<p> NULL pointer dereference vulnerability in Apache Perl.</p><p>This issue affects Apache Perl: from 1.99_04 through 2.0.13.</p><p>Users are recommended to upgrade to version 2.0.14, which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/v8d5xbsx8xry7vg6y1844vyft6t7r7ls


### Credits
* Satoru Yano (finder)
