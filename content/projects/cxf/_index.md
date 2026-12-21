---
title: Apache CXF security advisories
description: Security information for Apache CXF
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache CXF? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=CXF).

You can read more about the security policy on:

- [Apache CXF security model](https://github.com/apache/cxf/blob/main/THREAT_MODEL.md)
- [Apache CXF Fediz security model](https://github.com/apache/cxf-fediz/blob/main/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security pages linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Code injection in wsdl2java-generated source via unescaped WSDL values ## { #CVE-2026-146495 }

CVE-2026-146495 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-146495) [\[CVE json\]](./CVE-2026-146495.cve.json) [\[OSV json\]](./CVE-2026-146495.osv.json)



_Last updated: 2026-12-14T12:31:51.003Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

Apache CXF's wsdl2java tool (and the cxf-codegen-plugin Maven plugin) did not escape several values taken from the input WSDL before writing them into Java string literals and annotation values in the generated source. A WSDL author could include a double quote, a \u0022 unicode escape or a line break in the soap:address location, the definitions targetNamespace, a service or port name, a soapAction, or a WS-Addressing Action, and so add arbitrary Java code to the generated classes. That code runs with the privileges of the build when the generated sources are compiled and the classes are loaded, for example when the generated server stub is started, and in any application that uses the generated classes.<br><br>Exploitation requires generating code from an attacker-supplied or attacker-modified WSDL. A running CXF service is not affected.<br>Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.

### References
* https://github.com/apache/cxf/commit/c6640ac31956f1b4c63b708a0a7067ba967ea966
* https://lists.apache.org/thread.html/dyk7jgk39f719k4gdxbwq1yk81pg1t52


### Credits
* This issue was reported by YongQin (finder)


## Subject certificate constraints not applied to SAML tokens processed by SamlTokenInterceptor ## { #CVE-2026-145155 }

CVE-2026-145155 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145155) [\[CVE json\]](./CVE-2026-145155.cve.json) [\[OSV json\]](./CVE-2026-145155.osv.json)



_Last updated: 2026-12-14T12:31:39.367Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

When a SOAP endpoint is secured with a WS-SecurityPolicy SamlToken policy without a security binding, and the request is processed in the default (DOM, non-streaming) mode, the SamlTokenInterceptor validates the signature of the SAML assertion without applying the subject DN constraints configured via the security.subject.cert.constraints property. If the signature trust store contains a CA certificate, and security.subject.cert.constraints is used to restrict which certificates issued by that CA may sign SAML assertions (for example, to the certificate of a particular STS or IdP), then an attacker who holds the private key of any other certificate issued by that CA can sign an assertion with an arbitrary subject and attributes, and it will be accepted. The streaming (StAX) interceptor installed for the same policy enforces the constraints correctly.<div><br>Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14 which fix this issue.</div>

### References
* https://github.com/apache/cxf/commit/200e5586975b0c1b4890464588d9cb112a5c3d0e
* https://lists.apache.org/thread.html/d5xl02g950clnpt4jmv062c1r3055bv2


### Credits
* Rongen Wang and Haobo Huang of NitroHex Security LLC (finder)


## OAuth2 identity confusion in the encrypting data providers due to unescaped token serialization ## { #CVE-2026-145151 }

CVE-2026-145151 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-145151) [\[CVE json\]](./CVE-2026-145151.cve.json) [\[OSV json\]](./CVE-2026-145151.osv.json)



_Last updated: 2026-12-14T12:31:23.596Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

In Apache CXF, the OAuth2 DefaultEncryptingOAuthDataProvider and DefaultEncryptingCodeDataProvider, and JoseSessionTokenProvider, serialize token, authorization code and session state using separator characters without escaping the values. A user whose login name contains one of these characters, or a client that supplies a crafted value in an authorization request, can cause the stored state to be read back with a different user subject, and so obtain an access token or authorization code for another user. Deployments using the JPA or JCache data providers or JWT access tokens are not affected.<div><br>Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue. Users who cannot upgrade can switch to the JPA or JCache data providers or to JWT access tokens.</div>

### References
* https://github.com/apache/cxf/commit/90ee02b3adc5edf701603fcc409052fb15764a92
* https://lists.apache.org/thread.html/x7l5vwrhn9m3j2p9sn0665zwbt9bb2nd


### Credits
* This issue was reported by NitroHex Security LLC (finder)


## SAML token restrictions not enforced for SamlToken policies without a security binding ## { #CVE-2026-141273 }

CVE-2026-141273 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-141273) [\[CVE json\]](./CVE-2026-141273.cve.json) [\[OSV json\]](./CVE-2026-141273.osv.json)



_Last updated: 2026-12-14T12:31:00.552Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

When a SOAP endpoint’s WS-SecurityPolicy contains a SamlToken assertion but no Transport, Symmetric or Asymmetric binding, Apache CXF validates the SAML assertion without applying the configured audience restriction checks, the SAML OneTimeUse replay cache, or certificate revocation checking. As a result, a validly signed SAML assertion issued by a trusted issuer for a different service is accepted, and its subject becomes the authenticated caller. This happens in the default configuration, and explicitly setting security.audience-restrictions does not prevent it.<br>Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.

### References
* https://github.com/apache/cxf/commit/96973d0e3fcab2b64a64181ee251a1d3627a1f2c
* https://lists.apache.org/thread.html/p0txr4kgnfb3ckz4rdoqh3g7orrrqwy2


### Credits
* This issue was reported by NitroHex Security LLC (finder)


## JMS StreamMessage deserialization bypasses the allowObjectMessages restriction ## { #CVE-2026-135912 }

CVE-2026-135912 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135912) [\[CVE json\]](./CVE-2026-135912.cve.json) [\[OSV json\]](./CVE-2026-135912.osv.json)



_Last updated: 2026-12-14T11:32:48.013Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

Apache CXF’s JMS transport refuses inbound ObjectMessages unless allowObjectMessages is enabled, but it always read inbound StreamMessages with StreamMessage.readObject(). With JMS providers whose StreamMessage implementation can decode serialized Java objects, such as the RabbitMQ JMS client in its default configuration, an attacker who can publish messages to a destination consumed by a CXF JMS endpoint or client can trigger Java deserialization, even when allowObjectMessages is disabled. This happens before CXF’s security interceptors run. It may lead to remote code execution if a suitable gadget chain is on the classpath. Providers that limit StreamMessage to the primitive types the JMS specification allows are not affected. Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.

### References
* https://github.com/apache/cxf/commit/bfb81ca9f977f5ba8d63fdb94d3812730d257c4b
* https://lists.apache.org/thread.html/5hv4h87ym0f9c3mx4gksk2obkpfob6m6


### Credits
* This issue was reported by whwlsfb (finder)


## Denial of service via oversized sequence length in the CORBA binding ## { #CVE-2026-130642 }

CVE-2026-130642 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130642) [\[CVE json\]](./CVE-2026-130642.cve.json) [\[OSV json\]](./CVE-2026-130642.osv.json)



_Last updated: 2026-12-14T12:20:38.289Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

The CORBA binding read the length of a CORBA sequence from the incoming message and allocated memory for it before reading any of the data, without checking it against the sequence’s declared bound. An unauthenticated attacker could send a small request declaring a very large sequence, causing the server to allocate large amounts of memory and potentially exhausting the heap and making the service unavailable. A malicious server could do the same to a CXF CORBA client. Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.

### References
* https://github.com/apache/cxf/commit/667bbbb325043a29914ec27a5bbaf7fb9487f874
* https://lists.apache.org/thread.html/k5kcytds1hm4flplc5rzlyg03qqjodks


### Credits
* This issue was found using Claude agents to study the security of open-source projects (finder)


