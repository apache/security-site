---
title: Apache Traffic Server security advisories
description: Security information for Apache Traffic Server
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Traffic Server? Send your report to the [Apache Traffic Server Security Team](mailto:security@trafficserver.apache.org?subject=Traffic%20Server).

You can read more about the security policy on:

- [Apache Traffic Server security model](https://github.com/apache/trafficserver/security/policy)
- [Apache Traffic Server Ingress Controller security model](https://github.com/apache/trafficserver-ingress-controller/security/policy)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security pages linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## ESI includes can be routed to unix-domain-socket origins through recv-port remap rules ## { #CVE-2026-150583 }

CVE-2026-150583 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150583) [\[CVE json\]](./CVE-2026-150583.cve.json) [\[OSV json\]](./CVE-2026-150583.osv.json)



_Last updated: 2026-12-17T12:30:01.337Z_

### Affected

* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's ESI plugin can route an ordinary http include to a unix-domain-socket origin that a map_with_recv_port http+unix rule reserves for requests arriving on a unix-socket listener.</p><p>This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)


## ip_allow method ACLs can be bypassed with case variants, nonstandard methods and non-method tokens ## { #CVE-2026-150582 }

CVE-2026-150582 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150582) [\[CVE json\]](./CVE-2026-150582.cve.json) [\[OSV json\]](./CVE-2026-150582.osv.json)



_Last updated: 2026-12-17T12:23:36.491Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's ip_allow method ACLs can be bypassed: denied methods sent in lower or mixed case, nonstandard methods under deny-only or deny-all rules, and well-known non-method tokens sent as the method can reach the origin despite the configured deny or allow list.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)
* Vulness Security Team (reporter)


## Cripts header erase during iteration skips the next header, letting header filters fail open ## { #CVE-2026-150581 }

CVE-2026-150581 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150581) [\[CVE json\]](./CVE-2026-150581.cve.json) [\[OSV json\]](./CVE-2026-150581.osv.json)



_Last updated: 2026-12-17T12:29:52.311Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's Cripts header iterator skips the header after one that is erased during iteration, so a cript that strips a class of headers lets the second of two adjacent matching headers through.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Masaori Koshiba (reporter)
* Leif Hedstrom (reporter)


## An empty certificate compression setting leaves OpenSSL certificate compression enabled ## { #CVE-2026-150580 }

CVE-2026-150580 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150580) [\[CVE json\]](./CVE-2026-150580.cve.json) [\[OSV json\]](./CVE-2026-150580.osv.json)



_Last updated: 2026-12-17T12:30:09.669Z_

### Affected

* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server built against OpenSSL 3.2 or later negotiates TLS certificate compression with origins and mTLS clients even when the certificate compression algorithm settings are empty, which the documentation describes as disabled.</p><p>This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Bryan Call (reporter)


## Redirect address classification treats some local and internal addresses as routable ## { #CVE-2026-150579 }

CVE-2026-150579 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150579) [\[CVE json\]](./CVE-2026-150579.cve.json) [\[OSV json\]](./CVE-2026-150579.osv.json)



_Last updated: 2026-12-17T12:29:44.164Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's default redirect.actions policy treats some addresses that reach the local host or internal networks as routable, including 0.0.0.0/8 and IPv4-mapped IPv6 addresses such as ::ffff:127.0.0.1, so redirect following can reach internal services.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)


## regex_remap lets a client-controlled capture change the origin host through URL userinfo ## { #CVE-2026-150578 }

CVE-2026-150578 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150578) [\[CVE json\]](./CVE-2026-150578.cve.json) [\[OSV json\]](./CVE-2026-150578.osv.json)



_Last updated: 2026-12-17T12:29:36.316Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's regex_remap plugin lets a client redirect a request to an arbitrary host when a substitution places a capture directly after the origin host or port.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)
* Yashashree Gund (reporter)


## Duplicated Transfer-Encoding: chunked header lines enable request smuggling ## { #CVE-2026-150577 }

CVE-2026-150577 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150577) [\[CVE json\]](./CVE-2026-150577.cve.json) [\[OSV json\]](./CVE-2026-150577.osv.json)



_Last updated: 2026-12-17T12:23:26.489Z_

### Affected

* Apache Traffic Server from 9.2.15 through 9.2.16
* Apache Traffic Server from 10.1.4 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server treats a request with two Transfer-Encoding: chunked field lines as bodyless, so the body is parsed as further requests on the same connection.</p><p>This issue affects Apache Traffic Server: from 9.2.15 through 9.2.16, from 10.1.4 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Masaori Koshiba (reporter)


## A paused TLS certificate hook makes client certificate verification use the global CA instead of the per-SNI CA ## { #CVE-2026-150551 }

CVE-2026-150551 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150551) [\[CVE json\]](./CVE-2026-150551.cve.json) [\[OSV json\]](./CVE-2026-150551.osv.json)



_Last updated: 2026-12-17T12:29:28.582Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server verifies a client certificate against the global CA store instead of the per-SNI verify_client_ca_certs store when a plugin pauses the TLS certificate hook and the SNI uses a named ssl_multicert entry.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Mo Chen (reporter)


## rate_limit IP reputation tables grow without bound when size is not set ## { #CVE-2026-150550 }

CVE-2026-150550 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150550) [\[CVE json\]](./CVE-2026-150550.cve.json) [\[OSV json\]](./CVE-2026-150550.osv.json)



_Last updated: 2026-12-17T12:29:20.076Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental rate_limit plugin lets remote clients grow memory without bound when an ip-rep section omits size.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Bryan Call (reporter)


## stale_response decodes a client header into a 4-byte stack variable with no bound ## { #CVE-2026-150549 }

CVE-2026-150549 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150549) [\[CVE json\]](./CVE-2026-150549.cve.json) [\[OSV json\]](./CVE-2026-150549.osv.json)



_Last updated: 2026-12-17T12:29:07.666Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental stale_response plugin lets an unauthenticated client overflow a stack buffer in the proxy with a long X-CCExtensions-Intercept request header.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Alex Williams (Pellera Technologies) (reporter)
* VulnCheck (coordinator)
* The ASF (reporter)


## ja4_fingerprint reads past the ClientHello ALPN extension using an attacker-supplied length ## { #CVE-2026-150548 }

CVE-2026-150548 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150548) [\[CVE json\]](./CVE-2026-150548.cve.json) [\[OSV json\]](./CVE-2026-150548.osv.json)



_Last updated: 2026-12-17T12:28:59.357Z_

### Affected

* Apache Traffic Server from 10.1.0 through 10.1.5
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's experimental ja4_fingerprint plugin reads up to about 255 bytes past a TLS ClientHello buffer during the handshake, before any authentication.</p><p>This issue affects Apache Traffic Server: from 10.1.0 through 10.1.5, 10.2.0.</p><p>Users are recommended to upgrade to version 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* The ASF (reporter)


## mp4 plugin overflows or over-reads a stack buffer when rewriting a long query ## { #CVE-2026-150547 }

CVE-2026-150547 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150547) [\[CVE json\]](./CVE-2026-150547.cve.json) [\[OSV json\]](./CVE-2026-150547.osv.json)



_Last updated: 2026-12-17T12:28:49.936Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental mp4 plugin overflows a stack buffer on 9.x, and reads past it into the rewritten request URL on 10.x, when a client sends a query string longer than about 1 KB.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)


## ESI HTTP_HEADER variables expose client request headers to ESI markup ## { #CVE-2026-150546 }

CVE-2026-150546 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150546) [\[CVE json\]](./CVE-2026-150546.cve.json) [\[OSV json\]](./CVE-2026-150546.osv.json)



_Last updated: 2026-12-17T12:28:41.611Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's ESI plugin lets ESI markup read a client's non-Cookie request headers through HTTP_HEADER variables and send them to another host in an include URL.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)


## HTTP/2 skips the connection flow-control check while shrinking its receive window ## { #CVE-2026-150545 }

CVE-2026-150545 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150545) [\[CVE json\]](./CVE-2026-150545.cve.json) [\[OSV json\]](./CVE-2026-150545.osv.json)



_Last updated: 2026-12-17T12:28:33.019Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server lets an HTTP/2 client send DATA beyond the advertised connection window when proxy.config.http2.initial_window_size_in is set below 65,535.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)


## Outbound PROXY protocol uses a freed client transaction after the client aborts ## { #CVE-2026-150544 }

CVE-2026-150544 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150544) [\[CVE json\]](./CVE-2026-150544.cve.json) [\[OSV json\]](./CVE-2026-150544.osv.json)



_Last updated: 2026-12-17T12:28:26.367Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server can use freed memory when a client aborts a request whose origin connection is being opened with outbound PROXY protocol enabled.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)


## Remap ACLs fail open when the PLUGIN subject has no verified client address ## { #CVE-2026-150543 }

CVE-2026-150543 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150543) [\[CVE json\]](./CVE-2026-150543.cve.json) [\[OSV json\]](./CVE-2026-150543.osv.json)



_Last updated: 2026-12-17T12:23:17.007Z_

### Affected

* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server skips IP-based remap ACL rules, allowing access to protected resources, when proxy.config.acl.subjects selects PLUGIN and no plugin has set a verified client address.</p><p>This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)
* Abraxas Labs (reporter)
* The ASF (reporter)


## Per-transaction outbound address overrides carry over to later requests on a keep-alive session ## { #CVE-2026-150542 }

CVE-2026-150542 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150542) [\[CVE json\]](./CVE-2026-150542.cve.json) [\[OSV json\]](./CVE-2026-150542.osv.json)



_Last updated: 2026-12-17T12:28:19.423Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can apply an outbound address or port that a plugin set for one request to later requests on the same HTTP/1 keep-alive client connection.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)


## cache_range_requests aborts the proxy on a malformed X-Crr-Ident header ## { #CVE-2026-150541 }

CVE-2026-150541 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150541) [\[CVE json\]](./CVE-2026-150541.cve.json) [\[OSV json\]](./CVE-2026-150541.osv.json)



_Last updated: 2026-12-17T12:28:12.424Z_

### Affected

* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's cache_range_requests plugin lets a remote client crash the proxy with a malformed X-Crr-Ident request header.</p><p>This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)
* Irregular (GitHub: @Tomer-PL) (reporter)
* Vulness Security Team (reporter)


## redirect_use_orig_cache_key crashes the proxy on a followed redirect of a POST ## { #CVE-2026-150540 }

CVE-2026-150540 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150540) [\[CVE json\]](./CVE-2026-150540.cve.json) [\[OSV json\]](./CVE-2026-150540.osv.json)



_Last updated: 2026-12-17T12:27:56.086Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server can crash when it follows an origin redirect for a POST request with proxy.config.http.redirect_use_orig_cache_key enabled.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)


