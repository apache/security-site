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

## Broker SQL routing debug endpoints can disclose routing metadata without Basic Auth authorization ## { #CVE-2026-149217 }

CVE-2026-149217 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149217) [\[CVE json\]](./CVE-2026-149217.cve.json) [\[OSV json\]](./CVE-2026-149217.osv.json)



_Last updated: 2026-12-17T09:37:34.752Z_

### Affected

* Apache Pinot at 1.6.0


### Description

<p>Apache Pinot 1.6.0 is affected when the broker uses either built-in Basic Auth provider, whether backed by configured principals or ZooKeeper. The broker SQL routing debug endpoints can return routing metadata to callers without valid credentials or permission to access the target table. The metadata can include server instance identifiers and segment names. It is unknown whether earlier releases are affected.</p><p>Users should upgrade to Apache Pinot 1.6.1, the first release that contains the fix. The fix was merged in Apache Pinot PR #20506 (commit 4b98b1e5bd) and backported in commit e798d0e1db.</p>

### References
* https://github.com/apache/pinot/pull/20506
* https://github.com/xiangfu0/pinot/commit/e798d0e1db79524745009e782857bf83401e8af4
* https://lists.apache.org/thread/r9v7tsvtn0yb9omxbt8fjyqdw185vlng


### Credits
* F1Security Team HLML (@HLMLSAMDO) (finder)


## Groovy query policy bypass on the server gRPC listener ## { #CVE-2026-148701 }

CVE-2026-148701 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-148701) [\[CVE json\]](./CVE-2026-148701.cve.json) [\[OSV json\]](./CVE-2026-148701.osv.json)



_Last updated: 2026-12-17T09:41:03.061Z_

### Affected

* Apache Pinot from 0.10.0 through 1.6.0


### Description

Apache Pinot 0.10.0 through 1.6.0 allows some direct single-stage server gRPC queries to invoke Groovy even when the broker or table query policy disables it. This affects deployments where a client can reach the server query listener and satisfy any applicable transport and table access controls. Supplied Groovy can execute in the server process. The upstream fix enforces the policy at the server listener and rejects these queries at gRPC brokers before dispatch. Users should upgrade to Apache Pinot 1.6.1, the first release containing the fix.

### References
* https://github.com/apache/pinot/pull/20481
* https://lists.apache.org/thread/cm3lz411gf61p085w68fgthf6grwldzh


### Credits
* Apache Software Foundation Tooling (ASF security scan) (reporter)


## Single-stage logical-table queries omit backing-table row policies ## { #CVE-2026-148700 }

CVE-2026-148700 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-148700) [\[CVE json\]](./CVE-2026-148700.cve.json) [\[OSV json\]](./CVE-2026-148700.osv.json)



_Last updated: 2026-12-17T09:42:42.574Z_

### Affected

* Apache Pinot from 1.4.0 through 1.6.0


### Description

Incorrect authorization in the Apache Pinot single-stage query engine can disclose rows excluded by policies on physical tables behind a logical table. This requires an authenticated caller with READ access to the backing tables, a configured logical table, and broker row and column authorization enabled with an applicable row policy. The affected Apache Pinot versions are 1.4.0 through 1.6.0 inclusive.<br><br>The fix merged upstream in Apache Pinot pull request #20422. Apache Pinot 1.6.1 is the first fixed release. It includes backport 03e9851433 and the Helix instance-capability prerequisite from #20058 at e8eed2485d. Affected deployments should upgrade to Apache Pinot 1.6.1. Until they upgrade, restrict access to logical tables whose backing tables enforce row policies.

### References
* https://github.com/apache/pinot/pull/20422
* https://github.com/apache/pinot/commit/417d9e895595460ffb9afe6faad30a4a733c70a6
* https://lists.apache.org/thread/7ndzoon8wrqc2k2dytz2h4bhm4ko9gxj


### Credits
* Javier García Herrera (finder)
* Jiseok Bang and Seungkwang Lee (Department of Cybersecurity, Dankook University, South Korea) (finder)