## Denial of service via oversized SOAP-encoded array in the Aegis databinding ## { #CVE-2026-130013 }

CVE-2026-130013 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130013) [\[CVE json\]](./CVE-2026-130013.cve.json) [\[OSV json\]](./CVE-2026-130013.osv.json)



_Last updated: 2026-12-14T12:20:16.993Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

<p>In Apache CXF, the Aegis databinding created SOAP-encoded arrays at the size declared in the message’s arrayType attribute, regardless of how many elements the message actually contained. An unauthenticated attacker could send a small request declaring a very large array, causing the server to allocate large amounts of memory. A few such requests could exhaust the heap and make the service unavailable, and on JVMs configured to exit on OutOfMemoryError a single request could terminate the process. Only services using the Aegis databinding with the SOAP 1.1 encoded type mapping (RPC/encoded) are affected.<br><br>Users are recommended to upgrade to versions 4.2.5 or 4.1.0 or 3.6.14, which limits the declared size of each array and the total declared size of all arrays in a message to 1,000,000 elements by default. The limits can be changed with the org.apache.cxf.aegis.encoded.maxArrayElements and org.apache.cxf.aegis.encoded.maxTotalArrayElements properties.</p>

### References
* https://github.com/apache/cxf/commit/1f94c64f7a4417bfd8679ca7695d50a8f66121e0
* https://lists.apache.org/thread.html/fndpzm48j7hmyv5symymf74618otrg32


### Credits
* This issue was found using Claude agents to study the security of open-source projects (finder)


## Denial of service via long MIME boundary in multipart messages ## { #CVE-2026-126696 }

CVE-2026-126696 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-126696) [\[CVE json\]](./CVE-2026-126696.cve.json) [\[OSV json\]](./CVE-2026-126696.osv.json)



_Last updated: 2026-12-14T12:19:45.617Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

<p>When Apache CXF reads a multipart message, such as a SOAP message with attachments or an MTOM message, it searches the body for the MIME boundary named in the message. The time this search takes grows with the length of the boundary multiplied by the size of the body. CXF did not limit the boundary’s length, so an unauthenticated attacker could choose a very long boundary and send a large body built to defeat the search, using a lot of CPU time per request. A few such requests sent in parallel could make the service unavailable. CXF clients that read multipart responses are affected in the same way if the server is malicious.&nbsp;<span>Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.</span></p>

### References
* https://github.com/apache/cxf/commit/41752358c96ab98b1c24f4f5ac63ff0ef0320cd9
* https://lists.apache.org/thread/qxhp24gtnbwqkbmn14ywhkrd7skwflz5


### Credits
* This issue was found by Claude agents to study the security of open-source projects (finder)


## ClaimsAuthorizingInterceptor may skip @Claim requirements ## { #CVE-2026-123795 }

CVE-2026-123795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-123795) [\[CVE json\]](./CVE-2026-123795.cve.json) [\[OSV json\]](./CVE-2026-123795.osv.json)



_Last updated: 2026-12-14T12:19:20.589Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

In Apache CXF, ClaimsAuthorizingInterceptor stored @Claim rules by method name only, and recorded an empty rule for every method without a @Claim annotation. As a result, an unannotated overload could remove the claim requirements of an annotated method with the same name, and @Claim annotations declared on interfaces were ignored, allowing any authenticated caller to invoke the protected method regardless of their claims. Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.

### References
* https://github.com/apache/cxf/commit/7816e8e7022fb1a56f382e06fdcce9069797ef7c
* https://lists.apache.org/thread.html/f3rc6mg9jt6fl3o4jg5c85424fvt4fjz


## OAuthScopesFilter can apply the wrong @Scopes rule to overloaded or overridden methods ## { #CVE-2026-123794 }

CVE-2026-123794 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-123794) [\[CVE json\]](./CVE-2026-123794.cve.json) [\[OSV json\]](./CVE-2026-123794.osv.json)



_Last updated: 2026-12-14T11:31:53.248Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

In Apache CXF, OAuthScopesFilter stored @Scopes rules by method name only, so overloaded or overridden JAX-RS resource methods could share one rule. As a result, a method requiring a privileged scope could be invoked with a token holding only a weaker scope. Users are recommended to upgrade to 4.2.5, 4.1.10 or 3.6.14, which fix the issue.

### References
* https://github.com/apache/cxf/commit/832021f8e623721ec9e17e522f173fc915a366ee
* https://lists.apache.org/thread.html/99y7v4vdjthvqq75n1m131cz3o2klg32


### Credits
* Abhishek Kushwaha(abhishekkushwaha4u) (finder)


## JSONP callback parameter allows injection of attacker-controlled script ## { #CVE-2026-118950 }

CVE-2026-118950 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118950) [\[CVE json\]](./CVE-2026-118950.cve.json) [\[OSV json\]](./CVE-2026-118950.osv.json)



_Last updated: 2026-12-14T12:27:00.499Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.5
* Apache CXF from 4.0.0 before 4.1.10
* Apache CXF before 3.6.14


### Description

<pre><code>The JSONP support in Apache CXF's JAX-RS providers (JsonpInInterceptor, JsonpPreStreamInterceptor and JsonpJaxrsWriterInterceptor) does not validate the callback name taken from the "_jsonp" query parameter. The value is written verbatim at the start of the response, which is served as JavaScript from the service's own origin.<br><br>An attacker who can get a victim to load such a URL can inject arbitrary JavaScript into the response, for example:<br><br>  GET /service/books/123?_jsonp=alert(document.domain)//<br><br>This can be used to get around a Content Security Policy that allows scripts from the service's origin (script-src 'self') when combined with an HTML injection on that origin, or to mount Reflected File Download attacks. Only deployments that have registered the JSONP interceptors are affected. They are not enabled by default.<br><br>Users are recommended to upgrade to versions 4.2.5 or 4.1.10 or 3.6.14, which fix this issue.</code></pre>

### References
* https://github.com/apache/cxf/commit/ea2c3ee57ceef29c6d79d609009cc153522e9136
* https://lists.apache.org/thread.html/p88gg8sg17hoh14mfk1ohpr68c7x7283


### Credits
* This issue was independently found by Naveed Khan (independent security researcher) and Claude agents to study the security of open-source projects (finder)


## Prevent unbounded XML document size in StaxUtils by adding default element and character limits ## { #CVE-2026-108039 }

CVE-2026-108039 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-108039) [\[CVE json\]](./CVE-2026-108039.cve.json) [\[OSV json\]](./CVE-2026-108039.osv.json)



_Last updated: 2026-10-09T10:22:34.187Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

By default, StaxUtils placed no limit on the total number of elements or the total number of characters in an XML document. A very large request could therefore use a lot of memory and CPU during parsing, especially where CXF builds a DOM from the input (for example SAAJ or WS-Security), and could cause a denial of service when no request size limit was configured. Both limits now have defaults: the maximum element count is 100 × maxChildElements (5,000,000 by default), and the maximum document size is 256M characters. Applications that process larger documents can raise the limits with the org.apache.cxf.stax.maxElementCount and org.apache.cxf.stax.maxXMLCharacters properties.<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/ms2gbpof609o0v1bjlzb1rn7fwh61l1j


### Credits
* Wanxin Yin (yaklang.io) <yhellow123456@gmail.com> (finder)


## The Netty HTTP client transport does not perform TLS hostname verification. ## { #CVE-2026-107938 }

CVE-2026-107938 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107938) [\[CVE json\]](./CVE-2026-107938.cve.json) [\[OSV json\]](./CVE-2026-107938.osv.json)



_Last updated: 2026-10-09T10:20:10.058Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