## Server session migration can dereference a cleared EventIO event loop ## { #CVE-2026-150539 }

CVE-2026-150539 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150539) [\[CVE json\]](./CVE-2026-150539.cve.json) [\[OSV json\]](./CVE-2026-150539.osv.json)



_Last updated: 2026-12-17T12:27:40.920Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server can crash when a pooled server session migrates between threads, because EventIO dereferences an event loop that has already been cleared.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)


## admin_lookup_records runs an unbounded caller-supplied regex against every record name ## { #CVE-2026-150538 }

CVE-2026-150538 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150538) [\[CVE json\]](./CVE-2026-150538.cve.json) [\[OSV json\]](./CVE-2026-150538.osv.json)



_Last updated: 2026-12-17T12:27:31.611Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server lets a local client of the JSON-RPC socket stall the single-threaded RPC server with a crafted regular expression in an admin_lookup_records request.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* The ASF (reporter)


## Outbound TLS verification falls back to the Common Name when a non-matching DNS SAN is present ## { #CVE-2026-150537 }

CVE-2026-150537 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150537) [\[CVE json\]](./CVE-2026-150537.cve.json) [\[OSV json\]](./CVE-2026-150537.osv.json)



_Last updated: 2026-12-17T12:27:13.581Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server accepts an origin certificate whose DNS subjectAltName does not match the origin name if its Common Name matches.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Brian Lee (Georgia Tech SSLab) (reporter)
* Youngjoon Kim (reporter)


## Header names that collide with a well-known header's hash are treated as that header, enabling request smuggling ## { #CVE-2026-150536 }

CVE-2026-150536 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150536) [\[CVE json\]](./CVE-2026-150536.cve.json) [\[OSV json\]](./CVE-2026-150536.osv.json)



_Last updated: 2026-12-17T12:23:07.466Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server treats a header name that collides with a well-known header's FNV-1a hash and length as that header, allowing request smuggling.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* Alex Williams (Pellera Technologies) (reporter)
* VulnCheck (coordinator)
* The ASF (reporter)
* Irregular (GitHub: @Tomer-PL) (reporter)
* Gabriele Bressan (reporter)
* An anonymous researcher (reporter)


## uri_signing selects the verification key from the unverified JWT issuer and does not pin the algorithm ## { #CVE-2026-150535 }

CVE-2026-150535 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150535) [\[CVE json\]](./CVE-2026-150535.cve.json) [\[OSV json\]](./CVE-2026-150535.osv.json)



_Last updated: 2026-12-17T12:27:06.854Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's uri_signing plugin chooses the token verification key from the unverified issuer claim, which lets a holder of one configured issuer's key forge tokens for another.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)


## stek_share plugin copies a peer-supplied length into a fixed 48-byte key buffer ## { #CVE-2026-150534 }

CVE-2026-150534 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150534) [\[CVE json\]](./CVE-2026-150534.cve.json) [\[OSV json\]](./CVE-2026-150534.osv.json)



_Last updated: 2026-12-17T12:20:00.916Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental stek_share plugin can overflow memory when an authenticated Raft peer sends a log entry or snapshot with an oversized length prefix.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* The ASF (reporter)


## txn_box query-filter dereferences a null case when no comparison matches a query pair ## { #CVE-2026-150533 }

CVE-2026-150533 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150533) [\[CVE json\]](./CVE-2026-150533.cve.json) [\[OSV json\]](./CVE-2026-150533.osv.json)



_Last updated: 2026-12-17T12:26:45.445Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental txn_box plugin crashes on a request whose query string has a pair that no query-filter case matches.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)


## prefetch plugin CMCD nor handling allows an unbounded stack write ## { #CVE-2026-150532 }

CVE-2026-150532 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150532) [\[CVE json\]](./CVE-2026-150532.cve.json) [\[OSV json\]](./CVE-2026-150532.osv.json)



_Last updated: 2026-12-17T12:26:38.825Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's prefetch plugin, with --cmcd-nor enabled, writes past a stack buffer when a client sends a CMCD nor value of a single quote.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* Alex Williams (Pellera Technologies) (reporter)
* VulnCheck (coordinator)
* The ASF (reporter)


## OCSP stapling writes the responder reply into a fixed stack buffer before checking its size ## { #CVE-2026-150531 }

CVE-2026-150531 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150531) [\[CVE json\]](./CVE-2026-150531.cve.json) [\[OSV json\]](./CVE-2026-150531.osv.json)



_Last updated: 2026-12-17T12:26:31.384Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server can overflow a stack buffer when caching an oversized OCSP response with OCSP stapling enabled.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* SecBuddyF (with Hy4 @HY-CyberTeam) of Tencent (@KeenSecurityLab) (reporter)
* The ASF (reporter)
* Vulness Security Team (reporter)


## Access log field for the client TLS SNI allows CR/LF log injection ## { #CVE-2026-150530 }

CVE-2026-150530 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150530) [\[CVE json\]](./CVE-2026-150530.cve.json) [\[OSV json\]](./CVE-2026-150530.osv.json)



_Last updated: 2026-12-17T12:26:09.032Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server writes the client TLS SNI to the access log without escaping, which allows forged or split log records.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Masakazu Kitajo (reporter)


## Cripts path segment edit underflows the stored path size and aborts traffic_server ## { #CVE-2026-150529 }

CVE-2026-150529 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150529) [\[CVE json\]](./CVE-2026-150529.cve.json) [\[OSV json\]](./CVE-2026-150529.osv.json)



_Last updated: 2026-12-17T12:25:26.433Z_

### Affected

* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's Cripts framework aborts traffic_server when a cript edits a path segment after reading the path, because the stored path size wraps.</p><p>This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Masaori Koshiba (reporter)
* Leif Hedstrom (reporter)


## Cripts framework crashes traffic_server on a stale remap pointer, an out-of-range path write and a header assignment ## { #CVE-2026-150528 }

CVE-2026-150528 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150528) [\[CVE json\]](./CVE-2026-150528.cve.json) [\[OSV json\]](./CVE-2026-150528.osv.json)



_Last updated: 2026-12-17T12:25:19.547Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's Cripts framework can crash traffic_server when a cript reads remap objects after remap, writes a path segment past the end, or assigns one header to another.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)
* Masaori Koshiba (reporter)
* Leif Hedstrom (reporter)


## cachekey canonical prefix appends the host unencoded, allowing cache key collisions ## { #CVE-2026-150527 }

CVE-2026-150527 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150527) [\[CVE json\]](./CVE-2026-150527.cve.json) [\[OSV json\]](./CVE-2026-150527.osv.json)



_Last updated: 2026-12-17T12:25:10.785Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's cachekey plugin lets a client cause cache key collisions across hosts and paths by sending a Host header with percent-encoded delimiters when the canonical prefix is in use.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)
* Bryan Call (reporter)


## authproxy plugin forwards client-supplied identity headers to the origin ## { #CVE-2026-150526 }

CVE-2026-150526 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150526) [\[CVE json\]](./CVE-2026-150526.cve.json) [\[OSV json\]](./CVE-2026-150526.osv.json)



_Last updated: 2026-12-17T12:25:00.896Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's authproxy plugin lets an authenticated client forge the identity headers it forwards to the origin.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Abraxas Labs (reporter)
* The ASF (reporter)


## authproxy plugin skips authorization for internal requests ## { #CVE-2026-150525 }

CVE-2026-150525 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150525) [\[CVE json\]](./CVE-2026-150525.cve.json) [\[OSV json\]](./CVE-2026-150525.osv.json)



_Last updated: 2026-12-17T12:24:43.097Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's authproxy plugin serves protected content without authorization when the request is an internal transaction, such as a plugin subrequest.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* The ASF (reporter)


## ESI plugin mishandles packed parse nodes read from the cache ## { #CVE-2026-150524 }

CVE-2026-150524 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150524) [\[CVE json\]](./CVE-2026-150524.cve.json) [\[OSV json\]](./CVE-2026-150524.osv.json)



_Last updated: 2026-12-17T12:24:23.828Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's ESI plugin trusts unchecked length prefixes and performs misaligned stores when it packs and unpacks cached ESI parse nodes, which can cause out-of-bounds reads or crash the process.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)
* The ASF (reporter)
* TainAn Bill (reporter)


## wasm plugin has a use-after-free, a VM locking race and a null dereference ## { #CVE-2026-150523 }

CVE-2026-150523 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150523) [\[CVE json\]](./CVE-2026-150523.cve.json) [\[OSV json\]](./CVE-2026-150523.osv.json)



_Last updated: 2026-12-17T12:23:54.501Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's experimental wasm plugin can free a borrowed server certificate, enter a shared guest VM without its lock from a body transform, and dereference a null SSL handle on plaintext connections.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Apache Community (reporter)


## lua plugin has an out-of-bounds read, a VM locking race and a format-string flaw ## { #CVE-2026-150522 }

CVE-2026-150522 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-150522) [\[CVE json\]](./CVE-2026-150522.cve.json) [\[OSV json\]](./CVE-2026-150522.osv.json)



_Last updated: 2026-12-17T12:23:45.776Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's lua plugin can read past a URL buffer in ts.fetch, resume a coroutine without the Lua VM lock in ts.host_lookup, and pass logged strings as a printf format in ts.log.object_write.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Omkhar Arasaratnam (reporter)
* Apache Community (reporter)


## Nullptr dereference in net_write_io on a POST half-close with chunked response ## { #CVE-2026-112381 }

CVE-2026-112381 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-112381) [\[CVE json\]](./CVE-2026-112381.cve.json) [\[OSV json\]](./CVE-2026-112381.osv.json)



_Last updated: 2026-10-21T19:20:37.134Z_

### Affected

* Apache Traffic Server at 9.2.15
* Apache Traffic Server at 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can crash with a null pointer dereference when a client POST request is torn down via half-close while a chunked origin response is being reparsed from a reentrant write-ready callback, a timing-dependent race introduced by the CVE-2021-32564 flow-control backports.</p><p>This issue affects Apache Traffic Server: 9.2.15, 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Masaori Koshiba (reporter)


## Dropping chunked trailers stalls a passthrough transfer until timeout ## { #CVE-2026-111817 }

CVE-2026-111817 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111817) [\[CVE json\]](./CVE-2026-111817.cve.json) [\[OSV json\]](./CVE-2026-111817.osv.json)



_Last updated: 2026-10-21T19:19:58.726Z_

### Affected