## Stored cursor results can disclose LOOKUP dimension-table data without read permission ## { #CVE-2026-145482 }

CVE-2026-145482 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145482) [\[CVE json\]](./CVE-2026-145482.cve.json) [\[OSV json\]](./CVE-2026-145482.osv.json)



_Last updated: 2026-12-17T09:37:03.669Z_

### Affected

* Apache Pinot at 1.6.0


### Description

Apache Pinot 1.6.0 is confirmed affected by an authorization flaw in the broker when serving stored cursor results derived from LOOKUP dimension tables. A caller without permission to read a dimension table may receive stored results derived from that table.<br><br>The fix records the LOOKUP dimension dependencies and rechecks authorization when stored cursor results are read. The fix merged to Apache Pinot master in PR #20459 on December 8, 2026. Apache Pinot 1.6.1 is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.

### References
* https://github.com/apache/pinot/pull/20459
* https://github.com/apache/pinot/commit/1c900065bdd7f0ef4d4753db1f50e9ee185a15ae
* https://lists.apache.org/thread/vhmc6dddvy44fk92vrf832342z5x7bt1


### Credits
* Sunny Raghvendra Singh (finder)


## Controller resource exhaustion during batch segment metadata archive extraction ## { #CVE-2026-145481 }

CVE-2026-145481 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145481) [\[CVE json\]](./CVE-2026-145481.cve.json) [\[OSV json\]](./CVE-2026-145481.osv.json)



_Last updated: 2026-12-17T09:48:02.547Z_

### Affected

* Apache Pinot from 1.3.0 through 1.6.0


### Description

<p>Apache Pinot versions 1.3.0 through 1.6.0 are affected by uncontrolled resource consumption in the controller. An authenticated user with segment upload permission can cause excessive controller resource use during batch segment metadata archive extraction, degrading controller availability or interrupting service. Users of affected versions should upgrade to Apache Pinot 1.6.1, the first release that fixes this issue.</p>

### References
* https://github.com/apache/pinot/commit/94cd9fbb9e637b4ee64e9dc135a49e95816d617b
* https://github.com/apache/pinot/commit/228e414c7186ad57473d07169d5f0f5e2390737c
* https://lists.apache.org/thread/gl4shfyxpzo76wvr4nzfjt7dybsyxl5s


### Credits
* Arpit Jain (@arpitjain099) (reporter)


## Controller schema validation can disclose table metadata before authorization ## { #CVE-2026-144415 }

CVE-2026-144415 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-144415) [\[CVE json\]](./CVE-2026-144415.cve.json) [\[OSV json\]](./CVE-2026-144415.osv.json)



_Last updated: 2026-12-17T09:47:01.255Z_

### Affected

* Apache Pinot from 0.12.0 through 1.6.0


### Description

<p>Apache Pinot Controller validates submitted schemas against stored table configuration before enforcing controller authorization. Validation errors can disclose limited table metadata, including table names and types and, in later affected versions, schema compatibility details. This affects deployments that rely on controller access controls and allow untrusted callers to reach the schema validation endpoint.</p><p>Apache Pinot pull request #19235 (e191209e31) moved controller authorization ahead of schema validation. Apache Pinot 1.6.1, released December 16, 2026, includes the controller backport (ab8435a9a0) and is the first fixed release. Users should upgrade to Apache Pinot 1.6.1 or later.</p>

### References
* https://github.com/apache/pinot/pull/19235
* https://lists.apache.org/thread/gs75jpm58q2yvxsmo1b5qcq05rnwz0c8


### Credits
* buiih (GitHub: buihuyyy) (finder)


## Unvalidated segment download URIs can disclose file metadata outside the authorized storage location ## { #CVE-2026-140191 }

CVE-2026-140191 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140191) [\[CVE json\]](./CVE-2026-140191.cve.json) [\[OSV json\]](./CVE-2026-140191.osv.json)



_Last updated: 2026-12-17T09:44:04.960Z_

### Affected

* Apache Pinot from 0.11.0 through 1.6.0


