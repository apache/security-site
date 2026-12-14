---
title: Apache Arrow security advisories
description: Security information for Apache Arrow
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Arrow? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Arrow).

You can read more about the security policy on:

- [Apache Arrow security model](https://arrow.apache.org/docs/dev/format/Security.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Bloom filters written as plaintext when writing encrypted Parquet ## { #CVE-2026-125651 }

CVE-2026-125651 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-125651) [\[CVE json\]](./CVE-2026-125651.cve.json) [\[OSV json\]](./CVE-2026-125651.osv.json)



_Last updated: 2026-11-23T12:11:59.585Z_

### Affected

* Apache Arrow Rust from 60.0.0 through 60.1.0
* Apache Arrow Rust from 59.0.0 through 59.3.2
* Apache Arrow Rust from 58.0.0 through 58.4.1
* Apache Arrow Rust from 55.0.0 through 57.3.2


### Description

<p>Cleartext storage in encrypted parquet file vulnerability in Apache Arrow Rust (`parquet` crate), from version 55.0.0 through to 57.3.2, 58.4.1, 59.3.2 and 60.1.0.</p><p>When writing an encrypted parquet file with a column with bloom filters, the header and bitsets of the bloom filter are written in plaintext in the final parquet.</p><p>Users are recommended to upgrade to versions 57.3.3, 58.4.2, 59.3.3 or 60.2.0 which fix the issue by raising an error when trying to write encrypted parquet files with bloom filters enabled, preventing such files from being written out.</p><p>Existing encrypted parquet files written with bloom filters are still vulnerable, and it is recommended to rewrite those files with bloom filters disabled if possible.</p>

### References
* https://lists.apache.org/thread.html/py6vgdkhdhczznqd2kmdjdf5x6pkwt3c


### Credits
* Yanzhi Xin - autoCAT6 (finder)


## Improper validation of RunEndEncoded arrays allows out of bounds reads ## { #CVE-2026-111959 }

CVE-2026-111959 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111959) [\[CVE json\]](./CVE-2026-111959.cve.json) [\[OSV json\]](./CVE-2026-111959.osv.json)



_Last updated: 2026-11-02T13:34:15.921Z_

### Affected

* Apache Arrow Rust from 60.0.0 before 60.1.0
* Apache Arrow Rust from 59.0.0 through 59.3.1
* Apache Arrow Rust from 58.0.0 through 58.4.0
* Apache Arrow Rust from 33.0.0 through 57.3.1


### Description

<p>Out-of-bounds read vulnerability in Apache Arrow Rust (`arrow` crate), from version 33.0.0 through to versions 57.3.1, 58.4.0, 59.3.1 and 60.0.0.</p><p>Improper validation of RunEndEncoded arrays in the ArrayData interface can allow reading data beyond the bounds of the child values array.</p><p>Users are recommended to upgrade to versions 60.1.0, 59.3.2, 58.4.1, 57.3.2 which fixes the issue.</p>

### References
* https://lists.apache.org/thread.html/hnlrdk4w99b188w1zgjlctpwpg7y55o4


### Credits
* Adam Korczynski of Ada Logics (reporter)
* Anthropic (finder)


## Parquet file-controlled KMS URL is forwarded to pluggable KmsClient that skips host validation ## { #CVE-2026-92287 }

CVE-2026-92287 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-92287) [\[CVE json\]](./CVE-2026-92287.cve.json)

_Last updated: 2026-10-20T08:15:12.414Z_

### Affected

* Apache Arrow C++ from 4.0.0 before 26.0.0
* Apache Arrow C++ at 26.0.0 unaffected
* PyArrow from 8.0.0 before 26.0.0
* PyArrow at 26.0.0 unaffected


### Description