* Apache Traffic Server at 8.1.11
* Apache Traffic Server from 9.2.5 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can stall a chunked transfer that it passes through with its trailers removed (proxy.config.http.drop_chunked_trailers) until the connection times out, because it waits for the trailer bytes it has already dropped. Trailer dropping is on by default in 10.x. In 8.1.11 and 9.2.x it is off by default, and those versions are affected only if it is enabled.</p><p>This issue affects Apache Traffic Server: 8.1.11, from 9.2.5 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 10.1.5 or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Omkhar Arasaratnam (reporter)


## A malformed 302 response bypasses parse-error rejection through the Transfer-Encoding: chunked carve-out ## { #CVE-2026-111816 }

CVE-2026-111816 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111816) [\[CVE json\]](./CVE-2026-111816.cve.json) [\[OSV json\]](./CVE-2026-111816.osv.json)



_Last updated: 2026-10-21T18:26:31.301Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server forwarded a malformed 302 response that should have been rejected as a parse error, because the Transfer-Encoding: chunked carve-out bypassed the rejection path. A response that two peers can read differently is then stored and served, allowing cache poisoning and response-framing desync.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)
* OneZ3r0 (reporter)


## TLS session ticket resumption bypasses per-SNI verify_client STRICT enforcement ## { #CVE-2026-111815 }

CVE-2026-111815 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111815) [\[CVE json\]](./CVE-2026-111815.cve.json) [\[OSV json\]](./CVE-2026-111815.osv.json)



_Last updated: 2026-10-21T19:13:53.970Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can resume a TLS session across SNI virtual hosts without re-verifying a client certificate required by the resumed host's verify_client STRICT policy.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Yonghwa Lee, Xint by Theori (reporter)


## Default server_session_sharing.match omits MASK_CERT, allowing pooled mTLS identity confusion at the origin ## { #CVE-2026-111814 }

CVE-2026-111814 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111814) [\[CVE json\]](./CVE-2026-111814.cve.json) [\[OSV json\]](./CVE-2026-111814.osv.json)



_Last updated: 2026-10-21T19:13:05.635Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's default outbound session-sharing policy can reuse a pooled TLS session authenticated with one client certificate for a transaction configured to present a different one.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Craig Taylor (reporter)


## magick plugin passes client query strings unfiltered to ImageMagick convert in the default configuration ## { #CVE-2026-111813 }

CVE-2026-111813 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111813) [\[CVE json\]](./CVE-2026-111813.cve.json) [\[OSV json\]](./CVE-2026-111813.osv.json)



_Last updated: 2026-10-21T18:20:30.450Z_

### Affected

* Apache Traffic Server from 8.0.1 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's experimental magick plugin lets an unauthenticated client control ImageMagick convert arguments in its default (unsigned) configuration.</p><p>This issue affects Apache Traffic Server: from 8.0.1 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)
* The ASF (reporter)
* Abraxas Labs (reporter)


## origin_server_auth signs client-controlled AWS headers under the proxy's IAM credentials ## { #CVE-2026-111812 }

CVE-2026-111812 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111812) [\[CVE json\]](./CVE-2026-111812.cve.json) [\[OSV json\]](./CVE-2026-111812.osv.json)



_Last updated: 2026-10-21T19:18:17.934Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's origin_server_auth plugin lets a client force signing of attacker-chosen AWS request headers under the proxy's own credentials.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)


## tsmemcache plugin exposes the shared proxy cache over the network with no authentication ## { #CVE-2026-111811 }

CVE-2026-111811 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111811) [\[CVE json\]](./CVE-2026-111811.cve.json) [\[OSV json\]](./CVE-2026-111811.osv.json)



_Last updated: 2026-10-21T19:17:29.523Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's experimental tsmemcache plugin allows unauthenticated network read, write, and deletion of the shared proxy cache.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)


## Unthrottled per-header diagnostic logging enables a log-flood denial of service ## { #CVE-2026-111810 }

CVE-2026-111810 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111810) [\[CVE json\]](./CVE-2026-111810.cve.json) [\[OSV json\]](./CVE-2026-111810.osv.json)



_Last updated: 2026-10-21T19:14:46.629Z_

### Affected

* Apache Traffic Server at 9.2.15
* Apache Traffic Server at 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server 9.2.15, 10.1.4 and 10.2.0 write one unthrottled diagnostic log line for every internal @ header they strip, so a request carrying many such headers makes the proxy write far more log data than the request contains.</p><p>This issue affects Apache Traffic Server: 9.2.15, 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)


## HEAD requests carrying Content-Length or Transfer-Encoding enable request smuggling ## { #CVE-2026-111809 }

CVE-2026-111809 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111809) [\[CVE json\]](./CVE-2026-111809.cve.json) [\[OSV json\]](./CVE-2026-111809.osv.json)



_Last updated: 2026-10-21T19:16:14.315Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server allows request smuggling via HEAD requests that carry Content-Length or Transfer-Encoding.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Apache Community (reporter)


## HTTP/2 DATA frame padding underflow lets a client trigger backend worker-pool exhaustion ## { #CVE-2026-111808 }

CVE-2026-111808 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111808) [\[CVE json\]](./CVE-2026-111808.cve.json) [\[OSV json\]](./CVE-2026-111808.osv.json)



_Last updated: 2026-10-21T19:11:57.822Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can be used to exhaust an HTTP/1.1 origin's worker pool via a malformed padded HTTP/2 DATA frame.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Khalilov Moe (LeetProtect) (reporter)
* The ASF (reporter)


## HTTP/2 Content-Length truncation lets a client trigger backend worker-pool exhaustion ## { #CVE-2026-111805 }

CVE-2026-111805 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111805) [\[CVE json\]](./CVE-2026-111805.cve.json) [\[OSV json\]](./CVE-2026-111805.osv.json)



_Last updated: 2026-10-21T19:10:43.875Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can be used to exhaust an HTTP/1.1 origin's worker pool via a truncated HTTP/2 Content-Length value.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* matrix_cain (YakLang) (reporter)
* Alieldeen Khaled Ali (reporter)
* Jesse Yang (reporter)
* Alex Williams (Pellera Technologies) (reporter)
* VulnCheck (coordinator)
* The ASF (reporter)


## wasm plugin has a use-after-free and forwards unvalidated guest metric IDs ## { #CVE-2026-111804 }

CVE-2026-111804 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111804) [\[CVE json\]](./CVE-2026-111804.cve.json) [\[OSV json\]](./CVE-2026-111804.osv.json)



_Last updated: 2026-10-21T18:21:30.735Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server's experimental wasm plugin has a use-after-free in its transaction-close handler and forwards unvalidated guest-supplied metric IDs to the internal stats API.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 10.1.5 or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Omkhar Arasaratnam (reporter)
* Apache Community (reporter)


## SNI to Host header matching policy is not properly enforced ## { #CVE-2026-102795 }

CVE-2026-102795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-102795) [\[CVE json\]](./CVE-2026-102795.cve.json) [\[OSV json\]](./CVE-2026-102795.osv.json)



_Last updated: 2026-10-02T17:40:45.761Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Improper Access Control vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fixes the issue.</p><p>This CVE supersedes CVE-2026-41920, whose record listed the affected 9.x versions as 9.0.0 through 9.1.14 and the fixed version as 9.1.15. All 9.2.x releases before 9.2.15 are affected.</p>

### References
* https://lists.apache.org/thread.html/qcxzvcbbln68hd0j08pdnjdj4r991nhd
* https://www.cve.org/CVERecord?id=CVE-2026-41920


### Credits
* JD Marsters (Bhut Red) (reporter)
* Apache Community (reporter)


## HTTP/2 multiplexed origin sessions are reused without certificate re-verification ## { #CVE-2026-65325 }

CVE-2026-65325 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65325) [\[CVE json\]](./CVE-2026-65325.cve.json) [\[OSV json\]](./CVE-2026-65325.osv.json)



_Last updated: 2026-07-29T08:23:24.104Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server reuses multiplexed HTTP/2 origin connections without verifying the server certificate covers the new request hostname.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## HTTP/2 and HTTP/3 dechunking removes per-stream buffer cap, allowing memory exhaustion ## { #CVE-2026-65324 }

CVE-2026-65324 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65324) [\[CVE json\]](./CVE-2026-65324.cve.json) [\[OSV json\]](./CVE-2026-65324.osv.json)



_Last updated: 2026-09-29T16:43:31.911Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server drops the per-stream buffer cap when dechunking HTTP/2 or HTTP/3 responses, letting a slow client exhaust server memory.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## HPACK encoder desynchronizes from the decoder after a failed header encode ## { #CVE-2026-65100 }

CVE-2026-65100 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65100) [\[CVE json\]](./CVE-2026-65100.cve.json) [\[OSV json\]](./CVE-2026-65100.osv.json)



_Last updated: 2026-09-29T16:43:09.773Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server updates the HTTP/2 HPACK dynamic table before confirming the header block encoded successfully, so an encode failure leaves the encoder out of sync with the peer decoder and corrupts subsequent header blocks on the connection.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)
* Apache Community (reporter)


## Access log field for the PROXY protocol authority allows CR/LF log injection ## { #CVE-2026-63717 }

CVE-2026-63717 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63717) [\[CVE json\]](./CVE-2026-63717.cve.json) [\[OSV json\]](./CVE-2026-63717.osv.json)



_Last updated: 2026-12-17T12:25:46.453Z_

### Affected

* Apache Traffic Server from 10.1.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server writes the PROXY protocol v2 AUTHORITY TLV to the access log without escaping, which allows forged or split log records.</p><p>This issue affects Apache Traffic Server: from 10.1.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Add Content (reporter)


## Host and address parsing sizes stack buffers from input length and reads past the port text ## { #CVE-2026-63715 }

CVE-2026-63715 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63715) [\[CVE json\]](./CVE-2026-63715.cve.json) [\[OSV json\]](./CVE-2026-63715.osv.json)



_Last updated: 2026-12-17T12:26:23.404Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.16
* Apache Traffic Server from 10.0.0 through 10.1.5
* Apache Traffic Server from 10.2.0 through 10.2.1


### Description

<p>Apache Traffic Server's host and IP address parsing can exhaust a worker thread's stack with an oversized Host when header size limits are raised, and reads past the end of an address string when parsing its port.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.</p><p>Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3


### Credits
* Feng Ning (Innora Security Research) (reporter)
* Apache Community (reporter)
* The ASF (reporter)


## DoS vulnerability in HTTP/2 via stalled flow-control conditions ## { #CVE-2026-59173 }

CVE-2026-59173 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59173) [\[CVE json\]](./CVE-2026-59173.cve.json) [\[OSV json\]](./CVE-2026-59173.osv.json)



_Last updated: 2026-07-18T12:52:08.684Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.13
* Apache Traffic Server from 10.0.0 through 10.1.2


### Description

