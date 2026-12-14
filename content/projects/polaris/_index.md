---
title: Apache Polaris security advisories
description: Security information for Apache Polaris
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Polaris? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Polaris).

You can read more about the security policy on:

- [Apache Polaris security model](https://github.com/apache/polaris/blob/main/SECURITY-THREAT-MODEL.md)
- [Apache Polaris Tools security model](https://github.com/apache/polaris-tools/blob/main/SECURITY-THREAT-MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security pages linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Improper verification of table metadata ## { #CVE-2026-130019 }

CVE-2026-130019 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130019) [\[CVE json\]](./CVE-2026-130019.cve.json)

_Last updated: 2026-12-04T20:59:31.459Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>When a table is loaded or committed, Polaris read the table metadata file from the table's own storage and used the location and the&nbsp;<code>write.data.path</code>&nbsp;/&nbsp;<code>write.metadata.path</code>&nbsp;values it contained, without comparing them to the locations recorded for the table in Polaris. A commit then persisted these values as the table's stored locations, and storage credentials vended for the table were scoped to them. A principal with write access to the storage of one table could therefore modify that table's metadata file so that it named the location of another table, and then obtain vended storage credentials covering the other table's data. These credentials allow reading, writing and deleting that data, and are issued even when per-table credential scoping (for example STS) is in use and with default settings.</p><p>Exploitation requires an authenticated principal that can write to a table's storage (for example with the credentials vended for its own table) and commit to that table. The data that can be reached is bounded by the storage role the catalog is configured with.</p><p>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</p><p>Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, loading a table whose metadata location or write paths differ from those recorded in Polaris is refused. Tables last committed by Polaris before 1.3.0 do not have these values recorded and are not protected until their next commit, which then validates and records all their locations.</p><p></p>

### References
* https://github.com/apache/polaris/pull/5911
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/3z1wlrfd6lrrrk73w36xp3x2d7hq7z5q


### Credits
* Alexandre Dutra (finder)
* Alexandre Dutra (remediation developer)
* Lawrence Yu (reporter)


## Improper validation of file paths in cleanup operations ## { #CVE-2026-130017 }

CVE-2026-130017 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130017) [\[CVE json\]](./CVE-2026-130017.cve.json)

_Last updated: 2026-12-06T16:11:48.836Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>When a table is dropped with purge, and when old metadata files are deleted after a commit (<code>write.metadata.delete-after-commit.enabled</code>), Polaris deleted file paths that it read from files stored in the table's own storage (the table metadata file, manifest lists and manifests) without checking that they were located under the table. In addition, the storage location used to scope the credentials of a purge task was read from the table metadata file instead of from the table recorded in Polaris. A principal able to write to a table's storage could therefore add paths belonging to other tables or buckets to those files, so that Polaris deleted them using the cleanup credentials, or widen the scope of the purge credentials.</p><p>The impact depends on the storage credentials used for the cleanup. With per-table scoped credentials (for example STS credential vending), deletes outside the table's own locations are refused by the storage service unless the credentials also cover the other data; with catalogs that do not use scoped credentials (for example&nbsp;<code>stsUnavailable</code>), or storage roles that span several tables or buckets, objects of other tables can be deleted. Exploitation requires an authenticated principal that can write to a table's storage and either holds the privilege to drop the table with purge (the&nbsp;<code>DROP_WITH_PURGE_ENABLED</code>&nbsp;feature flag must be enabled, which is not the default since 1.0.0) or can commit to a table with&nbsp;<code>write.metadata.delete-after-commit.enabled</code>.</p><p>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</p><p>Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, purge tasks and metadata cleanup after a commit only delete files under the locations recorded on the table, and purge task credentials are scoped from the recorded locations. Purging a table whose metadata does not match its recorded locations is refused.</p><p>Tables last committed by Polaris before 1.3.0 do not have their custom write.data.path and write.metadata.path locations recorded; for these tables, purge still takes these two locations from the table metadata until the table is next committed, which validates and records all of its locations.</p>

### References
* https://github.com/apache/polaris/pull/5912
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/wtvt96bq4pv2bvfh96hr79qo353b984g