### Description

Apache Pinot's controller did not adequately restrict the storage locations supplied with segment metadata uploads. An uploader may learn the existence or size of files outside the authorized storage location. Where access control is configured, the caller needs upload permission for the applicable endpoint. The default controller access-control implementation allows uploads.<br><br>Single-segment metadata uploads are affected from 0.11.0, batch metadata uploads from 1.3.0, and realtime reingestion from 1.4.0. Apache Pinot 1.6.0 is affected. Upgrade affected controllers to Apache Pinot 1.6.1, the first release containing the fix. Until all controllers are upgraded, restrict segment-upload access to trusted users and limit the controller's filesystem access to required storage.

### References
* https://github.com/apache/pinot/pull/20427
* https://lists.apache.org/thread/9t7npf3hsz5b5ly8dlcgrnqh7qgh6w1o


### Credits
* Alex Palinkash (finder)
* AnhCD (PTIT) (finder)
* ChoDX (verification, PTIT) (analyst)


## Materialized-view segment uploads can alter rewritten source-table query results ## { #CVE-2026-140184 }

CVE-2026-140184 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140184) [\[CVE json\]](./CVE-2026-140184.cve.json) [\[OSV json\]](./CVE-2026-140184.osv.json)



_Last updated: 2026-12-17T09:43:36.032Z_

### Affected

* Apache Pinot at 1.6.0


### Description

<p>Incorrect authorization in Apache Pinot 1.6.0 allows an authenticated principal with permission to upload data to a managed materialized view to affect the integrity of source-table query results that the broker rewrites to that view. Materialized-view query rewriting must be enabled and is disabled by default. The impact is limited to queries eligible for rewriting. Operators can disable materialized-view query rewriting as an interim mitigation.</p><p>Apache Pinot 1.6.1 is the first release containing the fix from PR #20426. Users should upgrade to Apache Pinot 1.6.1. For rolling upgrades with authenticated controllers, provision a dedicated managed materialized-view publisher and configure its credential on the Minions before upgrading the controllers.</p>

### References
* https://github.com/apache/pinot/pull/20426
* https://github.com/apache/pinot/commit/5fdf800472f05c3d8bd312cfb5cf1881b067b6fd
* https://github.com/xiangfu0/pinot/commit/0e045a4357421631f2b8cf7e57b6502f9c0a3e09
* https://lists.apache.org/thread/p3qy3d0d2qtchomfk13vq59zh86sfxg4


### Credits
* Shinya Murakami (reporter)


## Controller resource exhaustion from deeply nested archive paths during segment upload ## { #CVE-2026-140183 }

CVE-2026-140183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140183) [\[CVE json\]](./CVE-2026-140183.cve.json) [\[OSV json\]](./CVE-2026-140183.osv.json)



_Last updated: 2026-12-17T09:45:01.718Z_

### Affected

* Apache Pinot from 0.5.0 through 1.6.0


### Description

Apache Pinot 0.5.0 through 1.6.0 can spend excessive controller worker time processing deeply nested archive paths during segment uploads. This can delay other controller work. Limit segment uploads to trusted ingestion principals and bound concurrent uploads. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.

### References
* https://github.com/apache/pinot/pull/20424
* https://github.com/apache/pinot/pull/20467
* https://lists.apache.org/thread/o56kf4st83x5chrjv6zdj8md7cp6ht4b


### Credits
* Hongwei Li (@3rdn4Li) (finder)
* Junmin Zhu (@wzunknown) (finder)
* Zhun Wang (@1chig0) (finder)
* Jiacheng Zhong (@superboy-zjc) (finder)
* Han Dai (@DennyDai) (finder)
* Suyue Guo (@SuyueGuo) (finder)
* Songyang Peng (@alexps9) (finder)
* Ziyue Pan (@ziyue-pan) (finder)


## Broker response-store deletions are not confined to the response-store directory ## { #CVE-2026-140182 }

CVE-2026-140182 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140182) [\[CVE json\]](./CVE-2026-140182.cve.json) [\[OSV json\]](./CVE-2026-140182.osv.json)