In Apache CXF, the Netty-based HTTP client transport (<code>cxf-rt-transports-http-netty-client</code>) did not verify that the hostname in the server’s TLS certificate matched the host being called. This applied over both HTTP/1.1 and HTTP/2, even when <code>disableCNCheck</code> was left at its default value of <code>false</code>. The certificate chain was validated against the configured trust store, but the endpoint’s identity was not. A network attacker able to intercept traffic could present any certificate trusted by the client, such as a publicly issued certificate for a domain they control, and impersonate the target service. They could then read or modify the exchanged messages, including credentials.&nbsp;<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/ljsjsq1foyjy1v5o22oncw80twx7k2tc


### Credits
* This issue was found using Claude agents to study the security of open-source projects (finder)


## The attachment header size and count limits can be bypassed, which allows denial of service through memory exhaustion. ## { #CVE-2026-107937 }

CVE-2026-107937 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107937) [\[CVE json\]](./CVE-2026-107937.cve.json) [\[OSV json\]](./CVE-2026-107937.osv.json)



_Last updated: 2026-10-09T10:19:52.285Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

In Apache CXF, the parser for multipart/MTOM attachment part headers did not fully enforce the configured <code>attachment-max-header-size</code> (default 300 characters) and <code>attachment-headers-max-count</code> (default 500) limits. The size limit was applied only to each physical line, not to a header value built from continuation lines or to the combined values of a repeated header. The count limit was checked against the number of distinct header names, not the total number of header lines. A remote, unauthenticated attacker could send a multipart request with very large folded or repeated part headers. The server would then allocate memory without bound, causing a denial of service.&nbsp;<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/x9twtpv3d04qj83t6w9xkh9y2q28zztj


### Credits
* This issue was found using Claude agents to study the security of open-source projects and independently by Mike Read (github.com/Michael-JRead) (finder)


## XML Signature wrapping in JAX-RS XML Security ## { #CVE-2026-100227 }

CVE-2026-100227 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-100227) [\[CVE json\]](./CVE-2026-100227.cve.json) [\[OSV json\]](./CVE-2026-100227.osv.json)



_Last updated: 2026-10-09T10:19:39.573Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

Improper Verification of Cryptographic Signature vulnerability in Apache CXF's JAX-RS XML Security module. The JAX-RS XML Signature interceptors (XmlSigInHandler, XmlSigInInterceptor and the streaming XmlSecInInterceptor) did not ensure that the XML passed to the application was covered by the signature. An attacker with any document signed by a trusted key could wrap it in unsigned content, which the application would then treat as signed.<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/pst2oopnwt2rwhvkvmt5gdgwn36kq05m


### Credits
* This issue was found using Claude agents to study the security of open-source projects and independently by Guanping Zhang (finder)


## STSTokenValidator can accept untrusted SAML assertions because it shares validation state between requests ## { #CVE-2026-97791 }

CVE-2026-97791 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97791) [\[CVE json\]](./CVE-2026-97791.cve.json) [\[OSV json\]](./CVE-2026-97791.osv.json)



_Last updated: 2026-10-09T10:19:25.091Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

In Apache CXF, <code>STSTokenValidator</code> checks whether a SAML assertion is signed by a trusted certificate before deciding to send it to the STS. That result was stored in one object shared by all requests, so one request could read another's result. A remote, unauthenticated attacker could send a forged assertion signed with an untrusted certificate while legitimate requests were being processed, and it could be accepted as trusted without ever reaching the STS. Only services that use <code>STSTokenValidator</code> to validate SAML tokens without <code>alwaysValidateToSts</code> set are affected.&nbsp;<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/ssdr417qgms9fjl0m8802xd8170wnk1l


### Credits
* MopMonk-AI (finder)


## Authentication bypass via weak cache keys for validated STS tokens ## { #CVE-2026-97468 }

CVE-2026-97468 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-97468) [\[CVE json\]](./CVE-2026-97468.cve.json) [\[OSV json\]](./CVE-2026-97468.osv.json)



_Last updated: 2026-10-09T10:18:55.407Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

Apache CXF's STSTokenValidator and Security Token Service (STS) cached validated security tokens under a non-cryptographic 32-bit hash of the token (Java <code>Arrays.hashCode</code>/<code>hashCode()</code>), and treated a cache hit as proof that the presented token had already been validated. An attacker could craft a token (for example a UsernameToken or a self-signed SAML Assertion) whose hash collides with a cached entry. The token would then be accepted without password validation, signature trust verification or a call to the STS. This could let the attacker authenticate as another user and, through STS token validation or renewal, obtain STS-signed tokens for that identity.<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/qthbnsyhqsxhl9p2h9v5dg4mnwv1b9r6


### Credits
* MopMonk-AI (finder)


## FIQL Query Parser Denial of Service ## { #CVE-2026-86463 }

CVE-2026-86463 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-86463) [\[CVE json\]](./CVE-2026-86463.cve.json) [\[OSV json\]](./CVE-2026-86463.osv.json)



_Last updated: 2026-10-09T10:18:40.606Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

Apache CXF's FIQL query parser has a vulnerability in how it searches for operators in query expressions. The search pattern can get stuck trying many combinations when it encounters a long string without an operator, causing the parser to consume excessive CPU time. An attacker can send a crafted query to make the server use up CPU resources, potentially slowing down or stopping other requests. The fix was to limit FIQL expressions to 4 KiB by default, preventing attackers from sending extremely long inputs while still allowing normal queries.<br><br><div>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.</div>

### References
* https://lists.apache.org/thread.html/mv5qfmd27gkbvt3k6by9db5bolrsbgy1


### Credits
* Mike Read (github.com/Michael-JRead) (finder)


## OIDC RP Open Redirect ## { #CVE-2026-79650 }

CVE-2026-79650 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79650) [\[CVE json\]](./CVE-2026-79650.cve.json) [\[OSV json\]](./CVE-2026-79650.osv.json)



_Last updated: 2026-10-09T10:18:20.747Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

<p>Apache CXF’s OIDC relying-party component could redirect users to an attacker-controlled URL after successful authentication.&nbsp;<span>The issue occurs because attacker-controlled </span><code>state</code><span> parameters are preserved and later used as redirect targets without validating that the final decoded URI belongs to the RP’s origin. Both directly encoded and double-encoded external URLs can trigger the issue, depending on which validation path is used.&nbsp;</span><span>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.</span></p>

### References
* https://lists.apache.org/thread.html/xj0x1r617j1z8jtyypngvwhckb3o205h


### Credits
* Guanping Zhang reported this vulnerability (finder)


## Unbounded DEFLATE Decompression in CXF JOSE/JWE and SAML Processing (Decompression Bomb) ## { #CVE-2026-78384 }

CVE-2026-78384 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78384) [\[CVE json\]](./CVE-2026-78384.cve.json) [\[OSV json\]](./CVE-2026-78384.osv.json)



_Last updated: 2026-10-09T10:17:59.477Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

CompressionUtils.inflate() decompressed attacker-controlled DEFLATE data with no output-size cap. A small (~KB) crafted payload could expand to gigabytes on the heap. Reachable via JWE decryption when zip=DEF (e.g. JoseSessionTokenProvider with RSA-OAEP key wrap) and via SAML redirect/POST binding token inflation — in both cases decompression happens before/independent of trust validation.<br><br>Fix: Added a configurable maximum inflated-size cap (default 10 MiB, org.apache.cxf.compression-max-inflated-size system property) to CompressionUtils.inflate(); aborts with DataFormatException once exceeded.<br>Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread.html/xoh63rlxn0m9koft5j4jxrfd0hf81v3q


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## JPA authorization-code consume is non-atomic ## { #CVE-2026-73179 }