<p>Uncontrolled Resource Consumption vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.1.13, from 10.0.0 through 10.1.2.</p><p>Users are recommended to upgrade to version 9.1.14 or 10.1.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/lhlbhphmv5dsfgx1fx84mgonzbocpzhd


### Credits
* Okta Red Team (reporter)


## Plugins resetting the redirect counter enable SSRF amplification ## { #CVE-2026-58189 }

CVE-2026-58189 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58189) [\[CVE json\]](./CVE-2026-58189.cve.json) [\[OSV json\]](./CVE-2026-58189.osv.json)



_Last updated: 2026-09-29T16:42:43.453Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server allows redirect-limit bypass when plugins reset the retry counter, enabling SSRF amplification.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Memory-safety and limit-bypass errors across experimental plugins ## { #CVE-2026-58188 }

CVE-2026-58188 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58188) [\[CVE json\]](./CVE-2026-58188.cve.json) [\[OSV json\]](./CVE-2026-58188.osv.json)



_Last updated: 2026-09-29T16:42:22.058Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Several Apache Traffic Server experimental plugins have memory-safety and limit-bypass errors.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Yon Harlicaj (reporter)
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Multiplexer plugin chunk decoder enables a denial of service ## { #CVE-2026-58187 }

CVE-2026-58187 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58187) [\[CVE json\]](./CVE-2026-58187.cve.json) [\[OSV json\]](./CVE-2026-58187.osv.json)



_Last updated: 2026-09-29T16:41:59.659Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server multiplexer plugin overruns its chunk-decode buffer on upstream input, enabling denial of service.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## webp_transform plugin decodes unsafely and mislabels degraded responses ## { #CVE-2026-58186 }

CVE-2026-58186 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58186) [\[CVE json\]](./CVE-2026-58186.cve.json) [\[OSV json\]](./CVE-2026-58186.osv.json)



_Last updated: 2026-09-29T16:41:39.382Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server webp_transform plugin can decode unsafely and serve mislabeled, cacheable responses.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Use-after-free in the intercept plugin ## { #CVE-2026-58185 }

CVE-2026-58185 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58185) [\[CVE json\]](./CVE-2026-58185.cve.json) [\[OSV json\]](./CVE-2026-58185.osv.json)



_Last updated: 2026-09-29T16:41:06.668Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server intercept plugin has a use-after-free.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## header_rewrite plugin cookie handling can corrupt memory ## { #CVE-2026-58184 }

CVE-2026-58184 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58184) [\[CVE json\]](./CVE-2026-58184.cve.json) [\[OSV json\]](./CVE-2026-58184.osv.json)



_Last updated: 2026-09-29T16:40:34.663Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server header_rewrite plugin can crash or corrupt memory during cookie operations and CIDR condition matching.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## prefetch plugin can crash on attacker-influenced input ## { #CVE-2026-58183 }

CVE-2026-58183 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58183) [\[CVE json\]](./CVE-2026-58183.cve.json) [\[OSV json\]](./CVE-2026-58183.osv.json)



_Last updated: 2026-09-29T16:40:09.571Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server prefetch plugin can crash when processing attacker-influenced input.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## ts_lua plugin has initialization and resource-handling errors ## { #CVE-2026-58182 }

CVE-2026-58182 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58182) [\[CVE json\]](./CVE-2026-58182.cve.json) [\[OSV json\]](./CVE-2026-58182.osv.json)



_Last updated: 2026-09-29T16:39:52.643Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server ts_lua plugin mishandles initialization, transform context, and per-instance state.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## uri_signing and url_sig plugins can exhaust the stack or crash ## { #CVE-2026-58181 }

CVE-2026-58181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58181) [\[CVE json\]](./CVE-2026-58181.cve.json) [\[OSV json\]](./CVE-2026-58181.osv.json)



_Last updated: 2026-09-29T16:39:12.964Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server uri_signing and url_sig plugins can exhaust the stack or crash on attacker input.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## txn_box plugin overflows the stack from attacker input ## { #CVE-2026-58180 }

CVE-2026-58180 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58180) [\[CVE json\]](./CVE-2026-58180.cve.json) [\[OSV json\]](./CVE-2026-58180.osv.json)



_Last updated: 2026-09-29T16:37:52.686Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server txn_box plugin overflows the stack from attacker-controlled input.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)


## regex_remap plugin overflows the stack from attacker input ## { #CVE-2026-58179 }

CVE-2026-58179 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58179) [\[CVE json\]](./CVE-2026-58179.cve.json) [\[OSV json\]](./CVE-2026-58179.osv.json)



_Last updated: 2026-09-29T16:36:51.153Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server regex_remap plugin overflows the stack and integers from substitution input.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)


## ESI plugin allows uncontrolled recursion and server-side request forgery ## { #CVE-2026-58178 }

CVE-2026-58178 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58178) [\[CVE json\]](./CVE-2026-58178.cve.json) [\[OSV json\]](./CVE-2026-58178.osv.json)



_Last updated: 2026-09-29T16:36:28.241Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server ESI plugin can recurse without bound and fetch attacker-controlled URLs.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)


## Memory-safety and path-traversal errors in the Cripts framework ## { #CVE-2026-58177 }

CVE-2026-58177 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58177) [\[CVE json\]](./CVE-2026-58177.cve.json) [\[OSV json\]](./CVE-2026-58177.osv.json)



_Last updated: 2026-07-29T08:42:36.014Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server Cripts framework has out-of-bounds writes, path traversal, and use-after-free errors.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## HostDB SRV handling leaks memory ## { #CVE-2026-58175 }

CVE-2026-58175 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58175) [\[CVE json\]](./CVE-2026-58175.cve.json) [\[OSV json\]](./CVE-2026-58175.osv.json)



_Last updated: 2026-09-29T16:35:58.454Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server leaks memory when handling HostDB SRV records.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Remap configuration lifetime and TOCTOU errors cause use-after-free ## { #CVE-2026-58164 }

CVE-2026-58164 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58164) [\[CVE json\]](./CVE-2026-58164.cve.json) [\[OSV json\]](./CVE-2026-58164.osv.json)



_Last updated: 2026-09-29T16:35:33.295Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server has use-after-free and time-of-check/time-of-use errors in remap configuration handling.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Cache deserialization and lifetime errors can corrupt state or crash the server ## { #CVE-2026-58163 }

CVE-2026-58163 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58163) [\[CVE json\]](./CVE-2026-58163.cve.json) [\[OSV json\]](./CVE-2026-58163.osv.json)



_Last updated: 2026-09-29T16:35:06.934Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server mishandles on-disk cache fields and object lifetimes, corrupting state or crashing.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Certifier plugin trusts client SNI when generating certificates ## { #CVE-2026-58162 }

CVE-2026-58162 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58162) [\[CVE json\]](./CVE-2026-58162.cve.json) [\[OSV json\]](./CVE-2026-58162.osv.json)



_Last updated: 2026-09-29T16:34:41.376Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>The Apache Traffic Server certifier plugin generates certificates based on attacker-controlled client SNI.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Memory-safety errors in TLS and SNI handling can crash the server ## { #CVE-2026-58161 }

CVE-2026-58161 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58161) [\[CVE json\]](./CVE-2026-58161.cve.json) [\[OSV json\]](./CVE-2026-58161.osv.json)



_Last updated: 2026-09-29T16:34:19.491Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server can crash from null dereferences and dangling references in TLS and SNI handling.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Out-of-bounds reads while parsing DNS responses ## { #CVE-2026-58160 }

CVE-2026-58160 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58160) [\[CVE json\]](./CVE-2026-58160.cve.json) [\[OSV json\]](./CVE-2026-58160.osv.json)



_Last updated: 2026-09-29T16:33:58.059Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server reads out of bounds while parsing DNS answers.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Listener and ACL handling allow access-control bypass ## { #CVE-2026-58159 }

CVE-2026-58159 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58159) [\[CVE json\]](./CVE-2026-58159.cve.json) [\[OSV json\]](./CVE-2026-58159.osv.json)



_Last updated: 2026-09-29T16:33:36.493Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server can bypass IP access controls on UDS listeners and through ACL matching errors.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## PROXY protocol parsing has port truncation and a stack overflow ## { #CVE-2026-58158 }

CVE-2026-58158 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58158) [\[CVE json\]](./CVE-2026-58158.cve.json) [\[OSV json\]](./CVE-2026-58158.osv.json)



_Last updated: 2026-09-29T16:33:12.618Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server mishandles PROXY protocol input, truncating ports and overflowing the stack.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)


## Improper server-session reuse can expose data across client connections ## { #CVE-2026-58157 }

CVE-2026-58157 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58157) [\[CVE json\]](./CVE-2026-58157.cve.json) [\[OSV json\]](./CVE-2026-58157.osv.json)



_Last updated: 2026-09-29T16:32:46.940Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server can reuse server sessions and tunnels improperly, exposing data across client connections.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## URL and port parsing errors allow access-control bypass ## { #CVE-2026-58156 }

CVE-2026-58156 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58156) [\[CVE json\]](./CVE-2026-58156.cve.json) [\[OSV json\]](./CVE-2026-58156.osv.json)



_Last updated: 2026-09-29T16:32:24.701Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server mis-parses ports in URLs and userinfo, allowing port-based access-control bypass.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Header-name length truncation enables header aliasing and request smuggling ## { #CVE-2026-58155 }

CVE-2026-58155 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58155) [\[CVE json\]](./CVE-2026-58155.cve.json) [\[OSV json\]](./CVE-2026-58155.osv.json)



_Last updated: 2026-09-29T16:31:42.332Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server truncates over-long header names, allowing header aliasing, request smuggling, and policy bypass.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)


## Memory-safety errors in MIME and header parsing ## { #CVE-2026-58154 }

CVE-2026-58154 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58154) [\[CVE json\]](./CVE-2026-58154.cve.json) [\[OSV json\]](./CVE-2026-58154.osv.json)



_Last updated: 2026-09-29T16:31:17.247Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server can write out of bounds or overflow integers while parsing MIME and HTTP headers.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Michael Bommarito (reporter)
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## HTTP/2 to HTTP/1 conversion forwards origin trailers to clients unsafely ## { #CVE-2026-58153 }

CVE-2026-58153 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58153) [\[CVE json\]](./CVE-2026-58153.cve.json) [\[OSV json\]](./CVE-2026-58153.osv.json)



_Last updated: 2026-07-29T08:17:07.259Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server forwards HTTP/2 origin trailers to HTTP/1 clients without proper chunked framing when converting HTTP/2 to HTTP/1.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## Integer-handling errors in HPACK/XPACK decoding corrupt memory ## { #CVE-2026-58152 }

CVE-2026-58152 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58152) [\[CVE json\]](./CVE-2026-58152.cve.json) [\[OSV json\]](./CVE-2026-58152.osv.json)