_Last updated: 2026-12-17T09:46:42.170Z_

### Affected

* Apache Pinot from 1.3.0 through 1.6.0


### Description

Apache Pinot 1.3.0 through 1.6.0 does not consistently confine broker filesystem response-store deletions to the configured response-store directory. The confirmed storage-layer defect can damage data accessible to the broker process or disrupt availability. Remote reachability through the broker HTTP API has not been established. Restrict response-store deletion to trusted identities and limit broker filesystem permissions. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.

### References
* https://github.com/apache/pinot/pull/20423
* https://lists.apache.org/thread/twdxlrx6bd5f8nmsntxd7hd9q99zjkrf


### Credits
* AnhCD (PTIT) (finder)
* ChoDX (verification, PTIT) (analyst)


## Logical-table mapping updates omit authorization on the referenced physical tables ## { #CVE-2026-140181 }

CVE-2026-140181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140181) [\[CVE json\]](./CVE-2026-140181.cve.json) [\[OSV json\]](./CVE-2026-140181.osv.json)



_Last updated: 2026-12-17T09:45:24.873Z_

### Affected

* Apache Pinot from 1.4.0 through 1.6.0


### Description

<p>Missing authorization in the Apache Pinot controller allows an authenticated user with permission to create or update a logical table to change its mapping without the required permissions on the referenced physical tables. This can change which physical tables supply data to the logical table.</p><p>Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. If an upgrade is delayed, restrict logical-table configuration privileges to trusted operators.</p>

### References
* https://github.com/apache/pinot/pull/20457
* https://lists.apache.org/thread/33xgnc7js0950fbcwgpvxowozv7rool5


### Credits
* GPLaider (finder)


## Time-window segment deletion omits the configured segment-delete authorization check ## { #CVE-2026-140174 }

CVE-2026-140174 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140174) [\[CVE json\]](./CVE-2026-140174.cve.json) [\[OSV json\]](./CVE-2026-140174.osv.json)



_Last updated: 2026-12-17T09:42:33.148Z_

### Affected

* Apache Pinot from 1.0.0 through 1.6.0


### Description

<p>The Apache Pinot controller omits the table-scoped DeleteSegment authorization check for time-window segment deletion. In deployments with a custom action-aware authorization provider, an authenticated caller who has coarse DELETE access on the table and passes the provider’s fallback check can delete matching segments despite a policy that denies both DeleteTable and DeleteSegment. The deletion can make the affected data unavailable or cause permanent data loss, depending on retention and recovery options. Built-in Basic Auth and ZooKeeper-backed Basic Auth use table scope and coarse CRUD permissions for these operations.</p>

### References
* https://github.com/apache/pinot/pull/20460
* https://lists.apache.org/thread/2hz3wrhcqd02pn6325xjxotg3wtgylx2


### Credits
* Omar Mousa — Red Team & Security Researcher (finder)


## Segment metadata uploads can disclose controller-local file contents through deep-store copying ## { #CVE-2026-140173 }

CVE-2026-140173 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140173) [\[CVE json\]](./CVE-2026-140173.cve.json) [\[OSV json\]](./CVE-2026-140173.osv.json)



_Last updated: 2026-12-17T09:39:31.169Z_

### Affected

* Apache Pinot from 0.11.0 through 1.6.0


### Description

Apache Pinot 0.11.0 through 1.6.0 insufficiently validates copy sources for segment metadata uploads. A caller who can upload segments can cause the controller to copy full contents of files it can read into deep storage using the controller’s credentials. Retrieving the copy requires access to the destination segment or its stored object. Controller access is permissive by default. Operators can reduce exposure by restricting segment upload and download privileges and limiting the controller’s access to files and storage. Apache Pinot 1.6.1, released on December 16, 2026, is the first fixed release. It includes the primary fix in #20428 (3b35a6be50) and its companion #20427 (90b7488ffb). Users should upgrade to Apache Pinot 1.6.1.