### Credits
* Lawrence Yu (finder)
* Alexandre Dutra (analyst)


## Incorrect authorization in location overlap validation ## { #CVE-2026-130015 }

CVE-2026-130015 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130015) [\[CVE json\]](./CVE-2026-130015.cve.json)

_Last updated: 2026-12-04T20:55:14.147Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>An Iceberg table may keep data or metadata outside its base location through the&nbsp;<code>write.data.path</code>&nbsp;and&nbsp;<code>write.metadata.path</code>&nbsp;properties, and storage credentials vended for the table cover those paths. The overlap checks that run when a table or namespace is created compared only the base locations of sibling tables, and never the write paths. A principal allowed to create tables in a namespace could therefore create a table whose write path points at the default location of a table or namespace that did not exist yet, and obtain storage credentials that cover it. When another principal then created a table or namespace at that location, the overlap check did not detect the conflict, and the credentials issued earlier gave access to that principal's data. Tables with write paths outside their own location were also accepted at creation although every later load of them was refused.</p><p>By default (<code>ALLOW_UNSTRUCTURED_TABLE_LOCATION</code>&nbsp;disabled), only the credentials issued when the table was created cover the write path, and they are valid for a limited time (one hour by default). When&nbsp;<code>ALLOW_UNSTRUCTURED_TABLE_LOCATION</code>&nbsp;is enabled, and for&nbsp;<code>EXTERNAL</code>&nbsp;catalogs, credentials vended on every load of the table cover its write paths. Exploitation requires an authenticated principal with permission to create tables in a namespace, and that another principal later creates a table or namespace at a location the attacker can predict. Deployments that set&nbsp;<code>ALLOW_TABLE_LOCATION_OVERLAP</code>&nbsp;to true accept overlapping locations by design.</p><p>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</p><p>Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, sibling overlap checks include the write paths of sibling tables, tables with write paths outside their own location are rejected at creation unless&nbsp;<code>ALLOW_UNSTRUCTURED_TABLE_LOCATION</code>&nbsp;is enabled, and credentials are no longer vended for a table whose write paths overlap another table or namespace.</p>

### References
* https://github.com/apache/polaris/pull/5910
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/yhczxvro06dtb10rmn3hp3pj1mhrs4f6


### Credits
* Lawrence Yu (finder)
* Alexandre Dutra (analyst)


## Incorrect authorization in table rename operation ## { #CVE-2026-129974 }

CVE-2026-129974 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129974) [\[CVE json\]](./CVE-2026-129974.cve.json)

_Last updated: 2026-12-04T20:46:41.553Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>When a table was renamed into a different namespace, Polaris did not validate the table's stored locations against the destination namespace, as it does when a table is created: neither the catalog's allowed locations, nor the namespace boundary (unless&nbsp;<code>ALLOW_UNSTRUCTURED_TABLE_LOCATION</code>&nbsp;is enabled), nor overlap with the destination's sibling tables was checked, and the renamed table kept its old location. In addition, the location checks applied to existing tables when committing and when vending storage credentials did not compare the table's location with its parent namespace's location. A principal able to create and drop tables in one namespace and create tables in another could therefore cause a table to point outside the boundaries of its namespace, including at the location of tables that are created later by other principals. Storage credentials vended for the renamed table then covered that data and remained valid for access after the principal's privileges on the original namespace were revoked, allowing the data to be read, overwritten or deleted. Views are affected by the same rename gap, but Polaris does not vend credentials for views.</p><p>Exploitation requires an authenticated principal with permission to create and drop tables in the source namespace, to create tables in the destination namespace, and to read and write data on the renamed table, plus another principal that later creates tables under the location the attacker has claimed. The optimized sibling check (<code>OPTIMIZED_SIBLING_CHECK</code>), when enabled, prevents the overlap part of the issue but not the missing namespace-boundary validation.</p><p>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</p><p>Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, a table or view rename validates locations as if the entity were created in the destination namespace, and existing tables are validated against their parent namespace's location on commit and credential vending. Note that this is a behavior change: with&nbsp;<code>ALLOW_UNSTRUCTURED_TABLE_LOCATION</code><code>=false</code>&nbsp;(the default), renaming a table into another namespace is only possible if its location lies within the destination namespace's location, and existing tables whose location lies outside their namespace's location are refused at commit and credential vending with HTTP 403.</p>