CVE-2026-73179 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-73179) [\[CVE json\]](./CVE-2026-73179.cve.json) [\[OSV json\]](./CVE-2026-73179.osv.json)



_Last updated: 2026-10-09T10:17:39.708Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

Improper enforcement of single-use authorization code semantics in the JPA OAuth2 authorization code grant provider in Apache CXFallows a remote attacker to obtain multiple valid access tokens from a single authorization code via concurrent token exchange requests that race the non-atomic find-then-delete operation against a shared relational database under READ_COMMITTED isolation. Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fixes this issue.

### References
* https://lists.apache.org/thread.html/6msbm601o6ogfgdzdbtbrmgspmz50nxk


### Credits
* Guanping Zhang reported this vulnerability (finder)


## Inoperative max_age authentication-freshness check in OidcClientCodeRequestFilter ## { #CVE-2026-71575 }

CVE-2026-71575 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71575) [\[CVE json\]](./CVE-2026-71575.cve.json) [\[OSV json\]](./CVE-2026-71575.osv.json)



_Last updated: 2026-10-09T10:17:17.235Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.4
* Apache CXF from 4.0.0 before 4.1.9
* Apache CXF before 3.6.13


### Description

The max_age authentication-freshness check in OidcClientCodeRequestFilter was inoperative due to a milliseconds/seconds unit mismatch and an inverted comparison polarity. Any relying party using setMaxAgeOffset to enforce re-authentication would silently accept sessions of any age, bypassing step-up authentication policies. Users are recommended to upgrade to versions 4.2.4 or 4.1.9 or 3.6.13, which fix this issue.

### References
* https://lists.apache.org/thread/p1r9t4xl8ny7rg8wmj8nrygx35ds6vcs


### Credits
* Guanping Zhang reported this vulnerability (finder)


## Revocation bypass in DefaultEncryptingOAuthDataProvider ## { #CVE-2026-68481 }

CVE-2026-68481 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68481) [\[CVE json\]](./CVE-2026-68481.cve.json) [\[OSV json\]](./CVE-2026-68481.osv.json)



_Last updated: 2026-08-06T11:22:36.450Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

In Apache CXF's DefaultEncryptingOAuthDataProvider, revoked access tokens still decrypt successfully, and TokenIntrospectionService reports active:true. The same applies to refresh tokens. This violates the RFC stipulations that 'The authorization server MUST invalidate the token.' and 'introspection of a revoked token MUST return {"active":false}'. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/88c0h10yjb2b8201o1km3st71fs2zw2b


### Credits
* Guanping Zhang reported this vulnerability (finder)


## DefaultEncryptingCodeDataProvider allows unlimited authorization code replay ## { #CVE-2026-68079 }

CVE-2026-68079 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-68079) [\[CVE json\]](./CVE-2026-68079.cve.json) [\[OSV json\]](./CVE-2026-68079.osv.json)



_Last updated: 2026-08-06T11:22:56.675Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

In Apache CXF's DefaultEncryptingCodeDataProvider,&nbsp;a captured authorization code can be redeemed an unlimited number of times due to a flaw in the implementation of the&nbsp;removeCodeGrant functionality. This violates the RFC requirement that&nbsp;"The authorization code MUST NOT be used more than once." Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/6m06gdqz4rxhy9g90qz9lyqx2gqmf13o


### Credits
* Guanping Zhang reported this vulnerability (finder)


## Unsafe deserialization of inbound JMS ObjectMessage ## { #CVE-2026-66909 }

CVE-2026-66909 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66909) [\[CVE json\]](./CVE-2026-66909.cve.json) [\[OSV json\]](./CVE-2026-66909.osv.json)



_Last updated: 2026-08-06T10:23:22.148Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

<span style="background-color: rgb(252, 252, 251);">Apache CXF's JMS transport deserializes the body of any inbound </span><code>JMS ObjectMessage</code><span style="background-color: rgb(252, 252, 251);">&nbsp;using native Java deserialization, with no type restrictions in place. An</span><span style="background-color: rgb(252, 252, 251);">y attacker able to place a message on the service's JMS destination can submit a malicious serialized object, leading to denial of service or, if a suitable gadget class is on </span><span style="background-color: rgb(252, 252, 251);">the </span><span style="background-color: rgb(252, 252, 251);">classpath, </span><span style="background-color: rgb(252, 252, 251);">remote </span><span style="background-color: rgb(252, 252, 251);">code </span><span style="background-color: rgb(252, 252, 251);">execution. </span><span style="background-color: rgb(252, 252, 251);">The </span><span style="background-color: rgb(252, 252, 251);">fix </span><span style="background-color: rgb(252, 252, 251);">disables </span><span style="background-color: rgb(252, 252, 251);"><code>ObjectMessage</code></span><span style="background-color: rgb(252, 252, 251);">&nbsp;deserialization </span><span style="background-color: rgb(252, 252, 251);">by </span><span style="background-color: rgb(252, 252, 251);">default, </span><span style="background-color: rgb(252, 252, 251);">with </span><span style="background-color: rgb(252, 252, 251);">a </span><span style="background-color: rgb(252, 252, 251);">configuration </span><span style="background-color: rgb(252, 252, 251);">switch </span><span style="background-color: rgb(252, 252, 251);">to </span><span style="background-color: rgb(252, 252, 251);">re-enable </span><span style="background-color: rgb(252, 252, 251);">it </span><span style="background-color: rgb(252, 252, 251);">if </span><span style="background-color: rgb(252, 252, 251);">needed.&nbsp;</span>Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/lr5d4tg6tf7j29jmw8wt242oowonjqpx


### Credits
* Reported by n0mi1k (finder)


## Self-issued ID token claims validation skipped ## { #CVE-2026-65583 }

CVE-2026-65583 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65583) [\[CVE json\]](./CVE-2026-65583.cve.json) [\[OSV json\]](./CVE-2026-65583.osv.json)



_Last updated: 2026-08-06T11:23:16.168Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

Apache CXF’s OIDC relying-party token validation could accept self-issued ID tokens without enforcing required claim checks (issuer/subject/audience/time and sub_jwk binding), enabling authentication bypass with crafted tokens. However, note that self-issued ID tokens are not accepted by default in the validator. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fixes this issue.

### References
* https://lists.apache.org/thread/fzj8yzgfl53gclxrcdrnrx3grcpkq51j


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## XXE via WSDL/XSD import parsing ## { #CVE-2026-65432 }

CVE-2026-65432 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-65432) [\[CVE json\]](./CVE-2026-65432.cve.json) [\[OSV json\]](./CVE-2026-65432.osv.json)



_Last updated: 2026-08-06T10:26:07.597Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

