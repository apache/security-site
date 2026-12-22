---
title: Apache Texera (Incubating) security advisories
description: Security information for Apache Texera (Incubating)
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Texera (Incubating)? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Texera%20%28Incubating%29).

You can read more about the security policy on:

- [Apache Texera (Incubating) security model](https://github.com/apache/texera/blob/main/SECURITY.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Missing authentication on the Python virtual environment endpoints in non-Kubernetes deployments ## { #CVE-2026-112788 }

CVE-2026-112788 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-112788) [\[CVE json\]](./CVE-2026-112788.cve.json) [\[OSV json\]](./CVE-2026-112788.osv.json)



_Last updated: 2026-11-24T10:43:18.164Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

<p>Missing Authentication for Critical Function in Apache Texera (incubating).</p><p>The Python virtual environment (PVE) management endpoints of a computing unit are not authenticated by the application itself. In the local JVM and single-node Docker Compose deployments, which place no authenticating gateway in front of the services, these endpoints are reachable without credentials. The Kubernetes deployment gates them at the gateway, so only the Kubernetes deployment provides the full security model described in SECURITY.md.</p><p>This issue affects Apache Texera (incubating): from 1.1.0 through 1.2.0.</p><p>Users are recommended to use the Kubernetes deployment, which enforces the full security model, and to upgrade to 1.3.0-incubating, which documents that the local JVM and single-node Docker Compose deployments do not provide the full security model and should only be used by trusted users.</p>

### References
* https://lists.apache.org/thread/txzwrypygzpk004m90mg83lonbq3mgvb


### Credits
* Aleksandar Djordjevic (finder)


## Users can export results from workflows for which they do not otherwise have permissions for ## { #CVE-2026-108765 }

CVE-2026-108765 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-108765) [\[CVE json\]](./CVE-2026-108765.cve.json) [\[OSV json\]](./CVE-2026-108765.osv.json)



_Last updated: 2026-11-24T10:58:09.148Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

Missing authorization in the workflow export service of Apache<br><div>
Texera allows a logged-in user to potentially read the result</div><div>of a workflow for which they do not otherwise have permission for</div>
<br>
This issue affects Apache Texera: from 1.1.0-incubating<br>
before 1.3.0-incubating.<br>
<br>
Users are recommended to upgrade to version 1.3.0-incubating, which<br>
fixes the issue

### References
* https://lists.apache.org/thread/hmwjxfgp7l91dzhq40q5bstm39xc9djy


### Credits
* n0mi1k (finder)


## Missing authorization when the workflow compiling service resolves operator file paths ## { #CVE-2026-108368 }

CVE-2026-108368 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-108368) [\[CVE json\]](./CVE-2026-108368.cve.json) [\[OSV json\]](./CVE-2026-108368.osv.json)



_Last updated: 2026-11-24T10:55:49.964Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

Missing authorization in the workflow compiling service of Apache<br>
Texera allows a logged-in user to read the column names<br>
of datasets they have not been given access to, and the header line of<br>
files on the host that runs the service.<br>
<br>
This issue affects Apache Texera: from 1.1.0-incubating<br>
before 1.3.0-incubating.<br>
<br>
Users are recommended to upgrade to version 1.3.0-incubating, which<br>
fixes the issue

### References
* https://lists.apache.org/thread/tgssw7nfhg0qxc81x48b5dmn9gtng9dc


### Credits
* n0mi1k (finder)


## Missing authorization when adding public projects ## { #CVE-2026-96354 }

CVE-2026-96354 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96354) [\[CVE json\]](./CVE-2026-96354.cve.json) [\[OSV json\]](./CVE-2026-96354.osv.json)



_Last updated: 2026-11-24T10:55:18.551Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

<p>Missing Authorization vulnerability in the public project REST API of Apache Texera (incubating).</p><p>The public project API did not check that a project had been made public before granting the caller read access to it. Any authenticated user with an approved account (the REGULAR or ADMIN role; new accounts need administrator approval by default) could give themselves lasting read access to other users' private projects and to the private workflows in them, including their version and execution history. Only deployments in which users have created projects are affected; the project feature is hidden in the web UI by default.</p><p>This issue affects Apache Texera: from 1.1.0-incubating before 1.3.0-incubating.</p><p>Users are recommended to upgrade to version 1.3.0-incubating, which fixes the issue by removing the deprecated project feature and its data.</p><p>If you cannot upgrade immediately, configure the reverse proxy in front of Texera to reject every request whose path starts with /api/project, /api/public/project or /api/access/project, and every request whose path contains ';', which the Texera server ignores when routing. Respond with 403 or 404, not 401: from 1.2.0-incubating the web UI treats a 401 as an expired session, and the workflow pages request the project list when they load. Unless an administrator has enabled the project feature, this does not affect other functionality; those project-list requests are simply rejected. Make sure the Texera server is reachable only through that proxy.</p><p>Blocking and upgrading do not undo access obtained earlier. Before upgrading, review the project_user_access table, which remains empty unless someone has used the feature: treat any READ grant on a project that is not listed in public_project, and that the project's owner did not give, as suspect. The upgrade deletes this table. Removing a grant does not remove copies the user may already have made of the workflows.</p>