_Last updated: 2026-09-29T16:30:57.712Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server mishandles integers while decoding HPACK/XPACK headers, corrupting memory.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Javid Khan (reporter)


## Abusive HTTP/2 framing can exhaust resources and crash the server ## { #CVE-2026-58151 }

CVE-2026-58151 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58151) [\[CVE json\]](./CVE-2026-58151.cve.json) [\[OSV json\]](./CVE-2026-58151.osv.json)



_Last updated: 2026-09-29T16:30:29.044Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server can be crashed or driven to resource exhaustion by abusive HTTP/2 framing and flow-control.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)
* Omkhar Arasaratnam (reporter)


## HTTP/2 requests with Transfer-Encoding are not rejected, allowing request smuggling ## { #CVE-2026-58150 }

CVE-2026-58150 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-58150) [\[CVE json\]](./CVE-2026-58150.cve.json) [\[OSV json\]](./CVE-2026-58150.osv.json)



_Last updated: 2026-09-29T16:30:02.135Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server does not reject Transfer-Encoding in HTTP/2 requests, allowing downgrade request smuggling.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Apache Community (reporter)


## Malformed chunked message body allows request smuggling ## { #CVE-2026-57834 }

CVE-2026-57834 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-57834) [\[CVE json\]](./CVE-2026-57834.cve.json) [\[OSV json\]](./CVE-2026-57834.osv.json)



_Last updated: 2026-09-29T16:29:35.748Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server allows request smuggling if chunked messages are malformed.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Haruki Oyama (reporter)
* Katsutoshi Ikenoya (LY Corporation) (reporter)
* Apache Community (reporter)


## SNI to Host header matching policy is not properly enforced ## { #CVE-2026-41920 }

CVE-2026-41920 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-41920) [\[CVE json\]](./CVE-2026-41920.cve.json) [\[OSV json\]](./CVE-2026-41920.osv.json)



_Last updated: 2026-07-29T07:17:57.749Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.1.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Improper Access Control vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.1.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.1.15 or 10.1.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* JD Marsters (Bhut Red) (reporter)
* Apache Community (reporter)


## Buffer overflow via Host field that has a long string value ## { #CVE-2026-33930 }

CVE-2026-33930 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33930) [\[CVE json\]](./CVE-2026-33930.cve.json) [\[OSV json\]](./CVE-2026-33930.osv.json)



_Last updated: 2026-09-29T16:28:46.132Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.14
* Apache Traffic Server from 10.0.0 through 10.1.3


### Description

<p>Apache Traffic Server copies the client Host header into a fixed-size stack buffer without a bound during redirect handling, so an over-long Host header overflows the stack when redirect following is enabled.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.14, from 10.0.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fix the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Pengpeng Hou (reporter)


## Untrusted @ headers can spoof ATS internal metadata ## { #CVE-2026-33267 }

CVE-2026-33267 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33267) [\[CVE json\]](./CVE-2026-33267.cve.json) [\[OSV json\]](./CVE-2026-33267.osv.json)



_Last updated: 2026-07-29T07:21:47.559Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.14
* Apache Traffic Server from 10.1.0 through 10.1.3


### Description

<p>Improper Input Validation vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.14, from 10.1.0 through 10.1.3.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Charlie Campbell (reporter)
* Apache Community (reporter)


## Request smuggling via chunked extension quoted-string parsing ## { #CVE-2026-24033 }

CVE-2026-24033 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-24033) [\[CVE json\]](./CVE-2026-24033.cve.json) [\[OSV json\]](./CVE-2026-24033.osv.json)



_Last updated: 2026-07-29T07:22:37.470Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.3
* Apache Traffic Server from 9.0.0 through 9.2.14


### Description

<p>Inconsistent Interpretation of HTTP Requests ('HTTP Request/Response Smuggling') vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.3, from 9.0.0 through 9.2.14.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Rajat Raghav (reporter)
* Katsutoshi Ikenoya (LY Corporation) (reporter)


## Regex mappings match with malicious domain names ## { #CVE-2026-22068 }

CVE-2026-22068 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-22068) [\[CVE json\]](./CVE-2026-22068.cve.json) [\[OSV json\]](./CVE-2026-22068.osv.json)



_Last updated: 2026-07-29T07:18:58.921Z_

### Affected

* Apache Traffic Server from 10.0.x through 10.1.3
* Apache Traffic Server from 9.0.x through 9.2.14


### Description

<p>Regular Expression without Anchors vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 10.0.X through 10.1.3, from 9.0.X through 9.2.14.</p><p>Users are recommended to upgrade to version 9.2.15 or 10.1.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5prl9glcm9g2swnq9hqxvnokylm1gr6d


### Credits
* Omkhar Arasaratnam (reporter)
* Apache Community (reporter)


## Malformed chunked message body allows request smuggling ## { #CVE-2025-65114 }

CVE-2025-65114 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-65114) [\[CVE json\]](./CVE-2025-65114.cve.json) [\[OSV json\]](./CVE-2025-65114.osv.json)



_Last updated: 2026-04-10T15:56:14.648Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.12
* Apache Traffic Server from 10.0.0 through 10.1.1


### Description

<p><span style="background-color: rgb(255, 255, 255);"><span style="background-color: rgb(255, 255, 255);">Apache Traffic Server allows request smuggling if c</span>hunked messages are malformed.</span>&nbsp;</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.12, from 10.0.0 through 10.1.1.</p><p>Users are recommended to upgrade to version 9.2.13 or 10.1.2, which fix the issue.</p>

### References
* https://lists.apache.org/thread/2s11roxlv1j8ph6q52rqo1klvl01n14q


### Credits
* Katsutoshi Ikenoya (reporter)


## A simple legitimate POST request causes a crash ## { #CVE-2025-58136 }

CVE-2025-58136 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-58136) [\[CVE json\]](./CVE-2025-58136.cve.json) [\[OSV json\]](./CVE-2025-58136.osv.json)



_Last updated: 2026-04-10T15:53:47.491Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.1.1
* Apache Traffic Server from 9.0.0 through 9.2.12


### Description

<p>A bug in POST request handling causes a crash under a certain condition.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.1.1, from 9.0.0 through 9.2.12.</p><p>Users are recommended to upgrade to version 10.1.2 or 9.2.13, which fix the issue.</p>A workaround for older versions is to set&nbsp;<span style="background-color: rgb(255, 255, 255);">proxy.config.http.request_buffer_enabled to 0 (the default value is 0).&nbsp;</span><br>

### References
* https://lists.apache.org/thread/2s11roxlv1j8ph6q52rqo1klvl01n14q


## An unread Expect: 100-continue request body is framed as a new request ## { #CVE-2025-55702 }

CVE-2025-55702 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-55702) [\[CVE json\]](./CVE-2025-55702.cve.json) [\[OSV json\]](./CVE-2025-55702.osv.json)



_Last updated: 2026-10-21T18:24:19.643Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>When a client sends a POST with Expect: 100-continue and the origin answers before reading the body, Apache Traffic Server parses the unread body left on the client connection as the next request. An attacker behind a front-end proxy that shares connections to Traffic Server can use this to smuggle requests past the front end and desynchronize responses for other users.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Sebastiano Sartor (reporter)


## Remote DoS via memory exhaustion in ESI Plugin ## { #CVE-2025-49763 }

CVE-2025-49763 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-49763) [\[CVE json\]](./CVE-2025-49763.cve.json) [\[OSV json\]](./CVE-2025-49763.osv.json)



_Last updated: 2025-06-19T10:07:13.563Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.0.5
* Apache Traffic Server from 9.0.0 through 9.2.10


### Description

<p>ESI plugin does not have the limit for maximum inclusion depth, and that allows excessive memory consumption if malicious instructions are inserted.</p>Users can use a new setting for the plugin (--max-inclusion-depth) to limit it.<br><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.0.5, from 9.0.0 through 9.2.10.</p><p>Users are recommended to upgrade to version 9.2.11 or 10.0.6,  which fixes the issue.</p>

### References
* https://lists.apache.org/thread/15t32nxbypqg1m2smp640vjx89o6v5f8


### Credits
* Yohann Sillam (reporter)


## Origin connection still owed a request body is reused, enabling request smuggling ## { #CVE-2025-31699 }

CVE-2025-31699 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-31699) [\[CVE json\]](./CVE-2025-31699.cve.json) [\[OSV json\]](./CVE-2025-31699.osv.json)



_Last updated: 2026-10-21T18:22:20.198Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.15
* Apache Traffic Server from 10.0.0 through 10.1.4
* Apache Traffic Server at 10.2.0


### Description

<p>Apache Traffic Server can return an origin connection to the shared pool while the origin is still waiting on a request body the client declared but never fully sent, including when the client used Expect: 100-continue. The origin then reads a later request on that connection as leftover body data, which lets an attacker smuggle requests past ATS access controls, disrupt other users' requests, or poison the cache.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.15, from 10.0.0 through 10.1.4, 10.2.0.</p><p>Users are recommended to upgrade to version 9.2.16, 10.1.5, or 10.2.1, which fix the issue.</p>

### References
* https://lists.apache.org/thread/r95dq29ywcd1f4x30snxlqmb12z4s4kc


### Credits
* Martin van Kervel Smedshammer (reporter)
* Nick Muerdter (reporter)


## Client IP address from PROXY protocol is not used for ACL ## { #CVE-2025-31698 }

CVE-2025-31698 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-31698) [\[CVE json\]](./CVE-2025-31698.cve.json) [\[OSV json\]](./CVE-2025-31698.osv.json)



_Last updated: 2025-06-19T10:07:45.344Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.0.6
* Apache Traffic Server from 9.0.0 through 9.2.10


### Description

<p>ACL configured in ip_allow.config or remap.config does not use IP addresses that are provided by PROXY protocol.</p>Users can use a new setting (proxy.config.acl.subjects) to choose which IP addresses to use for the ACL if Apache Traffic Server is configured to accept PROXY protocol.&nbsp;<br><p>This issue affects undefined: from 10.0.0 through 10.0.6, from 9.0.0 through 9.2.10.</p><p>Users are recommended to upgrade to version 9.2.11 or 10.0.6, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/15t32nxbypqg1m2smp640vjx89o6v5f8


## Expect header field can unreasonably retain resource ## { #CVE-2024-56202 }

CVE-2024-56202 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56202) [\[CVE json\]](./CVE-2024-56202.cve.json) [\[OSV json\]](./CVE-2024-56202.osv.json)



_Last updated: 2025-03-06T11:09:09.771Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.8
* Apache Traffic Server from 10.0.0 through 10.0.3


### Description