### References
* https://github.com/apache/polaris/pull/5856
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/hzp2jppq41jhc6hb0lco2srtzvlhx5s7


### Credits
* Lawrence Yu (finder)
* Alexandre Dutra (analyst)


## Incorrect validation in handling of catalog allowed locations ## { #CVE-2026-129962 }

CVE-2026-129962 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129962) [\[CVE json\]](./CVE-2026-129962.cve.json)

_Last updated: 2026-12-04T20:40:21.857Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>When a catalog is created or updated, Polaris rejects allowed locations that overlap those of another catalog, comparing them as supplied. When a table location is later validated against the catalog's allowed locations, Polaris removed one trailing slash from each allowed location first. A location ending in an empty path segment, such as a bucket root followed by an extra slash, was therefore treated as distinct from a sibling catalog's location during the overlap check, yet was interpreted as the whole bucket (or container path) during later validation. A principal able to set the allowed locations of one catalog could thereby place tables, and obtain storage credentials, under the storage prefix of another catalog. The same inconsistency existed in the Azure location comparison for paths with an empty leading segment.</p><p>Exploitation requires an authenticated principal holding&nbsp;<code>CATALOG_WRITE_PROPERTIES</code>&nbsp;(or an equivalent privilege) on one catalog. The vended credentials come from that catalog's own storage configuration, so the other catalog's data is only reachable if that storage role or identity already has access to it. Amazon S3, Google Cloud Storage and Azure Data Lake Storage (for paths below the container root) are affected. Deployments that set&nbsp;<code>ALLOW_OVERLAPPING_CATALOG_URLS</code>&nbsp;to true allow overlapping catalog locations by design.</p><p>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</p><p>Users are recommended to upgrade to version 1.9.0, which fixes the issue.</p>

### References
* https://github.com/apache/polaris/pull/5849
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/jy99m0h6lzhlgbwdlpb7w3h6t8fdb9w5


### Credits
* Austen Tomek (finder)
* Alexandre Dutra (remediation developer)


## Incorrect authorization in location-overlap validation ## { #CVE-2026-129921 }

CVE-2026-129921 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129921) [\[CVE json\]](./CVE-2026-129921.cve.json)

_Last updated: 2026-12-04T20:36:46.952Z_

### Affected

* Apache Polaris from 0.9.0-incubating through 1.8.0
* Apache Polaris at 1.9.0 unaffected


### Description

<p>When creating or updating a table or namespace, the default (list-based) sibling check skipped any sibling whose name equaled the entity being validated, regardless of whether the sibling was a table or a namespace. Because a table and a namespace may share the same name under one parent namespace, a table could be created at the same storage location as a sibling namespace of the same name (and vice versa), and the two were never compared. A principal allowed to create tables in a namespace could therefore obtain storage credentials, vended for its own table, that also cover the data of tables subsequently created in the same-named child namespace, which that principal is not authorized to access through Polaris.</p><p><span>Exploitation requires an authenticated principal with permission to create a table in the parent namespace, and a child namespace whose name matches that table's name. The check is enabled by default; deployments that set&nbsp;</span><code>ALLOW_TABLE_LOCATION_OVERLAP</code><span>&nbsp;to true accept overlapping locations by design, and deployments using the optimized sibling check (</span><code>OPTIMIZED_SIBLING_CHECK</code><span>) were not affected.</span></p><p><span>This issue affects Apache Polaris: from 0.9.0 before 1.9.0.</span></p><p><span>Users are recommended to upgrade to version 1.9.0, which fixes the issue.</span></p>

### References
* https://github.com/apache/polaris/pull/5848
* https://github.com/apache/polaris/releases/tag/apache-polaris-1.9.0
* https://lists.apache.org/thread.html/o5ss0l2ltj6j7mtmhzy3bc9504fcjgy9


### Credits
* Lawrence Yu (finder)
* Alexandre Dutra (remediation developer)