<span style="background-color: rgb(253, 253, 252);">Apache CXF reads a top-level WSDL through its hardened </span><code>StaxUtils</code><span style="background-color: rgb(253, 253, 252);">&nbsp;path, which disables XML DTDs and external entities. However, any </span><code>&lt;wsdl:import&gt;</code><span style="background-color: rgb(253, 253, 252);">&nbsp;or </span><code>&lt;xsd:import&gt;</code><span style="background-color: rgb(253, 253, 252);">&nbsp;referenced from that top-level WSDL is handed off to WSDL4J, which does </span><strong>not</strong><span style="background-color: rgb(253, 253, 252);">&nbsp;disable </span><span style="background-color: rgb(253, 253, 252);">DOCTYPE </span><span style="background-color: rgb(253, 253, 252);">declarations </span><span style="background-color: rgb(253, 253, 252);">or </span><span style="background-color: rgb(253, 253, 252);">external </span><span style="background-color: rgb(253, 253, 252);">entities. </span><span style="background-color: rgb(253, 253, 252);">As </span><span style="background-color: rgb(253, 253, 252);">a </span><span style="background-color: rgb(253, 253, 252);">result, </span><span style="background-color: rgb(253, 253, 252);">the </span><span style="background-color: rgb(253, 253, 252);">protections </span><span style="background-color: rgb(253, 253, 252);">applied </span><span style="background-color: rgb(253, 253, 252);">to </span><span style="background-color: rgb(253, 253, 252);">the </span><span style="background-color: rgb(253, 253, 252);">top-level </span><span style="background-color: rgb(253, 253, 252);">document </span><span style="background-color: rgb(253, 253, 252);">do </span><span style="background-color: rgb(253, 253, 252);">not </span><span style="background-color: rgb(253, 253, 252);">extend </span><span style="background-color: rgb(253, 253, 252);">to </span><span style="background-color: rgb(253, 253, 252);">imported </span><span style="background-color: rgb(253, 253, 252);">documents, </span><span style="background-color: rgb(253, 253, 252);">leaving </span><span style="background-color: rgb(253, 253, 252);">imported </span><span style="background-color: rgb(253, 253, 252);">WSDL/XSD </span><span style="background-color: rgb(253, 253, 252);">content </span><span style="background-color: rgb(253, 253, 252);">vulnerable </span><span style="background-color: rgb(253, 253, 252);">to </span><span style="background-color: rgb(253, 253, 252);">XML </span><span style="background-color: rgb(253, 253, 252);">External </span><span style="background-color: rgb(253, 253, 252);">Entity </span><span style="background-color: rgb(253, 253, 252);">(XXE) </span><span style="background-color: rgb(253, 253, 252);">attacks.&nbsp;</span>Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/5qs207krzg51jl3zs3cvnl5lt9njp8c3


### Credits
* Reported by n0mi1k (finder)


## Denial of service via message header attachments ## { #CVE-2026-64958 }

CVE-2026-64958 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-64958) [\[CVE json\]](./CVE-2026-64958.cve.json) [\[OSV json\]](./CVE-2026-64958.osv.json)



_Last updated: 2026-08-06T10:13:02.649Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

An incomplete fix for&nbsp;CVE-2026-50645 means that it is still possible to perform a denial of service attack on Apache CXF by sending a message with many attachment headers. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/trsnkxc2f21585zlt819blvchgl6oykb


### Credits
* Markus Vogl, RISE GmbH (finder)


## JwtRequestCodeFilter silently overrides outer PKCE and nonce parameters ## { #CVE-2026-63687 }

CVE-2026-63687 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63687) [\[CVE json\]](./CVE-2026-63687.cve.json) [\[OSV json\]](./CVE-2026-63687.osv.json)



_Last updated: 2026-08-06T11:23:42.840Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

Apache CXF's JwtRequestCodeFilter copies all claims from a signed request JWT into the authorization parameter map without excluding security-sensitive parameters. A client that can produce a validly-signed request JWT (e.g., one whose client_secret is known or compromised) can thereby substitute the code_challenge, code_challenge_method, nonce, and state values that were set in the outer HTTP request, undermining PKCE integrity and OpenID Connect replay protection. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/drcq4chmt0btx86f17o47j17r378hzpw


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## OAuth2 Dynamic Client Registration Scope Self-Escalation ## { #CVE-2026-61466 }

CVE-2026-61466 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-61466) [\[CVE json\]](./CVE-2026-61466.cve.json) [\[OSV json\]](./CVE-2026-61466.osv.json)



_Last updated: 2026-08-06T11:24:26.209Z_

### Affected

* Apache CXF before 3.6.12
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF from 4.2.0 before 4.2.3


### Description

<p>In Apache CXF's OAuth2 Dynamic Client Registration endpoint, the authorization server accepts and stores the `scope` value supplied in the client registration request verbatim, without validating it against an AS-defined allowlist. This could lead to a client self-assigning privileged scopes at registration time. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.</p>

### References
* https://lists.apache.org/thread/2l1r16g79tpxd7fzrzr2q9oscwrjgljs


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## No default restriction on the amount of form parameters per message ## { #CVE-2026-57819 }

CVE-2026-57819 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-57819) [\[CVE json\]](./CVE-2026-57819.cve.json) [\[OSV json\]](./CVE-2026-57819.osv.json)



_Last updated: 2026-08-06T10:12:25.051Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

Apache CXF allows to set a limit on the number of form parameters in a JAX-RS message via the "maxFormParameterCount" configuration option. However, no default limit is set which may lead to denial of service attacks when processing&nbsp; requests with very large numbers of form parameters. Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue by using a default limit of 500 parameters.

### References
* https://lists.apache.org/thread/2n14mk01bjc3lrsyhzrkwy8h86289mov


## OAuth2 Authorization Code Replay via TOCTOU in JCacheCodeDataProvider ## { #CVE-2026-57818 }

CVE-2026-57818 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-57818) [\[CVE json\]](./CVE-2026-57818.cve.json) [\[OSV json\]](./CVE-2026-57818.osv.json)



_Last updated: 2026-08-06T11:24:52.308Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

A race condition in JCacheCodeDataProvider allows an attacker to redeem a single authorization code multiple times via concurrent requests, resulting in the issuance of multiple distinct, valid access tokens. Users are recommended to upgrade to versions 4.2.3, 4.1.8 or 3.6.12, which fix this issue.<br>

### References
* https://lists.apache.org/thread/7q08mz8bcbosp25wok7gr537zlp15mfz


### Credits
* Guanping Zhang reported this vulnerability (finder)


## The authorization code hash (c_hash) is not enforced for the hybrid OIDC flow ## { #CVE-2026-57817 }

CVE-2026-57817 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-57817) [\[CVE json\]](./CVE-2026-57817.cve.json) [\[OSV json\]](./CVE-2026-57817.osv.json)



_Last updated: 2026-08-06T10:24:04.605Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

The OpenID Connect Core 1.0 specification mandates that the RP MUST validate the `c_hash` parameter when operating in the Hybrid Flow.&nbsp;If an Apache CXF RP is integrated with a non-compliant or misconfigured Identity Provider (IdP) that omits the `c_hash`, the RP becomes vulnerable to Authorization Code Substitution/Injection attacks.&nbsp;Users are recommended to upgrade to versions 4.2.3 or 4.1.8 or 3.6.12, which fix this issue.

### References
* https://lists.apache.org/thread/pj63c3pf7kkp1xhr53do704fwj3t3htn


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## Denial of Service attack via large attachments ## { #CVE-2026-54225 }

CVE-2026-54225 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-54225) [\[CVE json\]](./CVE-2026-54225.cve.json) [\[OSV json\]](./CVE-2026-54225.osv.json)



_Last updated: 2026-08-06T10:11:39.713Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.3
* Apache CXF from 4.0.0 before 4.1.8
* Apache CXF before 3.6.12


### Description

Apache CXF allows to control the maximum attachment size via the&nbsp;"attachment-max-size". Prior to Apache CXF 4.2.3 and 4.1.8 and 3.6.12, there was no default placed on this size, meaning that a denial of service attack is possible if the user doesn't explicitly set the limit. Users should update to Apache CXF 4.2.3 or 4.1.8 or 3.6.12 which fixes this problem by imposing a default attachment size limit of 50mb.

### References
* https://lists.apache.org/thread/h2bjqm6g58z0j6893qzh728kdtk1byfy


## No restriction on attachment headers per message ## { #CVE-2026-50645 }

CVE-2026-50645 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50645) [\[CVE json\]](./CVE-2026-50645.cve.json) [\[OSV json\]](./CVE-2026-50645.osv.json)