<p>Expected Behavior Violation vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.8, from 10.0.0 through 10.0.3.</p><p>Users are recommended to upgrade to versions 9.2.9 or 10.0.4 or newer, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/btofzws2yqskk2n7f01r3l1819x01023


### Credits
* David Carlin (reporter)


## ACL is not fully compatible with older versions ## { #CVE-2024-56196 }

CVE-2024-56196 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56196) [\[CVE json\]](./CVE-2024-56196.cve.json) [\[OSV json\]](./CVE-2024-56196.osv.json)



_Last updated: 2025-03-06T11:21:46.767Z_

### Affected

* Apache Traffic Server from 10.0.0 through 10.0.3


### Description

<p>Improper Access Control vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 10.0.0 through 10.0.3.</p><p>Users are recommended to upgrade to version 10.0.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/btofzws2yqskk2n7f01r3l1819x01023


### Credits
* Chris McFarlen (reporter)


## Intercept plugins are not access controlled ## { #CVE-2024-56195 }

CVE-2024-56195 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-56195) [\[CVE json\]](./CVE-2024-56195.cve.json) [\[OSV json\]](./CVE-2024-56195.osv.json)



_Last updated: 2025-03-06T11:23:34.892Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.8
* Apache Traffic Server from 10.0.0 through 10.0.3


### Description

<p>Improper Access Control vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.8, from 10.0.0 through 10.0.3.</p><p>Users are recommended to upgrade to version 9.2.9 or 10.0.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/btofzws2yqskk2n7f01r3l1819x01023


### Credits
* Masaori Koshiba (reporter)


## Malformed chunked message body allows request smuggling ## { #CVE-2024-53868 }

CVE-2024-53868 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-53868) [\[CVE json\]](./CVE-2024-53868.cve.json) [\[OSV json\]](./CVE-2024-53868.osv.json)



_Last updated: 2025-04-03T08:58:55.409Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.9
* Apache Traffic Server from 10.0.0 through 10.0.4


### Description

<p></p><p><span style="background-color: rgb(255, 255, 255);"><span style="background-color: rgb(255, 255, 255);">Apache Traffic Server allows request smuggling if c</span>hunked messages are malformed.</span>&nbsp;</p><p></p><p></p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.9, from 10.0.0 through 10.0.4.</p><p>Users are recommended to upgrade to version 9.2.10 or 10.0.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/rwyx91rsrnmpjbm04footfjjf6m9d1c9


### Credits
* Jeppe Bonde Weikop (reporter)


## Server process can fail to drop privilege ## { #CVE-2024-50306 }

CVE-2024-50306 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-50306) [\[CVE json\]](./CVE-2024-50306.cve.json) [\[OSV json\]](./CVE-2024-50306.osv.json)



_Last updated: 2024-11-14T09:55:41.120Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.5
* Apache Traffic Server from 10.0.0 through 10.0.1


### Description

<p>Unchecked return value can allow Apache Traffic Server to retain privileges on startup.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.5, from 10.0.0 through 10.0.1.</p><p>Users are recommended to upgrade to version 9.2.6 or 10.0.2, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/y15fh6c7kyqvzm0f9odw7c5jh4r4np0y


### Credits
* Jeffrey BENCTEUX (reporter)


## Valid Host field value can cause crashes ## { #CVE-2024-50305 }

CVE-2024-50305 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-50305) [\[CVE json\]](./CVE-2024-50305.cve.json) [\[OSV json\]](./CVE-2024-50305.osv.json)



_Last updated: 2024-11-14T09:54:18.691Z_

### Affected

* Apache Traffic Server from 9.2.0 through 9.2.5


### Description

<p>Valid Host header field can cause Apache Traffic Server to crash on some platforms.</p><p>This issue affects Apache Traffic Server: from 9.2.0 through 9.2.5.</p><p>Users are recommended to upgrade to version 9.2.6, which fixes the issue, or 10.0.2, which does not have the issue.</p>

### References
* https://lists.apache.org/thread/y15fh6c7kyqvzm0f9odw7c5jh4r4np0y


## Cache key plugin is vulnerable to cache poisoning attack ## { #CVE-2024-38479 }

CVE-2024-38479 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-38479) [\[CVE json\]](./CVE-2024-38479.cve.json) [\[OSV json\]](./CVE-2024-38479.osv.json)



_Last updated: 2024-12-19T08:48:33.164Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.5


### Description

<p>Improper Input Validation vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.5.</p><p>Users are recommended to upgrade to version 9.2.6, which fixes the issue, or 10.0.2, which does not have the issue.</p>

### References
* https://lists.apache.org/thread/y15fh6c7kyqvzm0f9odw7c5jh4r4np0y


## Request smuggling via pipelining after a chunked message body ## { #CVE-2024-38311 }

CVE-2024-38311 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-38311) [\[CVE json\]](./CVE-2024-38311.cve.json) [\[OSV json\]](./CVE-2024-38311.osv.json)



_Last updated: 2025-03-06T11:34:14.593Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.11
* Apache Traffic Server from 9.0.0 through 9.2.8
* Apache Traffic Server from 10.0.0 through 10.0.3


### Description

<p>Improper Input Validation vulnerability in Apache Traffic Server.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.11, from 9.0.0 through 9.2.8, from 10.0.0 through 10.0.3.</p><p>Users are recommended to upgrade to version 9.2.9 or 10.0.4, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/btofzws2yqskk2n7f01r3l1819x01023


### Credits
* Ben Kallus (reporter)


## Invalid Accept-Encoding can force forwarding requests ## { #CVE-2024-35296 }

CVE-2024-35296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-35296) [\[CVE json\]](./CVE-2024-35296.cve.json) [\[OSV json\]](./CVE-2024-35296.osv.json)



_Last updated: 2024-07-26T09:11:09.740Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.10
* Apache Traffic Server from 9.0.0 through 9.2.4


### Description

<p>Invalid Accept-Encoding header can cause Apache Traffic Server to fail cache lookup and force forwarding requests.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.10, from 9.0.0 through 9.2.4.</p><p>Users are recommended to upgrade to version 8.1.11 or 9.2.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/c4mcmpblgl8kkmyt56t23543gp8v56m0


### Credits
* Min Chen (reporter)


## Incomplete check for chunked trailer section allows request smuggling ## { #CVE-2024-35161 }

CVE-2024-35161 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-35161) [\[CVE json\]](./CVE-2024-35161.cve.json) [\[OSV json\]](./CVE-2024-35161.osv.json)



_Last updated: 2024-08-13T08:48:31.440Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.10
* Apache Traffic Server from 9.0.0 through 9.2.4


### Description

<p>Apache Traffic Server forwards malformed HTTP chunked trailer section to origin servers. This can be utilized for request smuggling and may also lead cache poisoning if the origin servers are vulnerable.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.10, from 9.0.0 through 9.2.4.</p>Users can set a new setting (proxy.config.http.drop_chunked_trailers) not to forward chunked trailer section.<br><p>Users are recommended to upgrade to version 8.1.11 or 9.2.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/c4mcmpblgl8kkmyt56t23543gp8v56m0


### Credits
* Keran Mu (reporter)


## HTTP/2 CONTINUATION frames can be utilized for DoS attack ## { #CVE-2024-31309 }

CVE-2024-31309 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-31309) [\[CVE json\]](./CVE-2024-31309.cve.json) [\[OSV json\]](./CVE-2024-31309.osv.json)



_Last updated: 2024-04-10T15:16:21.844Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.9
* Apache Traffic Server from 9.0.0 through 9.2.3


### Description

<p>HTTP/2 <span style="background-color: rgb(255, 255, 255);">CONTINUATION</span>&nbsp;DoS attack can cause Apache Traffic Server to consume more resources on the server.&nbsp; Version from 8.0.0 through 8.1.9, from 9.0.0 through 9.2.3 are&nbsp;affected.</p>Users can set a new setting (proxy.config.http2.max_continuation_frames_per_minute) to limit the number of CONTINUATION frames per minute. &nbsp;ATS does have a fixed amount of memory a request can use and ATS adheres to these limits in previous releases.<br><p>Users are recommended to upgrade to versions 8.1.10 or 9.2.4 which fixes the issue.</p>

### References
* https://lists.apache.org/thread/f9qh3g3jvy153wh82pz4onrfj1wh13kc


### Credits
* Bartek Nowotarski (reporter)


## s3_auth plugin problem with hash calculation ## { #CVE-2023-41752 }

CVE-2023-41752 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-41752) [\[CVE json\]](./CVE-2023-41752.cve.json) [\[OSV json\]](./CVE-2023-41752.osv.json)



_Last updated: 2023-10-17T06:57:44.046Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.8
* Apache Traffic Server from 9.0.0 through 9.2.2


### Description

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Traffic Server.<p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.8, from 9.0.0 through 9.2.2.</p><p>Users are recommended to upgrade to version 8.1.9 or 9.2.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5py8h42mxfsn8l1wy6o41xwhsjlsd87q


### Credits
* Masakazu Kitajo (finder)


## Malformed http/2 frames can cause an abort ## { #CVE-2023-39456 }

CVE-2023-39456 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-39456) [\[CVE json\]](./CVE-2023-39456.cve.json) [\[OSV json\]](./CVE-2023-39456.osv.json)



_Last updated: 2023-10-17T06:58:15.367Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.2.2


### Description

Improper Input Validation vulnerability in Apache Traffic Server with malformed HTTP/2 frames.<p>This issue affects Apache Traffic Server: from 9.0.0 through 9.2.2.</p><p>Users are recommended to upgrade to version 9.2.3, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/5py8h42mxfsn8l1wy6o41xwhsjlsd87q


### Credits
*  Akshat Parikh (finder)


## Incomplete field name check allows request smuggling ## { #CVE-2023-38522 }

CVE-2023-38522 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-38522) [\[CVE json\]](./CVE-2023-38522.cve.json) [\[OSV json\]](./CVE-2023-38522.osv.json)



_Last updated: 2024-08-13T08:46:41.192Z_

### Affected

* Apache Traffic Server from 8.0.0 through 8.1.10
* Apache Traffic Server from 9.0.0 through 9.2.4


### Description

<p>Apache Traffic Server accepts characters that are not allowed for HTTP field names and forwards malformed requests to origin servers. This can be utilized for request smuggling and may also lead cache poisoning if the origin servers are vulnerable.</p><p>This issue affects Apache Traffic Server: from 8.0.0 through 8.1.10, from 9.0.0 through 9.2.4.</p><p>Users are recommended to upgrade to version 8.1.11 or 9.2.5, which fixes the issue.</p>

### References
* https://lists.apache.org/thread/c4mcmpblgl8kkmyt56t23543gp8v56m0


### Credits
* Ben Kallus (finder)