## Allows authorized table writers to redirect server-side Iceberg FileIO requests to attacker-controlled endpoints using operation-scoped storage credentials ## { #CVE-2026-97395 }

CVE-2026-97395 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97395) [\[CVE json\]](./CVE-2026-97395.cve.json) [\[OSV json\]](./CVE-2026-97395.osv.json)



_Last updated: 2026-09-29T13:57:28.261Z_

### Affected

* Apache Polaris before 1.8.0


### Description

Apache Polaris allows an authenticated principal with permission to create or update Iceberg table properties to set FileIO client settings such as s3.endpoint in table metadata.<div><br></div><div>In versions &lt; 1.8.0, when Polaris performs server-side Iceberg operations, including commits and purges, it may use those settings to construct its (server-side) FileIO client. If the catalog storage configuration does not override the endpoint, Polaris can send storage requests to a host chosen by the table writer, using credentials scoped to the operation.</div><div><br></div><div>This can redirect server-side storage traffic and expose request authentication material to the chosen endpoint. Deployments are affected when table writers are not trusted to configure server-side storage endpoints.</div>

### References
* https://lists.apache.org/thread.html/nrk339vtlkpsjw3mg4mqw52j0167wyph


### Credits
* vignesh a <imavignesh27@gmail.com> (reporter)


## register endpoint reads attacker-controlled storage location before allowed-locations validation ## { #CVE-2026-64640 }

CVE-2026-64640 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-64640) [\[CVE json\]](./CVE-2026-64640.cve.json) [\[OSV json\]](./CVE-2026-64640.osv.json)



_Last updated: 2026-08-06T09:08:05.017Z_

### Affected

* Apache Polaris through 1.6.0


### Description

Apache Polaris did not consistently validate storage locations supplied during table and view registration.<br><br><div>An authenticated principal with permission to register a table or view could, depending on the affected release and registration path, cause Polaris to use the catalog's storage credentials to read a caller-selected Iceberg metadata file before verifying that the file was within the catalog's allowed storage locations.</div><div>If the catalog's underlying credentials could read an object outside&nbsp;that boundary, this could disclose limited information from the object.</div><br><div>Polaris could also accept registration metadata located within an allowed location that contained references to storage locations outside the allowed boundary.</div><div>This second condition did not itself cause Polaris to read the&nbsp;referenced external locations during registration.</div><br><div>The demonstrated impact is limited to confidentiality.</div><div>No unauthorized data&nbsp;modification or availability impact has been demonstrated.</div><br><div>The server-side read requires a deployment using S3 credential vending and an object outside the allowed locations that the catalog's underlying storage credentials can read.</div><div>Exploitation requires an authenticated principal with&nbsp;table- or view-registration privileges.</div>

### References
* https://lists.apache.org/thread/scd8p9wy8b9j3om5wohbotpfycnmmjl4


### Credits
* Andrea Cosentino (finder)


## write.metadata.path changes could bypass location validation and broaden delegated storage access ## { #CVE-2026-42812 }

CVE-2026-42812 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42812) [\[CVE json\]](./CVE-2026-42812.cve.json) [\[OSV json\]](./CVE-2026-42812.osv.json)



_Last updated: 2026-05-04T16:28:09.922Z_

### Affected

* Apache Polaris before 1.4.1


### Description

<span style="background-color: rgb(255, 255, 255);">In Apache Iceberg, the table's metadata files are control files: they tell readers
which data files belong to the table and which table version to read.
<br><br>
`write.metadata.path` is an optional table property that tells Polaris
where to
write those metadata files. <br>For a table already registered in a
Polaris-managed
catalog, changing only that property through an `ALTER TABLE`-style settings
change (not a row-level `INSERT`, `SELECT`, `UPDATE`, or `DELETE`) bypasses
the commit-time branch that is supposed to revalidate storage locations.

The full persisted / credential-vending variant requires the affected
catalog
to have `polaris.config.allow.unstructured.table.location=true`, with
`allowedLocations` broad enough to include the attacker-chosen target.
<br><br>`allowedLocations` is the admin-configured allowlist of storage paths that
the
catalog is allowed to use. Public project materials suggest that this flag
is a
real supported compatibility / layout mode, not just a contrived lab-only
prerequisite.
<br>
In that configuration, a user who can change table settings can cause Apache Polaris
itself to write new table metadata to an attacker-chosen reachable storage
location before the intended location-validation branch runs.