_Last updated: 2026-08-07T11:18:25.630Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

There is no restriction on the amount of attachment headers that a message can contain when being deserialized by Apache CXF, which can lead to uncontrolled resource consumption or a denial of service attack.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fix this issue by imposing a maximum default of 500 attachments per message.<br><br>

### References
* https://lists.apache.org/thread/24zb7cqcvykhwm0j797dmdq25s61mj93


## WS JSON request filter trusts metadata from an unvalidated first signature entry ## { #CVE-2026-50634 }

CVE-2026-50634 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50634) [\[CVE json\]](./CVE-2026-50634.cve.json) [\[OSV json\]](./CVE-2026-50634.osv.json)



_Last updated: 2026-06-25T06:51:16.599Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A vulnerability in Apache CXF's&nbsp;JwsJsonContainerRequestFilter can be exploited to cause&nbsp;CXF to process metadata that was not authenticated by the accepted signature.&nbsp;This can bypass the application's assumption<br>
that accepted `Content-Type` or protected HTTP-header metadata came from a verified signature entry, and may steer downstream JAX-RS entity parsing or signed-header consistency checks. Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fix this issue.<br><br>

### References
* https://lists.apache.org/thread/9nfwh9d3m4kznxrk1mz98hl0jml18k0p


### Credits
* Mitchell Benjamin / Revamp Studio. (finder)


## JNDI Injection vulnerability in DispatchMDBMessageListenerImpl ## { #CVE-2026-50633 }

CVE-2026-50633 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50633) [\[CVE json\]](./CVE-2026-50633.cve.json) [\[OSV json\]](./CVE-2026-50633.osv.json)



_Last updated: 2026-06-25T06:49:37.691Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A JNDI Injection vulnerability has been discovered in Apache CXF's JCA integration module, which can allow for code execution, if an attacker is able to manipulate the JCA deployment descriptor (ra.xml) or runtime activation parameters.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.

### References
* https://lists.apache.org/thread/1czhgovkgzdkyp3t61wthn0foogh2grf


### Credits
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)


## JNDI Injection Vulnerability in JMSConfigFactory ## { #CVE-2026-50632 }

CVE-2026-50632 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50632) [\[CVE json\]](./CVE-2026-50632.cve.json) [\[OSV json\]](./CVE-2026-50632.osv.json)



_Last updated: 2026-06-25T06:47:58.029Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A further incomplete fix for&nbsp;a previous advisory CVE-2026-44417&nbsp;(Untrusted JMS configuration can lead to RCE) for Apache CXF has been identified, which can allow code execution capabilities, if untrusted users are allowed to configure JMS for Apache CXF. Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue. <br>

### References
* https://lists.apache.org/thread/740ghch5z5y675cn2kzgtyo5k37n6qcw


### Credits
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)


## OAuth2: TOCTOU Race Condition in Refresh Token Processing ## { #CVE-2026-50631 }

CVE-2026-50631 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50631) [\[CVE json\]](./CVE-2026-50631.cve.json) [\[OSV json\]](./CVE-2026-50631.osv.json)



_Last updated: 2026-06-25T06:40:52.934Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A race condition in AbstractOAuthDataProvider allows concurrent requests using the same Refresh Token to bypass single-use semantics and generate multiple valid Access Tokens, when 'recycleRefreshTokens' is set to false. A leaked refresh token can be replayed concurrently by multiple attackers or threads.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br>

### References
* https://lists.apache.org/thread/s83t3x4r626o9h8rt0ryr1w7w53l1vv8


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## OAuth2: HTTP Response Splitting via WWW-Authenticate Realm Injection ## { #CVE-2026-50630 }

CVE-2026-50630 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50630) [\[CVE json\]](./CVE-2026-50630.cve.json) [\[OSV json\]](./CVE-2026-50630.osv.json)



_Last updated: 2026-06-25T06:42:38.758Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A CRLF injection vulnerability exists in the OAuth2 AuthorizationUtils class. When constructing the WWW-Authenticate response header, the 'realm' parameter is concatenated without sanitizing Carriage Return (CR) and Line Feed (LF) characters. If an attacker can control the realm value, they can inject arbitrary HTTP headers or split the HTTP response entirely.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br>

### References
* https://lists.apache.org/thread/bt7vnjzzkpd6vdhkxv103poor1jy5trm


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## OAuth2: Log Injection via Unsanitized Client Identifier ## { #CVE-2026-50629 }

CVE-2026-50629 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50629) [\[CVE json\]](./CVE-2026-50629.cve.json) [\[OSV json\]](./CVE-2026-50629.osv.json)



_Last updated: 2026-06-25T06:43:46.623Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

The 'clientId' parameter from incoming HTTP requests is directly concatenated into OAuth2 server log warning messages without sanitizing control characters. This allows an attacker to inject arbitrary content, including fake log entries, into the server's log files.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br>

### References
* https://lists.apache.org/thread/xw95po30p8th58ms1no6b0f2375cql00


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## OAuth2: Inverted IP Binding Check Defeats Security Control ## { #CVE-2026-50628 }

CVE-2026-50628 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50628) [\[CVE json\]](./CVE-2026-50628.cve.json) [\[OSV json\]](./CVE-2026-50628.osv.json)



_Last updated: 2026-06-25T06:38:43.915Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

A logic error in OAuthRequestFilter rejects legitimate requests originating from the bound IP address, while blindly allowing requests from any other IP address. Enabling this<br>
security feature inadvertently creates an inverse security check.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br>

### References
* https://lists.apache.org/thread/vb3ho8lf228gh90m1fpnohf2008xrdxk


### Credits
* Guanping Zhang reported this vulnerability (finder)


## OAuth2: Missing JWT Audience and Issuer Validation in Access Token Validator ## { #CVE-2026-50627 }

CVE-2026-50627 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50627) [\[CVE json\]](./CVE-2026-50627.cve.json) [\[OSV json\]](./CVE-2026-50627.osv.json)



_Last updated: 2026-06-25T06:36:34.767Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

The JwtAccessTokenValidator class in Apache CXF fails to validate the 'aud' (Audience) claims of incoming JWT access tokens. This allows a JWT issued for one Resource Server to be successfully replayed against a completely different Resource Server, leading to Token Confusion/Routing attacks.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br>

### References
* https://lists.apache.org/thread/0jfzz9q992957b99tw7hodcqjfyxwb1m


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## Authentication Bypass in OAuth2 TokenIntrospectionService ## { #CVE-2026-50623 }

CVE-2026-50623 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-50623) [\[CVE json\]](./CVE-2026-50623.cve.json) [\[OSV json\]](./CVE-2026-50623.osv.json)



_Last updated: 2026-06-25T06:34:24.353Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

An authentication bypass vulnerability exists in the OAuth2 TokenIntrospectionService in Apache CXF.&nbsp;Due to a missing 'throw' keyword in the security context check, the introspection endpoint (/services/oauth2/introspect) can be accessed by any unauthenticated network attacker. However note that this is a safeguard only in the case that someone forgot to enable authentication on the service.&nbsp;Users are recommended to upgrade to version 4.2.2 or 4.1.7 or 3.6.12, which fixes this issue.<br><br>

### References
* https://lists.apache.org/thread/ydzj8m5mqmjy13xgyj9mkk9hfff63qq7


### Credits
* Guanping Zhang reported this vulnerability. (finder)


## XML External Entity (XXE) Injection in W3CMultiSchemaFactory and EndpointReferenceUtils ## { #CVE-2026-49875 }

CVE-2026-49875 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49875) [\[CVE json\]](./CVE-2026-49875.cve.json) [\[OSV json\]](./CVE-2026-49875.osv.json)