## Differential fuzzing for HTTP request parsing discrepancies ## { #CVE-2023-33934 }

CVE-2023-33934 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-33934) [\[CVE json\]](./CVE-2023-33934.cve.json) [\[OSV json\]](./CVE-2023-33934.osv.json)



_Last updated: 2023-09-28T08:24:06.964Z_

### Affected

* Apache Traffic Server through 9.2.1


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Traffic Server.<p>This issue affects Apache Traffic Server: through 9.2.1.</p>

### References
* https://lists.apache.org/thread/jsl6dfdgs1mjjo1mbtyflyjr7xftswhc
* https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/BOTOM2MFKOLK46Q3BQHO662HTPZFRQUC/


### Credits
* Bahruz Jabiyev, Anthony Gavazzi, Engin Kirda, Kaan Onarlioglu, Adi Peleg, Harvey Tuch (finder)


## s3_auth plugin problem with hash calculation ## { #CVE-2023-33933 }

CVE-2023-33933 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-33933) [\[CVE json\]](./CVE-2023-33933.cve.json) [\[OSV json\]](./CVE-2023-33933.osv.json)



_Last updated: 2023-08-31T19:49:23.749Z_

### Affected

* Apache Traffic Server from 8.0.0 through 9.2.0


### Description

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Software Foundation Apache Traffic Server.<p>This issue affects Apache Traffic Server: from 8.0.0 through 9.2.0.</p><p>8.x users should upgrade to 8.1.7 or later versions<br>9.x users should upgrade to 9.2.1 or later versions<br></p>

### References
* https://lists.apache.org/thread/tns2b4khyyncgs5v5p9y35pobg9z2bvs


### Credits
* Masakazu Kitajo (reporter)


## Configuration option to block the PUSH method in ATS didn't work ## { #CVE-2023-30631 }

CVE-2023-30631 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-30631) [\[CVE json\]](./CVE-2023-30631.cve.json) [\[OSV json\]](./CVE-2023-30631.osv.json)



_Last updated: 2023-06-14T07:44:52.725Z_

### Affected

* Apache Traffic Server from 8.0.0 through 9.2.0


### Description

Improper Input Validation vulnerability in Apache Software Foundation Apache Traffic Server.&nbsp; The configuration option&nbsp;proxy.config.http.push_method_enabled didn't function.&nbsp; However, by default the PUSH method is blocked in the ip_allow configuration file.<p>This issue affects Apache Traffic Server: from 8.0.0 through 9.2.0.</p><p>8.x users should upgrade to 8.1.7 or later versions<br>9.x users should upgrade to 9.2.1 or later versions<br></p>

### References
* https://lists.apache.org/thread/tns2b4khyyncgs5v5p9y35pobg9z2bvs


### Credits
* Chris Lemmons (finder)


## Invalid Range header causes a crash ## { #CVE-2022-47185 }

CVE-2022-47185 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-47185) [\[CVE json\]](./CVE-2022-47185.cve.json) [\[OSV json\]](./CVE-2022-47185.osv.json)



_Last updated: 2023-08-09T06:57:36.707Z_

### Affected

* Apache Traffic Server through 9.2.1


### Description

Improper input validation vulnerability on the range header in Apache Software Foundation Apache Traffic Server.<p>This issue affects Apache Traffic Server: through 9.2.1.</p>

### References
* https://lists.apache.org/thread/jsl6dfdgs1mjjo1mbtyflyjr7xftswhc


### Credits
* Katsutoshi Ikenoya (finder)


## The TRACE method can be use to disclose network information ## { #CVE-2022-47184 }

CVE-2022-47184 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-47184) [\[CVE json\]](./CVE-2022-47184.cve.json) [\[OSV json\]](./CVE-2022-47184.osv.json)



_Last updated: 2023-06-14T07:42:29.792Z_

### Affected

* Apache Traffic Server from 8.0.0 through 9.2.0


### Description

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Software Foundation Apache Traffic Server.<p>This issue affects Apache Traffic Server: 8.0.0 to 9.2.0.</p>

### References
* https://lists.apache.org/thread/tns2b4khyyncgs5v5p9y35pobg9z2bvs


### Credits
* Martin O'Neal (reporter)


## Security issues with the xdebug plugin ## { #CVE-2022-40743 }

CVE-2022-40743 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-40743) [\[CVE json\]](./CVE-2022-40743.cve.json) [\[OSV json\]](./CVE-2022-40743.osv.json)



_Last updated: 2023-07-17T14:33:07.403Z_

### Affected

* Apache Traffic Server from 9.0.0 through 9.1.3


### Description

Improper Input Validation vulnerability for the xdebug plugin in Apache Software Foundation Apache Traffic Server can lead to cross site scripting and cache poisoning attacks.<p>This issue affects Apache Traffic Server: 9.0.0 to 9.1.3. Users should upgrade to 9.1.4 or later versions.<br></p>

### References
* https://lists.apache.org/thread/mrj2lg4s0hf027rk7gz8t7hbn9xpfg02


### Credits
* Nick Frost (finder)


## Improperly reading the client requests ## { #CVE-2022-37392 }

CVE-2022-37392 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-37392) [\[CVE json\]](./CVE-2022-37392.cve.json) [\[OSV json\]](./CVE-2022-37392.osv.json)



_Last updated: 2022-12-19T10:58:23.000Z_

### Affected

* Apache Traffic Server from 8.0.0 through 9.1.3


### Description

Improper Check for Unusual or Exceptional Conditions vulnerability in handling the requests to Apache Traffic Server.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/mrj2lg4s0hf027rk7gz8t7hbn9xpfg02


### Credits
* Menno de Gier (finder)


## Improperly handled requests can cause crashes in specific plugins ## { #CVE-2022-32749 }

CVE-2022-32749 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-32749) [\[CVE json\]](./CVE-2022-32749.cve.json) [\[OSV json\]](./CVE-2022-32749.osv.json)



_Last updated: 2022-12-19T10:51:20.718Z_

### Affected

* Apache Traffic Server from 8.0.0 through 9.1.3


### Description



Improper Check for Unusual or Exceptional Conditions vulnerability handling requests in Apache Traffic Server allows an attacker to crash the server under certain conditions.

<p>This issue affects Apache Traffic Server: from 8.0.0 through 9.1.3.</p>

### References
* https://lists.apache.org/thread/mrj2lg4s0hf027rk7gz8t7hbn9xpfg02


### Credits
* Vijay Mamidi (finder)


## HTTP/2 framing vulnerabilities  ## { #CVE-2022-31780 }

CVE-2022-31780 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-31780) [\[CVE json\]](./CVE-2022-31780.cve.json) [\[OSV json\]](./CVE-2022-31780.osv.json)



_Last updated: 2022-08-10T05:45:38.174Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.1.2


### Description

Improper Input Validation vulnerability in HTTP/2 frame handling of Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


### Credits
* Apache Traffic Server would like to thank Bahruz Jabiyev, Steven Sprecher, Anthony Gavazzi, Tommaso Innocenti, Kaan Onarlioglu, and Engin Kirda for reporting these issues.  


## Improper HTTP/2 scheme and method validation ## { #CVE-2022-31779 }

CVE-2022-31779 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-31779) [\[CVE json\]](./CVE-2022-31779.cve.json) [\[OSV json\]](./CVE-2022-31779.osv.json)



_Last updated: 2022-10-27T00:00:36.092Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.1.2


### Description

Improper Input Validation vulnerability in HTTP/2 header parsing of Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


### Credits
* Apache Traffic Server would like to thank Dhana Sekaran for reporting this issue.


## Transfer-Encoding not treated as hop-by-hop ## { #CVE-2022-31778 }

CVE-2022-31778 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-31778) [\[CVE json\]](./CVE-2022-31778.cve.json) [\[OSV json\]](./CVE-2022-31778.osv.json)



_Last updated: 2022-08-10T05:44:15.239Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.0.2


### Description

Improper Input Validation vulnerability in handling the Transfer-Encoding header of Apache Traffic Server allows an attacker to poison the cache.  This issue affects Apache Traffic Server 8.0.0 to 9.0.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


### Credits
* Apache Traffic Server would like to thank Chris Lemmons for reporting this issue.


##  Insufficient Validation of HTTP/1.x Headers ## { #CVE-2022-28129 }

CVE-2022-28129 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-28129) [\[CVE json\]](./CVE-2022-28129.cve.json) [\[OSV json\]](./CVE-2022-28129.osv.json)



_Last updated: 2022-08-10T05:42:44.803Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.1.2


### Description

Improper Input Validation vulnerability in HTTP/1.1 header parsing of Apache Traffic Server allows an attacker to send invalid headers.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


### Credits
* Apache Traffic Server would like to thank Zhang Zeyu for reporting this issue.


## Improper input validation on HTTP/2 headers  ## { #CVE-2022-25763 }

CVE-2022-25763 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-25763) [\[CVE json\]](./CVE-2022-25763.cve.json) [\[OSV json\]](./CVE-2022-25763.osv.json)



_Last updated: 2022-10-20T20:25:04.197Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.1.2


### Description

Improper Input Validation vulnerability in HTTP/2 request validation of Apache Traffic Server allows an attacker to create smuggle or cache poison attacks.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


### Credits
* Apache Traffic Server would like to thank Mazakatsu Kitajo, Dhana Sekaran, and Zhang Zeyu for reporting this issue.


## Improper authentication vulnerability in TLS origin verification ## { #CVE-2021-44759 }

CVE-2021-44759 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-44759) [\[CVE json\]](./CVE-2021-44759.cve.json) [\[OSV json\]](./CVE-2021-44759.osv.json)



_Last updated: 2022-03-23T14:03:27.211Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.1.0


### Description

Improper Authentication vulnerability in TLS origin validation of Apache Traffic Server allows an attacker to create a man in the middle attack.  This issue affects Apache Traffic Server 8.0.0 to 8.1.0.

### References
* https://lists.apache.org/thread/zblwzcfs9ryhwjr89wz4osw55pxm6dx6


### Credits
* Apache Traffic Server would like to thank Takuya Kitano for reporting this issue.


## HTTP request line fuzzing attacks ## { #CVE-2021-44040 }

CVE-2021-44040 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-44040) [\[CVE json\]](./CVE-2021-44040.cve.json) [\[OSV json\]](./CVE-2021-44040.osv.json)



_Last updated: 2022-03-23T14:04:02.939Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.1.3 and 9.0.0 to 9.1.1


### Description

Improper Input Validation vulnerability in request line parsing of Apache Traffic Server allows an attacker to send invalid requests.  This issue affects Apache Traffic Server 8.0.0 to 8.1.3 and 9.0.0 to 9.1.1.