### References
* https://github.com/apache/pinot/pull/20428
* https://github.com/apache/pinot/pull/20427
* https://lists.apache.org/thread/4mzw0jffg1ljszktrmgoplzkby9txqw9


### Credits
* Ryan xia (finder)
* Zachariah Mithani (AploSec) (finder)


## Multi-stage logical-table queries can read physical tables without read permission ## { #CVE-2026-140135 }

CVE-2026-140135 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140135) [\[CVE json\]](./CVE-2026-140135.cve.json) [\[OSV json\]](./CVE-2026-140135.osv.json)



_Last updated: 2026-12-17T09:40:40.183Z_

### Affected

* Apache Pinot from 1.4.0 through 1.6.0


### Description

<p>Missing authorization in the Apache Pinot multi-stage query engine can expose data from physical tables behind a logical table. In deployments that enforce table permissions, an authenticated user with permission to query a logical table can receive data from its backing tables without READ permission on those tables.</p><p>Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. If an upgrade is delayed, restrict access to logical tables that reference protected backing tables.</p>

### References
* https://github.com/apache/pinot/pull/20456
* https://lists.apache.org/thread/qvq9ms6gd23mm2fb4gqfkq67dyl70z37


### Credits
* GPLaider (finder)


## Materialized view creation permits reading source tables without read permission ## { #CVE-2026-140134 }

CVE-2026-140134 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140134) [\[CVE json\]](./CVE-2026-140134.cve.json) [\[OSV json\]](./CVE-2026-140134.osv.json)



_Last updated: 2026-12-17T09:43:21.478Z_

### Affected

* Apache Pinot at 1.6.0


### Description

In Apache Pinot 1.6.0, a user who could create or update a materialized view could access data derived from a source table without read permission on that table. Apache Pinot 1.6.1 checks source-table read permissions when a view is created or updated and enforces source-table access policies during refresh. Users should upgrade to Apache Pinot 1.6.1 or later.

### References
* https://github.com/apache/pinot/pull/20425
* https://github.com/apache/pinot/pull/20469
* https://lists.apache.org/thread/5jxzk3tr7z1n4bcygoxs1jphz16w9dfn


### Credits
* Javier García Herrera (finder)
* Shinya Murakami (reporter)


## Dimension-table row-level security bypass in multi-stage lookup joins ## { #CVE-2026-140126 }

CVE-2026-140126 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140126) [\[CVE json\]](./CVE-2026-140126.cve.json) [\[OSV json\]](./CVE-2026-140126.osv.json)



_Last updated: 2026-12-17T09:43:10.661Z_

### Affected

* Apache Pinot from 1.4.0 through 1.6.0


### Description

<p>Apache Pinot 1.4.0 through 1.6.0 can disclose values from rows excluded by a row-level security policy on an offline dimension table. The issue affects multi-stage lookup joins when broker row-level authorization is enabled, a row policy applies to the requester on the dimension table, and the authenticated requester has READ permission on the tables in the join. The broker checks table permission, but the lookup join can return values from matching dimension rows outside the requester’s row policy. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.</p>

### References
* https://github.com/apache/pinot/pull/20373
* https://pinot.apache.org/download/
* https://lists.apache.org/thread/s27h9dmfzbbgzq4qvs6cr6b891j6y3ws


### Credits
* Jiseok Bang (Department of Cybersecurity, Dankook University, South Korea) (finder)
* Seungkwang Lee (Department of Cybersecurity, Dankook University, South Korea) (finder)


## Row-level security bypass in single-stage GAPFILL on offline and real-time physical tables ## { #CVE-2026-140125 }

CVE-2026-140125 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140125) [\[CVE json\]](./CVE-2026-140125.cve.json) [\[OSV json\]](./CVE-2026-140125.osv.json)



_Last updated: 2026-12-21T08:50:12.429Z_

### Affected

* Apache Pinot from 1.4.0 through 1.5.1


### Description