### References
* https://lists.apache.org/thread/6gsszn0owvz71gnxzjm8cgbw7fw36g7h


### Credits
* n0mi1k (finder)


## Missing authorization in the project API ## { #CVE-2026-96353 }

CVE-2026-96353 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96353) [\[CVE json\]](./CVE-2026-96353.cve.json) [\[OSV json\]](./CVE-2026-96353.osv.json)



_Last updated: 2026-11-24T10:53:48.901Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

<p>Missing Authorization vulnerability in the project REST API of Apache Texera (incubating).</p><p>The project API did not check that the caller owns, or has been granted access to, the project being accessed. Any authenticated user with an approved account (the REGULAR or ADMIN role; new accounts need administrator approval by default) could view, modify or delete other users' projects, change which workflows those projects contain, and see the e-mail addresses of a project's owner and collaborators. The project feature is hidden in the web UI by default, but the API was reachable regardless of that setting.</p><p>This issue affects Apache Texera: from 1.1.0-incubating before 1.3.0-incubating.</p><p>Users are recommended to upgrade to version 1.3.0-incubating, which fixes the issue by removing the deprecated project feature and its data.</p><p>If you cannot upgrade immediately, configure the reverse proxy in front of Texera to reject every request whose path starts with /api/project, /api/public/project or /api/access/project, and every request whose path contains ';', which the Texera server ignores when routing. Respond with 403 or 404, not 401: from 1.2.0-incubating the web UI treats a 401 as an expired session, and the workflow pages request the project list when they load. Unless an administrator has enabled the project feature, this does not affect other functionality; those project-list requests are simply rejected. Make sure the Texera server is reachable only through that proxy.</p><p>Blocking and upgrading do not undo access obtained earlier. Before upgrading, review the project, project_user_access and workflow_of_project tables, which remain empty unless someone has used the feature, and remove rows you do not expect; the upgrade deletes these tables. Do not copy project grants into workflow_user_access without checking each one.</p>

### References
* https://lists.apache.org/thread/xgz6vj1yxg24h15qpxpw2w9ywlxhhqw7


### Credits
* n0mi1k (finder)


## Missing authorization on the computing unit workflow websocket ## { #CVE-2026-96298 }

CVE-2026-96298 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96298) [\[CVE json\]](./CVE-2026-96298.cve.json) [\[OSV json\]](./CVE-2026-96298.osv.json)



_Last updated: 2026-11-24T10:52:56.195Z_

### Affected

* Apache Texera from 1.1.0 through 1.2.0


### Description

<p>Missing Authorization vulnerability in the computing unit workflow websocket of Apache Texera (incubating) allows an authenticated user to view workflow results, control workflow executions, and run code in a computing unit they have not been granted. In local JVM and single-node Docker Compose deployments this is possible directly; in Kubernetes deployments it is possible from code running inside another computing unit in the cluster.</p><p>This issue affects Apache Texera : from 1.1.0 through 1.2.0.</p><p>Users are recommended to upgrade to version 1.3.0, which fixes the issue. Local JVM and Docker Compose deployments do not provide the full security model and should only be used by trusted users.</p>

### References
* https://lists.apache.org/thread/d45hrydn9dpqvdnjpnkx9t6q8fcyzl7y


### Credits
* n0mi1k (finder)


## The DELETE /api/quota/deleteCollection/{eid} endpoint does not require authentication, allowing an unauthenticated user to delete workflow execution records. ## { #CVE-2026-96296 }

CVE-2026-96296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96296) [\[CVE json\]](./CVE-2026-96296.cve.json) [\[OSV json\]](./CVE-2026-96296.osv.json)



_Last updated: 2026-11-24T10:52:25.553Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

<p>An API which can allow a user to delete any workflow execution results is missing authentication. This means that any workflow result could be deleted by someone able to reach the Texera instance.</p><p>This issue affects Apache Texera: from 1.1.0-incubating before 1.3.0-incubating.</p><p>Users are recommended to upgrade to version 1.3.0-incubating, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/2fdvr0rt9s8md9ogfo6scpypvozd3j7m


### Credits
* n0mi1k (finder)


## Authenticated users can always see and modify other's workflow execution results ## { #CVE-2026-96295 }

CVE-2026-96295 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96295) [\[CVE json\]](./CVE-2026-96295.cve.json) [\[OSV json\]](./CVE-2026-96295.osv.json)



_Last updated: 2026-11-20T10:51:01.568Z_

### Affected

* Apache Texera from 1.1.0-incubating before 1.3.0-incubating


### Description

<p>Authenticated users can bypass normal controls on the reading and writing of workflow execution results. This allows any authenticated user to read or modify any other user's workflow execution results.</p><p>This issue affects Apache Texera (incubating): from 1.1.0-incubating before 1.3.0-incubating.</p><p>Users are recommended to upgrade to version 1.3.0-incubating, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/xw55mvsfcv3md2f7fjy2b2dyx2ypkv7r


### Credits
* n0mi1k (finder)