<div>Pass-through of unvalidated KMS URLs to KMS clients in Apache C++ Parquet and PyArrow versions 4.0.0 to 25.0.1.</div><div><br></div><div>This affects users who read Parquet files and configure Parquet decryption properties with a KmsClient implementation.</div><div><br></div><div>On the reader side, the KMS URL can be application-controlled (specified in the&nbsp;KmsConnectionConfig) or file-controlled.
If the user does not leverage application control for this parameter, a file-controlled KMS URL is forwarded to a pluggable KmsClient implementation. 
If the KMS implementation does not perform host validation and makes use of the provided KMS URL, a KMS token can be sent to a malicious host set by an attacker in the file.&nbsp;</div><div><br></div><div>Users are recommended to upgrade to version 26.0.0, which disables this behavior by default and requires that users opt-in to it by enabling the&nbsp;read_kms_url flag in the&nbsp;DecryptionConfiguration. Users of affected versions are recommended to either specify the KMS URL in the&nbsp;KmsConnectionConfig when reading files, or ensure any KmsClient implementations validate received KMS URLs. Users that opt-in to file-controlled KMS URLs in version 26.0.0 and later must ensure KmsClients validate KMS URLs.</div>

### References
* https://github.com/apache/arrow/issues/51349
* https://lists.apache.org/thread/0t6vry0msbk9dpsd0xv395ov5b84hj57


### Credits
* n0mi1k (finder)


## Potential use-after-free when reading IPC file with pre-buffering ## { #CVE-2026-25087 }

CVE-2026-25087 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25087) [\[CVE json\]](./CVE-2026-25087.cve.json)

_Last updated: 2026-02-20T09:56:40.992Z_

### Affected

* Apache Arrow from 15.0.0 through 23.0.0
* Apache Arrow at 23.0.1 unaffected


### Description

<p>Use After Free vulnerability in Apache Arrow C++.</p><p>This issue affects Apache Arrow C++ from 15.0.0 through 23.0.0. It can be triggered when reading an Arrow IPC file (but not an IPC stream) with pre-buffering enabled, if the IPC file contains data with variadic buffers (such as Binary View and String View data). Depending on the number of variadic buffers in a record batch column and on the temporal sequence of multi-threaded IO, a write to a dangling pointer could occur. The value (a `std::shared_ptr&lt;Buffer&gt;` object)&nbsp;that is written to the dangling pointer is not under direct control of the attacker.</p><p>Pre-buffering is disabled by default but can be enabled using a specific C++ API call (`RecordBatchFileReader::PreBufferMetadata`). The functionality is not exposed in language bindings (Python, Ruby, C GLib), so these bindings are not vulnerable.</p><p>The most likely consequence of this issue would be random crashes or memory corruption when reading specific kinds of IPC files. If the application allows ingesting IPC files from untrusted sources, this could plausibly be exploited for denial of service. Inducing more targeted kinds of misbehavior (such as confidential data extraction from the running process) depends on memory allocation and multi-threaded IO temporal patterns that are unlikely to be easily controlled by an attacker.</p><p>Advice for users of Arrow C++:</p><p>1. check whether you enable pre-buffering on the IPC file reader (using&nbsp;`RecordBatchFileReader::PreBufferMetadata`)</p><p>2. if so, either disable pre-buffering (which may have adverse performance consequences), or switch to Arrow 23.0.1 which is not vulnerable</p><p><br></p>

### References
* https://github.com/apache/arrow/pull/48925
* https://lists.apache.org/thread/mpm4ld1qony30tchfpjtk5b11tcyvmwh


### Credits
* Emi Galle (reporter)


## Arbitrary code execution when loading a malicious data file ## { #CVE-2024-52338 }

CVE-2024-52338 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-52338) [\[CVE json\]](./CVE-2024-52338.cve.json) [\[OSV json\]](./CVE-2024-52338.osv.json)



_Last updated: 2024-11-28T16:31:53.209Z_

### Affected

* Apache Arrow R package from 4.0.0 through 16.1.0


### Description

<p>Deserialization of untrusted data in IPC and Parquet readers in the Apache Arrow R package versions&nbsp;4.0.0 through 16.1.0 allows arbitrary code execution. An application is vulnerable if it 
reads Arrow IPC, Feather or Parquet data from untrusted sources (for 
example, user-supplied input files). This vulnerability only affects the arrow R package, not other Apache Arrow 
implementations or bindings unless those bindings are specifically used via the R package (for example, an R application that embeds a Python interpreter and uses PyArrow to read files from untrusted sources is still vulnerable if the arrow R package is an affected version). It is recommended that users of the arrow R package upgrade to 17.0.0 or later. Similarly, it
 is recommended that downstream libraries upgrade their dependency 