Apache Pinot 1.4.0 through 1.5.1 does not enforce configured row-level filters for single-stage GAPFILL queries against offline and real-time physical tables. When broker row-level security is enabled and a row filter applies to the caller and table, an authenticated user with query access to that table can read data from rows the filter should exclude.<br><br>Upgrade to Apache Pinot 1.6.0, which applies the row filter to the query executed by the servers.

### References
* https://github.com/apache/pinot/pull/18529
* https://lists.apache.org/thread/2sy3lkmz4v7dpsgmwo7sh606dtmzokbg


### Credits
* Javier García Herrera (finder)


## Incorrect dimension-table authorization in single-stage partitioned subqueries ## { #CVE-2026-138353 }

CVE-2026-138353 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138353) [\[CVE json\]](./CVE-2026-138353.cve.json) [\[OSV json\]](./CVE-2026-138353.osv.json)



_Last updated: 2026-12-17T09:44:30.381Z_

### Affected

* Apache Pinot from 0.7.0 through 1.6.0


### Description

<p>When broker table-level access control is enabled, the Apache Pinot single-stage query engine can omit a dimension table from the authorization checks for a partitioned subquery. An authenticated user with permission to query a source table can infer information from a dimension table they lack permission to read. The reporter observed the behavior in 1.6.0. The affected range is based on source review. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1.</p>

### References
* https://github.com/apache/pinot/pull/20373
* https://lists.apache.org/thread/96hm7g0wpts42ds0r99t097901lw045c


### Credits
* EZO Labs Security (finder)


## Server code execution through untrusted Protobuf decoder artifacts ## { #CVE-2026-138352 }

CVE-2026-138352 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138352) [\[CVE json\]](./CVE-2026-138352.cve.json) [\[OSV json\]](./CVE-2026-138352.osv.json)



_Last updated: 2026-12-17T09:36:39.174Z_

### Affected

* Apache Pinot from 1.2.0 through 1.6.0


### Description

In Apache Pinot versions 1.2.0 through 1.6.0 inclusive, the Protobuf codegen decoder allowed a realtime table configuration to select a Java JAR from a location writable by an untrusted party. A caller able to configure such a table and supply the JAR could execute arbitrary code with the operating-system privileges of the Pinot Server when it initialized the decoder. In deployments where the Controller management API was reachable and permitted anonymous table and segment writes, a remote caller could exercise those privileges without credentials.<br><br>The reporter demonstrated the issue on 1.6.0. The affected range is based on release source. On December 1, 2026, the reporter verified that the fix merged into master (commit c3cf244) prevented code execution in the reported deployment. Apache Pinot 1.6.1, released December 16, 2026, is the first Apache Pinot release containing this fix.<br><br>On affected releases, restrict Controller access to trusted operator and service networks, enforce Controller authentication, and limit table configuration and segment writes to trusted identities. Review realtime tables using ProtoBufCodeGenMessageDecoder. Where compatible, use ProtoBufMessageDecoder with an operator-controlled descriptor.<br><br>Upgrade to Apache Pinot 1.6.1. If you use the Protobuf codegen decoder, configure the Server JVM property pinot.protobuf.codegen.decoder.allowed.jar.locations on each consuming Server before rolling out the upgrade. Allow only directories or storage prefixes writable by trusted administrators. Exclude segment storage and tenant-writable locations. The property has no effect on 1.6.0.

### References
* https://github.com/apache/pinot/commit/c3cf244dd6553e8badde16558ee34688509d7c8c
* https://lists.apache.org/thread/72zkz4xl0lq01wsjvocrvbhto9yfdght


### Credits
* Samuel Wong, DarkPoint Security Inc. (finder)


## Predictable administrator credentials during ZooKeeper Basic Auth initialization ## { #CVE-2026-138351 }

CVE-2026-138351 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138351) [\[CVE json\]](./CVE-2026-138351.cve.json) [\[OSV json\]](./CVE-2026-138351.osv.json)



_Last updated: 2026-12-17T09:36:51.839Z_

### Affected

* Apache Pinot from 0.11.0 through 1.6.0


### Description