If the later concrete-path validation also accepts that location, Polaris
persists the resulting metadata path into stored table state. Later
table-load
and credential APIs can then return temporary cloud-storage credentials for
the
same location without revalidating it. In plain terms, Polaris can later
hand
out temporary storage access for the same attacker-chosen area.

That attacker-chosen area does not need to be limited to the poisoned
table's
own files. If it is a broader storage prefix, another table's prefix, or,
depending on configuration or provider behavior, even a bucket/container
root,
the resulting disclosure or corruption scope can extend to any data and
metadata Polaris can reach there.
<br><br>
The practical consequences are therefore similar to the staged-create
credential-vending issue already discussed: data and metadata reachable in
that
storage scope can be exposed and, if write-capable credentials are later
issued, modified, corrupted, or removed. Even before that later credential
step, Polaris itself performs the metadata write to the unchecked location.

So the core issue is not only later credential vending. <br><br>The primary defect
is
that Polaris skips its intended location checks before performing a
security-
sensitive metadata write when only `write.metadata.path` changes.
<br><br>
When `polaris.config.allow.unstructured.table.location=false`, current code
review suggests the later `updateTableLike(...)` validation usually rejects
out-of-tree metadata locations before the unsafe path is persisted. That may
reduce the persisted / credential-vending variant, but it does not prevent
the
underlying defect: Polaris still skips the intended pre-write location check
when only `write.metadata.path` changes.</span><br>

### References
* https://lists.apache.org/thread/wxd2wj3p0smvrk84msv317wg5tp3jtw9


## could broaden vended GCS credentials through unescaped identifier content in access-boundary CEL conditions ## { #CVE-2026-42811 }

CVE-2026-42811 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42811) [\[CVE json\]](./CVE-2026-42811.cve.json) [\[OSV json\]](./CVE-2026-42811.osv.json)



_Last updated: 2026-05-04T16:26:53.369Z_

### Affected

* Apache Polaris before 1.4.1


### Description

<span style="background-color: rgb(255, 255, 255);">In plain terms, Apache Polaris is supposed to issue short-lived GCS credentials
that
only work for one table's files, but a crafted namespace or table name can
cause those credentials to work across the configured bucket instead.
<br><br>Apache Polaris builds Google Cloud Storage downscoped credentials by creating a
Credential Access Boundary (CAB) with CEL conditions that are intended to
restrict access to the requested table's storage path.
<br><br>
The relevant CEL string is built from the bucket name and the table path.
That
table path is derived from namespace and table identifiers. In current code,
that path appears to be inserted into the CEL expression without escaping.
<br><br>
As a result, a namespace or table identifier containing a single quote and
other URI-safe CEL fragments can break out of the intended quoted string and
change the meaning of the CEL condition.
<br><br>
In private testing against Polaris 1.4.0 on real Google Cloud Storage, it was confirmed that Polaris accepted a crafted identifier and returned delegated
GCS
credentials whose CEL path restriction had effectively collapsed.
<br>
Those delegated credentials could then:
<br>
- list another table's object prefix;
<br>- read another table's metadata control file (Iceberg metadata JSON);
<br>- create and delete an object under another table's object prefix;
<br>- and also list, read, create, and delete objects under an unrelated
external
prefix in the same bucket that was not part of any table path.
<br><br>
That last point is important. The issue is not limited to "another table".
In
the confirmed setup, once Apache Polaris returned credentials for the crafted
table,
the path restriction inside the configured bucket was effectively gone.

The practical effect is that temporary credentials for one crafted table
can be
broader than the table Polaris was asked to authorize, and can become
effectively bucket-wide within the configured bucket.
<br><br>
<span style="background-color: rgb(255, 255, 255);">The current GCS testing used a Polaris principal with broad catalog
privileges for setup. A separate least-privilege Polaris RBAC variant
has not yet been tested on GCS. However, the storage-credential
broadening behavior itself has been confirmed on GCS.</span></span><br>