_Last updated: 2026-06-25T06:58:56.041Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.2
* Apache CXF from 4.0.0 before 4.1.7
* Apache CXF before 3.6.12


### Description

Apache CXF's EndpointReferenceUtils and W3CMultiSchemaFactory classes construct a SAXParserFactory without the necessary JAXP hardening configurations, enabling out-of-band (OOB) 
external entity resolution.&nbsp;Users are recommended to upgrade to versions 4.2.2 or 4.1.7 or 3.6.12, which fix this issue.<br><br>

### References
* https://lists.apache.org/thread/3kb9w5bg90xcp06fccoz9k3gpsvyy79o


### Credits
* Venkatraman Kumar (r3dw0lfsec), Securin (finder)


## LDAP Injection vulnerability in XKMS LDAP Repository ## { #CVE-2026-44930 }

CVE-2026-44930 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-44930) [\[CVE json\]](./CVE-2026-44930.cve.json) [\[OSV json\]](./CVE-2026-44930.osv.json)



_Last updated: 2026-05-22T12:16:45.335Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.1
* Apache CXF from 4.0.0 before 4.1.6
* Apache CXF before 3.6.11


### Description

An LDAP injection vulnerability in the LDAP Certificate repository of the XKMS server in Apache CXF may allow an attacker to retrieve arbitrary certificates from the repository.&nbsp;<br>Users are recommended to upgrade to versions 4.2.1, 4.1.6 or 3.6.11, which fix this issue.

### References
* https://lists.apache.org/thread/c1zqxppo1m5z3kbdhjn5p991zk09ynkh


## XXE vulnerability in WS-Transfer functionality ## { #CVE-2026-44618 }

CVE-2026-44618 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-44618) [\[CVE json\]](./CVE-2026-44618.cve.json) [\[OSV json\]](./CVE-2026-44618.osv.json)



_Last updated: 2026-05-22T12:17:12.799Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.1
* Apache CXF from 4.0.0 before 4.1.6
* Apache CXF before 3.6.11


### Description

Insecure XML parser configuration in Apache CXF's WS-Transfer module may allow attackers to perform XXE attacks.<br>Users are recommended to upgrade to versions 4.2.1, 4.1.6 or 3.6.11, which fix this issue.

### References
* https://lists.apache.org/thread/c7vb015f8ljmjl44030mn0yfq71f7sd7


### Credits
* Credit to IcySun (icysun@qq.com), 广东东方思维科技有限公司 (finder)


## Incomplete fix for CVE-2025-48913 (Untrusted JMS configuration can lead to RCE) ## { #CVE-2026-44417 }

CVE-2026-44417 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-44417) [\[CVE json\]](./CVE-2026-44417.cve.json) [\[OSV json\]](./CVE-2026-44417.osv.json)



_Last updated: 2026-05-22T12:17:23.985Z_

### Affected

* Apache CXF from 4.2.0 before 4.2.1
* Apache CXF from 4.0.0 before 4.1.6
* Apache CXF before 3.6.11


### Description

The fix for&nbsp;CVE-2025-48913: Apache CXF: Untrusted JMS configuration can lead to RCE was not complete, meaning that another path in the code might lead to code execution capabilities, if untrusted users are allowed to configure JMS for Apache CXF. <br>Users are recommended to upgrade to versions 4.2.1, 4.1.6 or 3.6.11, which fix this issue.

### References
* https://lists.apache.org/thread/bqg6gjy2cx7rfyqjxcpv3jwjvmclvz4o


### Credits
* Github / twitter - https://github.com/exploitintel / @exploit_intel (finder)


## Untrusted JMS configuration can lead to RCE ## { #CVE-2025-48913 }

CVE-2025-48913 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-48913) [\[CVE json\]](./CVE-2025-48913.cve.json) [\[OSV json\]](./CVE-2025-48913.osv.json)



_Last updated: 2025-08-08T09:21:18.803Z_

### Affected

* Apache CXF from 4.1.0 before 4.1.3
* Apache CXF from 4.0.0 before 4.0.9
* Apache CXF before 3.6.8


### Description

If untrusted users are allowed to configure JMS for Apache CXF, previously they could use RMI or LDAP URLs, potentially leading to code execution capabilities.  This interface is now restricted to reject those protocols, removing this possibility.<br><br>Users are recommended to upgrade to versions 3.6.8, 4.0.9 or 4.1.3, which fix this issue.

### References
* https://lists.apache.org/thread/f1nv488ztc0js4g5ml2v88mzkzslyh83


### Credits
* M Bhatt (r34p3r) OWASP GenAI Security Project & Blake Gatto (b1oo) Shrewd Research (finder)


## Denial of Service and sensitive data exposure in logs ## { #CVE-2025-48795 }

CVE-2025-48795 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-48795) [\[CVE json\]](./CVE-2025-48795.cve.json) [\[OSV json\]](./CVE-2025-48795.osv.json)



_Last updated: 2025-07-15T14:26:43.340Z_

### Affected

* Apache CXF from 3.5.10 before 3.5.11
* Apache CXF from 3.6.5 before 3.6.6
* Apache CXF from 4.0.6 before 4.0.7
* Apache CXF from 4.1.0 before 4.1.1


### Description

Apache CXF stores large stream based messages as temporary files on the local filesystem. A bug was introduced which means that the entire temporary file is read into memory and then logged. An attacker might be able to exploit this to cause a denial of service attack by causing an out of memory exception. In addition, it is possible to configure CXF to encrypt temporary files to prevent sensitive credentials from being cached unencrypted on the local filesystem, however this bug means that the cached files are written out to logs unencrypted.<br><br>Users are recommended to upgrade to versions 3.5.11, 3.6.6, 4.0.7 or 4.1.1, which fixes this issue.

### References
* https://lists.apache.org/thread/vo5qv02mvv5plmb6z2xf1ktjmrpv3jmn


### Credits
* MAUGIN Thomas https://github.com/Thom-x, Qlik (finder)


## Denial of Service vulnerability with temporary files ## { #CVE-2025-23184 }

CVE-2025-23184 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-23184) [\[CVE json\]](./CVE-2025-23184.cve.json) [\[OSV json\]](./CVE-2025-23184.osv.json)



_Last updated: 2025-01-21T09:35:35.654Z_

### Affected

* Apache CXF before 3.5.10
* Apache CXF from 3.6.0 before 3.6.5
* Apache CXF from 4.0.0 before 4.0.6


### Description

A potential denial of service vulnerability is present in versions of Apache CXF before&nbsp;3.5.10, 3.6.5 and 4.0.6.&nbsp;In some edge cases, the CachedOutputStream instances may not be closed and, if backed by temporary files, may fill up the file system (it applies to servers and clients).<br><br>

### References
* https://lists.apache.org/thread/lfs8l63rnctnj2skfrxyys7v8fgnt122


## Unrestricted memory consumption in CXF HTTP clients ## { #CVE-2024-41172 }

CVE-2024-41172 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-41172) [\[CVE json\]](./CVE-2024-41172.cve.json) [\[OSV json\]](./CVE-2024-41172.osv.json)



_Last updated: 2024-07-19T08:50:42.522Z_

### Affected

* Apache CXF from 3.6.0, 4.0.0 before 3.6.4, 4.0.5


### Description

In versions of Apache CXF before 3.6.4 and 4.0.5 (3.5.x and lower versions are not impacted), a CXF HTTP client conduit may prevent HTTPClient instances from being garbage collected and it is possible that memory consumption will continue to increase, eventually causing the application to run  out of memory<br>

### References
* https://lists.apache.org/thread/n2hvbrgwpdtcqdccod8by28ynnolybl6