Apache Pinot 0.11.0 through 1.6.0 uses a fixed bootstrap password when a controller configured for ZooKeeper Basic Auth initializes an empty user store and the operator omits access.control.init.password. The controller creates administrator records for the controller, broker, and server with the same credential. A person with network access to a service that authenticates against an unchanged record can gain its administrative privileges without a previously issued account. ZooKeeper Basic Auth is opt-in. Broker and server exposure depends on their respective authentication configurations.<br><br>For a new deployment using this factory, set a unique, deployment-specific bootstrap password before initializing the user store. For an existing deployment, check all three component records and rotate any default credentials. Editing the bootstrap configuration or restarting the controller does not rotate existing accounts. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. This version requires a nonblank bootstrap password before creating the first user records. Upgrading does not rotate existing administrator passwords.

### References
* https://github.com/apache/pinot/pull/20372
* https://lists.apache.org/thread/rltx4vbsdkop7f16zhnoy6x78o490zrf


### Credits
* kta1kri (reporter)


## Ingestion Groovy policy bypass in schema-defined transforms ## { #CVE-2026-138350 }

CVE-2026-138350 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138350) [\[CVE json\]](./CVE-2026-138350.cve.json) [\[OSV json\]](./CVE-2026-138350.osv.json)



_Last updated: 2026-12-17T09:38:08.475Z_

### Affected

* Apache Pinot from 0.10.0 through 1.6.0


### Description

<p>Apache Pinot 0.10.0 through 1.6.0 inclusive does not enforce the ingestion Groovy setting on transforms defined in schema fields. A user with permission to create or update a table’s schema can cause arbitrary code to run with the permissions of the process that ingests records using that schema. In 0.10.0, the issue affects deployments that explicitly disabled ingestion Groovy. From 0.11.0 onward, ingestion Groovy is disabled by default.</p><p>Workaround: Restrict access to controller schema validation, schema creation and updates, and table configuration changes to trusted administrators. Review stored schema transforms before using them in ingestion jobs.</p><p>Apache Pinot 1.6.1 is the first fixed release. Upgrade all controllers, servers, and minions to 1.6.1. If your deployment intentionally enables ingestion Groovy, set controller.disable.ingestion.groovy=false in cluster configuration before starting the rolling upgrade.</p>

### References
* https://github.com/apache/pinot/pull/19235
* https://github.com/apache/pinot/pull/19887
* https://github.com/apache/pinot/pull/19888
* https://lists.apache.org/thread/d0jmbzrjq4464c1qskp9s7m1xc7kprp0


### Credits
* n0mi1k (finder)
* kta1kri (finder)
* Alex Palinkash (finder)


## Controller privilege escalation through user account management with ZooKeeper-backed Basic Auth ## { #CVE-2026-138349 }

CVE-2026-138349 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138349) [\[CVE json\]](./CVE-2026-138349.cve.json) [\[OSV json\]](./CVE-2026-138349.osv.json)



_Last updated: 2026-12-17T09:38:26.552Z_

### Affected

* Apache Pinot from 0.12.0 through 1.6.0


### Description

<p>In Apache Pinot 0.12.0 through 1.6.0, controllers configured with ZooKeeper-backed Basic Auth did not consistently require administrator authorization for changes to user accounts. An authenticated non-administrator with access to the relevant controller operations could create an administrator account and gain controller administrator privileges.</p><p>Apache Pinot 1.6.1, released December 16, 2026, is the first release containing the fix. Users should upgrade to Apache Pinot 1.6.1. Until the upgrade is complete, restrict controller user and cluster management operations to dedicated administrators and review privileged account changes.</p>

### References
* https://github.com/apache/pinot/pull/20368
* https://lists.apache.org/thread/g4lnk2wmkv658crjv61hgjwgflflngk7


### Credits
* LiZhiyao (BUPT) (finder)


## Unsafe handling of time-series query plans in the server worker ## { #CVE-2026-138348 }

CVE-2026-138348 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138348) [\[CVE json\]](./CVE-2026-138348.cve.json)

_Last updated: 2026-12-17T09:40:25.676Z_