### References
* https://lists.apache.org/thread/zblwzcfs9ryhwjr89wz4osw55pxm6dx6


### Credits
* Apache Traffic Server would like to thank Bahruz Jabiyev, Steven Sprecher and Kaan Onarlioglu for reporting these issues.  We used his tool t-reqs (https://github.com/bahruzjabiyev/t-reqs-http-fuzzer) for discovering them.


## heap-buffer-overflow with stats-over-http plugin ## { #CVE-2021-43082 }

CVE-2021-43082 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-43082) [\[CVE json\]](./CVE-2021-43082.cve.json) [\[OSV json\]](./CVE-2021-43082.osv.json)



_Last updated: 2021-11-02T21:16:59.675Z_

### Affected

* Apache Traffic Server at 9.1.0


### Description

Buffer Copy without Checking Size of Input ('Classic Buffer Overflow') vulnerability in the stats-over-http plugin of Apache Traffic Server allows an attacker to overwrite memory.  This issue affects Apache Traffic Server 9.1.0.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


### Credits
* Apache Traffic Server would like to thank Masori Koshiba for finding this issue.


## ATS stops accepting connections on FreeBSD ## { #CVE-2021-41585 }

CVE-2021-41585 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-41585) [\[CVE json\]](./CVE-2021-41585.cve.json) [\[OSV json\]](./CVE-2021-41585.osv.json)



_Last updated: 2021-11-02T21:16:43.796Z_

### Affected

* Apache Traffic Server at 7.0.0 to 9.1.0


### Description

Improper Input Validation vulnerability in accepting socket connections in Apache Traffic Server allows an attacker to make the server stop accepting new connections.  This issue affects Apache Traffic Server 5.0.0 to 9.1.0.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


### Credits
* Apache Traffic Server would like to thank Asbjorn Bjornstad for finding this issue.


## Not validating origin TLS certificate ## { #CVE-2021-38161 }

CVE-2021-38161 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-38161) [\[CVE json\]](./CVE-2021-38161.cve.json) [\[OSV json\]](./CVE-2021-38161.osv.json)



_Last updated: 2021-11-02T21:16:04.785Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.0.8


### Description

Improper Authentication vulnerability in TLS origin verification of Apache Traffic Server allows for man in the middle attacks.  This issue affects Apache Traffic Server 8.0.0 to 8.0.8.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


## Protocol vs scheme mismatch ## { #CVE-2021-37150 }

CVE-2021-37150 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-37150) [\[CVE json\]](./CVE-2021-37150.cve.json) [\[OSV json\]](./CVE-2021-37150.osv.json)



_Last updated: 2022-08-10T05:43:13.024Z_

### Affected

* Apache Traffic Server at 8.0.0 to 9.1.2


### Description

Improper Input Validation vulnerability in header parsing of Apache Traffic Server allows an attacker to request secure resources.  This issue affects Apache Traffic Server 8.0.0 to 9.1.2.

### References
* https://lists.apache.org/thread/rc64lwbdgrkv674koc3zl1sljr9vwg21


## Request Smuggling - multiple attacks ## { #CVE-2021-37149 }

CVE-2021-37149 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-37149) [\[CVE json\]](./CVE-2021-37149.cve.json) [\[OSV json\]](./CVE-2021-37149.osv.json)



_Last updated: 2021-11-02T21:15:10.588Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.1.2 and 9.0.0 to 9.1.0


### Description

Improper Input Validation vulnerability in header parsing of Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 8.0.0 to 8.1.2 and 9.0.0 to 9.1.0.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


### Credits
* Apache Traffic Server would like to thank Mattias Grenfeldt and Asta Olofsson for reporting this issue


## Request Smuggling - transfer encoding validation ## { #CVE-2021-37148 }

CVE-2021-37148 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-37148) [\[CVE json\]](./CVE-2021-37148.cve.json) [\[OSV json\]](./CVE-2021-37148.osv.json)



_Last updated: 2021-11-02T21:14:46.545Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.1.2 and 9.0.0 to 9.0.1


### Description

Improper input validation vulnerability in header parsing of Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 8.0.0 to 8.1.2 and 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


### Credits
* Apache Traffic Server would like to thank Mattias Grenfeldt and Asta Olofsson for reporting this issue


## Request Smuggling - LF line ending ## { #CVE-2021-37147 }

CVE-2021-37147 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-37147) [\[CVE json\]](./CVE-2021-37147.cve.json) [\[OSV json\]](./CVE-2021-37147.osv.json)



_Last updated: 2021-11-02T21:14:21.298Z_

### Affected

* Apache Traffic Server at 8.0.0 to 8.1.2 and 9.0.0 to 9.1.0


### Description

Improper input validation vulnerability in header parsing of Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 8.0.0 to 8.1.2 and 9.0.0 to 9.1.0.

### References
* https://lists.apache.org/thread/k01797hyncx53659wr3o72s5cvkc3164


### Credits
* Apache Traffic Server would like to thank Mattias Grenfeldt and Asta Olofsson for reporting this issue.


## Dynamic stack buffer overflow in cachekey plugin ## { #CVE-2021-35474 }

CVE-2021-35474 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-35474) [\[CVE json\]](./CVE-2021-35474.cve.json) [\[OSV json\]](./CVE-2021-35474.osv.json)



_Last updated: 2021-06-30T07:12:52.360Z_

### Affected

* Apache Traffic Server at 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1


### Description

Stack-based Buffer Overflow vulnerability in cachekey plugin of Apache Traffic Server.  This issue affects Apache Traffic Server 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread.html/ra1a41ff92a70d25bf576d7da2590575e8ff430393a3f4a0c34de4277%40%3Cusers.trafficserver.apache.org%3E


## Reading HTTP/2 frames too many times ## { #CVE-2021-32567 }

CVE-2021-32567 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-32567) [\[CVE json\]](./CVE-2021-32567.cve.json) [\[OSV json\]](./CVE-2021-32567.osv.json)



_Last updated: 2021-06-30T07:12:25.231Z_

### Affected

* Apache Traffic Server at 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1


### Description

Improper Input Validation vulnerability in HTTP/2 of Apache Traffic Server allows an attacker to DOS the server.  This issue affects Apache Traffic Server 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread.html/ra1a41ff92a70d25bf576d7da2590575e8ff430393a3f4a0c34de4277%40%3Cusers.trafficserver.apache.org%3E


## Specific sequence of HTTP/2 frames can cause ATS to crash ## { #CVE-2021-32566 }

CVE-2021-32566 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-32566) [\[CVE json\]](./CVE-2021-32566.cve.json) [\[OSV json\]](./CVE-2021-32566.osv.json)



_Last updated: 2021-06-30T07:11:47.425Z_

### Affected

* Apache Traffic Server at 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1


### Description

Improper Input Validation vulnerability in HTTP/2 of Apache Traffic Server allows an attacker to DOS the server.  This issue affects Apache Traffic Server 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread.html/ra1a41ff92a70d25bf576d7da2590575e8ff430393a3f4a0c34de4277%40%3Cusers.trafficserver.apache.org%3E


## HTTP Request Smuggling, content length with invalid charters ## { #CVE-2021-32565 }

CVE-2021-32565 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-32565) [\[CVE json\]](./CVE-2021-32565.cve.json) [\[OSV json\]](./CVE-2021-32565.osv.json)



_Last updated: 2021-06-28T17:31:31.239Z_

### Affected

* Apache Traffic Server at 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1


### Description

Invalid values in the Content-Length header sent to Apache Traffic Server allows an attacker to smuggle requests.  This issue affects Apache Traffic Server 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread.html/ra1a41ff92a70d25bf576d7da2590575e8ff430393a3f4a0c34de4277%40%3Cusers.trafficserver.apache.org%3E


## slicer plugin crash ## { #CVE-2021-27737 }

CVE-2021-27737 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-27737) [\[CVE json\]](./CVE-2021-27737.cve.json)

_Last updated: 2021-05-17T17:41:59.734Z_

### Affected

* Apache Traffic Server at 9.0.0


### Description

Apache Traffic Server 9.0.0 is vulnerable to a remote DOS attack on the experimental Slicer plugin.

## Incorrect handling of url fragment leads to cache poisoning ## { #CVE-2021-27577 }

CVE-2021-27577 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-27577) [\[CVE json\]](./CVE-2021-27577.cve.json) [\[OSV json\]](./CVE-2021-27577.osv.json)



_Last updated: 2021-06-28T17:28:40.345Z_

### Affected

* Apache Traffic Server at 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1


### Description

Incorrect handling of url fragment vulnerability of Apache Traffic Server allows an attacker to poison the cache.  This issue affects Apache Traffic Server 7.0.0 to 7.1.12, 8.0.0 to 8.1.1, 9.0.0 to 9.0.1.

### References
* https://lists.apache.org/thread.html/ra1a41ff92a70d25bf576d7da2590575e8ff430393a3f4a0c34de4277%40%3Cusers.trafficserver.apache.org%3E


## Apache Traffic Server negative cache option is vulnerable to a cache poisoning attack ## { #CVE-2020-17509 }

CVE-2020-17509 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17509) [\[CVE json\]](./CVE-2020-17509.cve.json) [\[OSV json\]](./CVE-2020-17509.osv.json)



_Last updated: 2021-01-11T09:31:44.280Z_

### Affected

* Apache Traffic Server from Apache Traffic Server through 6.2.3


### Description

Apache Traffic Server negative cache option is vulnerable to a cache poisoning attack affecting versions 6.0.0 through 6.2.3, 7.0.0 through 7.1.10, and 8.0.0 through 8.0.7.  If you have this option enabled, please upgrade or disable this feature.


### References
* https://lists.apache.org/thread.html/raa9f0589c26c4d146646425e51e2a33e1457492df9f7ea2019daa6d3%40%3Cdev.trafficserver.apache.org%3E


## Apache Traffic Server ESI plugin has a memory disclosure vulnerability ## { #CVE-2020-17508 }

CVE-2020-17508 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-17508) [\[CVE json\]](./CVE-2020-17508.cve.json) [\[OSV json\]](./CVE-2020-17508.osv.json)



_Last updated: 2021-01-11T09:27:29.639Z_

### Affected

* Apache Traffic Server from Apache Traffic Server through 6.2.3


### Description

The ESI plugin in Apache Traffic Server 6.0.0 to 6.2.3, 7.0.0 to 7.1.11, and 8.0.0 to 8.1.0 has a memory disclosure vulnerability.  If you are running the plugin please upgrade to 7.1.12 or 8.1.1 or later.


### References
* https://lists.apache.org/thread.html/r65434f7acca3aebf81b0588587149c893fe9f8f9f159eaa7364a70ff%40%3Cdev.trafficserver.apache.org%3E