requirements to arrow 17.0.0 or later. If using an affected
version of the package, untrusted data can read into a Table and its internal to_data_frame() method can be used as a workaround (e.g., read_parquet(..., as_data_frame = FALSE)$to_data_frame()).<br></p><p>This issue affects the Apache Arrow R package: from 4.0.0 through 16.1.0.<br></p><p>Users are recommended to upgrade to version 17.0.0, which fixes the issue.</p>

### References
* https://github.com/apache/arrow/commit/801de2fbcf5bcbce0c019ed4b35ff3fc863b141b
* https://lists.apache.org/thread/0rcbvj1gdp15lvm23zm601tjpq0k25vt


## AWS WebIdentityToken exposure in log files ## { #CVE-2024-41178 }

CVE-2024-41178 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-41178) [\[CVE json\]](./CVE-2024-41178.cve.json) [\[OSV json\]](./CVE-2024-41178.osv.json)



_Last updated: 2024-07-23T17:07:57.878Z_

### Affected

* Apache Arrow Rust Object Store from 0.5.0 through 0.10.1


### Description

Exposure of temporary credentials in logs&nbsp;in Apache Arrow Rust Object Store (`object_store` crate), version 0.10.1 and earlier on all platforms using AWS WebIdentityTokens.&nbsp;<br><br>On certain error conditions, the logs may contain the OIDC token passed to <a target="_blank" rel="nofollow" href="https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html">AssumeRoleWithWebIdentity</a>. This allows someone with access to the logs to impersonate that identity, including performing their own calls to AssumeRoleWithWebIdentity, until the OIDC token expires. Typically OIDC tokens are valid for up to an hour, although this will vary depending on the issuer.<br><br>Users are recommended to use a different AWS authentication mechanism, disable logging or upgrade to version 0.10.2, which fixes this issue.<br><br>Details:<br><span style="background-color: var(--wht);"><br>When using AWS WebIdentityTokens with the object_store crate, in the event of a failure and automatic retry, </span><span style="background-color: var(--wht);">the underlying reqwest error, including the full URL with the credentials, potentially in the parameters, is written to the logs.&nbsp;<br></span><br>Thanks to <span style="background-color: rgb(255, 255, 255);">Paul&nbsp;</span>Hatcherian for reporting this vulnerability

### References
* https://lists.apache.org/thread/3t0povdppnt2czv6crlsqhvyko93kcrg


### Credits
* Paul Hatcherian (finder)


## Arbitrary code execution when loading a malicious data file ## { #CVE-2023-47248 }

CVE-2023-47248 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-47248) [\[CVE json\]](./CVE-2023-47248.cve.json) [\[OSV json\]](./CVE-2023-47248.osv.json)



_Last updated: 2023-11-10T14:10:15.590Z_

### Affected

* PyArrow from 0.14.0 through 14.0.0
* PyArrow from 0.14.0 through 14.0.0


### Description

<div>Deserialization of untrusted data in IPC and Parquet readers in PyArrow versions 0.14.0 to 14.0.0 allows arbitrary code execution. An application is vulnerable if it reads Arrow IPC, Feather or Parquet data from untrusted sources (for example user-supplied input files).</div><div><br></div><div>This vulnerability only affects PyArrow, not other Apache Arrow implementations or bindings.<br></div><div><br></div><div>It is recommended that users of PyArrow upgrade to 14.0.1. Similarly, it is recommended that downstream libraries upgrade their dependency requirements to PyArrow 14.0.1 or later. PyPI packages are already available, and we hope that conda-forge packages will be available soon.<br></div><div><br></div><div>If it is not possible to upgrade, we provide a separate package `pyarrow-hotfix` that disables the vulnerability on older PyArrow versions. See <a target="_blank" rel="nofollow" href="https://pypi.org/project/pyarrow-hotfix/">https://pypi.org/project/pyarrow-hotfix/</a> for instructions.<br></div><div><br></div>

### References
* https://lists.apache.org/thread/yhy7tdfjf9hrl9vfrtzo8p2cyjq87v7n
* https://github.com/apache/arrow/commit/f14170976372436ec1d03a724d8d3f3925484ecf
* https://pypi.org/project/pyarrow-hotfix/


### Credits
* Li Jiakun - laoquanshi (finder)