### Affected

* Apache Pinot from 1.3.0 through 1.6.0
* Apache Pinot before 1.3.0 unaffected


### Description

<p>Apache Pinot 1.3.0 through 1.6.0 accepts unregistered plan-node types during time-series worker plan deserialization and allows Groovy script functions in time-series leaf expressions. A caller who can submit plans to a worker configured to execute those expressions could run code with the privileges of the Pinot server process. Code execution was reported on version 1.6.0.<br>Restrict inbound access to each server’s query-worker port to trusted Pinot workloads. Where both multi-stage SQL and time-series execution can be disabled, set pinot.multistage.engine.enabled=false on every server and restart the servers. Disabling time-series queries on the broker alone leaves the worker decoder reachable.<br>Apache Pinot 1.6.1, released on December 16, 2026, is the first release containing the fix. Users running Apache Pinot 1.3.0 through 1.6.0 should upgrade to 1.6.1.</p>

### References
* https://github.com/apache/pinot/commit/c52014a721e778773661f559be16b1cfc201d26d
* https://lists.apache.org/thread/d9mz03wlh1by1hkx490wm7q0r1foggho


### Credits
* Rocco Calvi (@TecR0c) with TecSecurity working with TrendAI Zero Day Initiative (finder)
* Ho1aAs (for independently reporting unsafe time-series worker plan deserialization) (finder)


## Time-series broker queries can read tables outside the caller’s permissions ## { #CVE-2026-136583 }

CVE-2026-136583 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136583) [\[CVE json\]](./CVE-2026-136583.cve.json) [\[OSV json\]](./CVE-2026-136583.osv.json)



_Last updated: 2026-12-17T09:38:51.802Z_

### Affected

* Apache Pinot from 1.3.0 through 1.6.0


### Description

<p>Apache Pinot 1.3.0 through 1.6.0 can disclose protected time-series results when the time-series query engine is enabled. The engine is disabled by default. A broker user with restricted table permissions can retrieve metric and dimension values from a table outside their grants if the configured language plugin can query it. A caller without credentials can also obtain results on affected deployments using ZooKeeper-backed Basic Auth. On versions that support row-level filters, time-series queries can also return data those filters would exclude. Apache Pinot 1.6.1, released December 16, 2026, is the first release containing both the broker time-series authorization fix (#20369) and the related ZooKeeper-backed authentication fix (#20370). Users of affected versions should upgrade to Apache Pinot 1.6.1.</p>

### References
* https://github.com/apache/pinot/pull/20369
* https://github.com/apache/pinot/pull/20370
* https://lists.apache.org/thread/44swrbgon7xm75rq54fc72339h0lr2jt


### Credits
* Mike Read (GitHub: Michael-JRead) (reporter)


## Broker administration authentication bypass with ZooKeeper-backed Basic Auth ## { #CVE-2026-136456 }

CVE-2026-136456 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-136456) [\[CVE json\]](./CVE-2026-136456.cve.json) [\[OSV json\]](./CVE-2026-136456.osv.json)



_Last updated: 2026-12-17T09:39:13.323Z_

### Affected

* Apache Pinot from 1.0.0 through 1.6.0


### Description

Apache Pinot versions 1.0.0 through 1.6.0 have an authentication bypass affecting broker administration when ZooKeeper-backed Basic Auth is enabled on the broker. In Pinot 1.6.0, a caller who can reach the broker administration API without passing an independent authentication check can read protected operational metadata, such as instance tags, and change the broker’s runtime logging level without Pinot credentials. Operators can mitigate the issue by restricting broker administration to authenticated management traffic. Apache Pinot 1.6.1, released on December 16, 2026, is the first release containing the fix. Users of ZooKeeper-backed Basic Auth on the broker should upgrade to Apache Pinot 1.6.1.

### References
* https://github.com/apache/pinot/pull/20370
* https://lists.apache.org/thread/mtnd0bzpq2r2qkfx05n6r78m59r0xgst


### Credits
* Ho1aAs (reporter)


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