## Apache CXF Denial of Service vulnerability in JOSE ## { #CVE-2024-32007 }

CVE-2024-32007 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-32007) [\[CVE json\]](./CVE-2024-32007.cve.json) [\[OSV json\]](./CVE-2024-32007.osv.json)



_Last updated: 2024-07-19T08:50:30.464Z_

### Affected

* Apache CXF before 4.0.5, 3.6.4, 3.5.9


### Description

An improper input validation of the&nbsp;p2c parameter in the Apache CXF JOSE code before 4.0.5, 3.6.4 and 3.5.9&nbsp;allows an attacker to perform a denial of service attack by specifying a large value for this parameter in a token.&nbsp;<br>

### References
* https://lists.apache.org/thread/stwrgsr1llb73nkl16klv9vjqgmmx633


### Credits
* Jingcheng Yang and Jianjun Chen from Sichuan University and Zhongguancun Lab. (finder)


## SSRF vulnerability via WADL stylesheet parameter ## { #CVE-2024-29736 }

CVE-2024-29736 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-29736) [\[CVE json\]](./CVE-2024-29736.cve.json) [\[OSV json\]](./CVE-2024-29736.osv.json)



_Last updated: 2024-07-19T08:50:06.520Z_

### Affected

* Apache CXF before 3.5.9, 3.6.4, 4.0.5


### Description

A SSRF vulnerability in WADL service description in versions of Apache CXF before 4.0.5, 3.6.4 and 3.5.9 allows an attacker to perform SSRF style attacks on REST webservices. The attack only applies if a custom stylesheet parameter is configured.

### References
* https://lists.apache.org/thread/4jtpsswn2r6xommol54p5mg263ysgdw2


### Credits
* Tobias S. Fink (finder)


## Apache CXF SSRF Vulnerability using the Aegis databinding ## { #CVE-2024-28752 }

CVE-2024-28752 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-28752) [\[CVE json\]](./CVE-2024-28752.cve.json) [\[OSV json\]](./CVE-2024-28752.osv.json)



_Last updated: 2024-03-15T10:28:02.596Z_

### Affected

* Apache CXF before 4.0.4, 3.6.3, 3.5.8


### Description

A SSRF vulnerability using the Aegis DataBinding in versions of Apache CXF before 4.0.4, 3.6.3 and 3.5.8 allows an attacker to perform SSRF style attacks on webservices that take at least one parameter of any type. Users of other data bindings (including the default databinding) are not impacted.<br><br>

### References
* https://cxf.apache.org/security-advisories.data/CVE-2024-28752.txt


### Credits
* Tobias S. Fink (finder)


## Apache CXF SSRF Vulnerability ## { #CVE-2022-46364 }

CVE-2022-46364 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-46364) [\[CVE json\]](./CVE-2022-46364.cve.json) [\[OSV json\]](./CVE-2022-46364.osv.json)



_Last updated: 2022-12-13T15:44:20.951Z_

### Affected

* Apache CXF before 3.5.5
* Apache CXF before 3.4.10


### Description

A SSRF vulnerability in parsing the&nbsp;href attribute of XOP:Include in MTOM requests in versions of Apache CXF before 3.5.5 and 3.4.10 allows an attacker to perform SSRF style attacks on webservices that take at least one parameter of any type.&nbsp;

### References
* https://cxf.apache.org/security-advisories.data/CVE-2022-46364.txt?version=1&modificationDate=1670944472739&api=v2


### Credits
* thanat0s from Beijin Qihoo 360 adlab (finder)


## Apache CXF directory listing / code exfiltration ## { #CVE-2022-46363 }

CVE-2022-46363 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2022-46363) [\[CVE json\]](./CVE-2022-46363.cve.json) [\[OSV json\]](./CVE-2022-46363.osv.json)



_Last updated: 2022-12-13T14:47:26.050Z_

### Affected

* Apache CXF from 3.5 before 3.5.5
* Apache CXF from 3.4 before 3.4.10


### Description

A vulnerability in Apache CXF before versions 3.5.5 and 3.4.10 allows an attacker to perform a remote directory listing or code exfiltration. The vulnerability only applies when the&nbsp;CXFServlet is configured with both the&nbsp;static-resources-list and&nbsp;redirect-query-check attributes. These attributes are not supposed to be used together, and so the vulnerability can only arise if the CXF service is misconfigured.<br><br>

### References
* https://lists.apache.org/thread/pdzo1qgyplf4y523tnnzrcm7hoco3l8c


### Credits
* thanat0s from Beijin Qihoo 360 adlab (finder)


## Apache CXF Denial of service vulnerability in parsing JSON via JsonMapObjectReaderWriter ## { #CVE-2021-30468 }

CVE-2021-30468 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-30468) [\[CVE json\]](./CVE-2021-30468.cve.json) [\[OSV json\]](./CVE-2021-30468.osv.json)



_Last updated: 2021-06-16T11:56:32.302Z_

### Affected

* Apache CXF from Apache CXF before 3.4.4


### Description

A vulnerability in the JsonMapObjectReaderWriter of Apache CXF allows an attacker to submit malformed JSON to a web service, which results in the thread getting stuck in an infinite loop, consuming CPU indefinitely.  

This issue affects Apache CXF versions prior to 3.4.4; Apache CXF versions prior to 3.3.11.

### References
* http://cxf.apache.org/security-advisories.data/CVE-2021-30468.txt.asc


## OAuth 2 authorization service vulnerable to DDos attacks ## { #CVE-2021-22696 }

CVE-2021-22696 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2021-22696) [\[CVE json\]](./CVE-2021-22696.cve.json) [\[OSV json\]](./CVE-2021-22696.osv.json)



_Last updated: 2021-04-02T09:58:49.120Z_

### Affected

* Apache CXF from unspecified before 3.4.3


### Description

CXF supports (via JwtRequestCodeFilter) passing OAuth 2 parameters via a JWT token as opposed to query parameters (see: The OAuth 2.0 Authorization Framework: JWT Secured Authorization Request (JAR)). Instead of sending a JWT token as a "request" parameter, the spec also supports specifying a URI from which to retrieve a JWT token from via the "request_uri" parameter.

CXF was not validating the "request_uri" parameter (apart from ensuring it uses "https) and was making a REST request to the parameter in the request to retrieve a token.

This means that CXF was vulnerable to DDos attacks on the authorization server, as specified in section 10.4.1 of the spec. 

This issue affects Apache CXF versions prior to 3.4.3; Apache CXF versions prior to 3.3.10.

### References
* https://cxf.apache.org/security-advisories.data/CVE-2021-22696.txt.asc


## Apache CXF Reflected XSS in the services listing page via the styleSheetPath ## { #CVE-2020-13954 }

CVE-2020-13954 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2020-13954) [\[CVE json\]](./CVE-2020-13954.cve.json) [\[OSV json\]](./CVE-2020-13954.osv.json)



_Last updated: 2020-11-12T12:45:31.751Z_

### Affected

* Apache CXF from unspecified before 3.4.1


### Description

By default, Apache CXF creates a /services page containing a listing of the available endpoint names and addresses. This webpage is vulnerable to a reflected Cross-Site Scripting (XSS) attack via the styleSheetPath, which allows a malicious actor to inject javascript into the web page.

This vulnerability affects all versions of Apache CXF prior to 3.4.1 and 3.3.8.

Please note that this is a separate issue to CVE-2019-17573.


### References
* http://cxf.apache.org/security-advisories.data/CVE-2020-13954.txt.asc?version=1&modificationDate=1605183670659&api=v2


### Credits
* Thanks to Ryan Lambeth for reporting this issue.