### References
* https://lists.apache.org/thread/hovn5hmkj9wj7v9cd8sn67svg03klgvg


## could broaden vended S3 credentials through wildcard-bearing namespace or table names ## { #CVE-2026-42810 }

CVE-2026-42810 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42810) [\[CVE json\]](./CVE-2026-42810.cve.json) [\[OSV json\]](./CVE-2026-42810.osv.json)



_Last updated: 2026-05-04T16:48:47.000Z_

### Affected

* Apache Polaris before 1.4.1


### Description

<span style="background-color: rgb(255, 255, 255);">Apache Polaris accepts literal `*` characters in namespace and table names. When it
later builds temporary S3 access policies for delegated table access, those
same characters appear to be reused unescaped in S3 IAM resource patterns
and
`s3:prefix` conditions.
<br><br>
In S3 IAM policy matching, `*` is treated as a wildcard rather than as
ordinary text. That means temporary credentials issued for one crafted table
can match the storage path of a different table.
<br><br>
In private testing against Polaris 1.4.0 using Polaris' AWS S3 temporary-
credential path on both MinIO and real AWS S3, credentials returned for
crafted tables such as `f*.t1`, `f*.*`, `*.*`, and `foo.*` could reach other
tables' S3 locations.
<br>
The confirmed behavior includes:
<br>
- reading another table's metadata control file ([Iceberg metadata JSON]);
<br>- listing another table's exact S3 table prefix ([table prefix]);
<br>- and, when write delegation was returned for the crafted table, creating
and
deleting an object under another table's exact S3 table prefix.
<br><br>
A control case using ordinary different names did not allow the same
cross-table access.
<br><br>
<span style="background-color: rgb(255, 255, 255);">A least-privilege AWS S3 variant was also confirmed in which the attacker
principal had no Polaris permissions on the victim table and only the
minimal permissions required to create and use a crafted wildcard table
(namespace-scoped `TABLE_CREATE` and `TABLE_WRITE_DATA` on `*`).</span> In that
setup, direct Polaris access to `foo.t1` remained forbidden, but the
attacker
could still create and load `*.*`, receive delegated S3 credentials, and use
those credentials to list, read, create, and delete objects under `foo.t1`.
<br><br>
In Iceberg, the metadata JSON file is a control file: it tells readers which
data files belong to the table, which snapshots exist, and which table
version
to read. So unauthorized access to it is already a meaningful
confidentiality
problem. The confirmed write-capable variant means the issue is not limited
to
disclosure.</span><br>

### References
* https://lists.apache.org/thread/gg3qq9sqg4hdjmprqy46p40xmln61dm9


## staged table creation could vend storage credentials for unvalidated locations ## { #CVE-2026-42809 }

CVE-2026-42809 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42809) [\[CVE json\]](./CVE-2026-42809.cve.json) [\[OSV json\]](./CVE-2026-42809.osv.json)



_Last updated: 2026-05-04T16:36:14.167Z_

### Affected

* Apache Polaris before 1.4.1


### Description

<span style="background-color: rgb(255, 255, 255);">Apache Polaris can issue broad temporary ("vended") storage credentials during
staged
table creation before the effective table location has been validated or
durably reserved. <br>Those temporary credentials are meant to limit the scope
of
accessible table data and metadata, but this scope limitation becomes
attacker-
directed because the attacker can choose a reachable target location.
<br><br>
In the confirmed variant, if the caller supplies a custom `location` during
stage create and requests credential vending, Apache Polaris uses that location to
construct delegated storage credentials immediately. The stage-create path
itself neither runs the normal location validation nor the overlap checks
before those credentials are issued.
<br><br>
Closely related to that, the staged-create flow also accepts
`write.data.path` / `write.metadata.path` in the request properties and
feeds
those location overrides into the same effective table location set used for
credential vending. Those fields are secondary to the main custom-`location`
exploit, but they are still attacker-influenced location inputs that should
be
validated before any credentials are issued.</span><br>

### References
* https://lists.apache.org/thread/8tfsr8y7pgq6rdcvjx95hkcr47td671r
