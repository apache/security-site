---
title: Apache Grails security advisories
description: Security information for Apache Grails
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Grails? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Grails).

You can read more about the security policy on:

- [Apache Grails security model](https://github.com/apache/grails-core/blob/8.0.x/THREAT_MODEL.md)
- [Apache Grails Spring Security security model](https://github.com/apache/grails-spring-security/blob/8.0.x/THREAT_MODEL.md)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security pages linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Path traversal and resource scheme resolution in layout, view and template names ## { #CVE-2026-154630 }

CVE-2026-154630 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-154630) [\[CVE json\]](./CVE-2026-154630.cve.json) [\[OSV json\]](./CVE-2026-154630.osv.json)



_Last updated: 2026-12-17T09:32:31.465Z_

### Affected

* Apache Grails GSP Core from 7.0.0-M4 before 7.0.18
* Apache Grails GSP Core from 7.1.0-RC1 before 7.1.8
* Apache Grails GSP Core from 7.2.0 before 7.2.5
* Apache Grails GSP Core from 8.0.0-M1 before 8.0.1
* Apache Grails Layout from 7.0.0-RC1 before 7.0.18
* Apache Grails Layout from 7.1.0-RC1 before 7.1.8
* Apache Grails Layout from 7.2.0 before 7.2.5
* Apache Grails Layout from 8.0.0-M1 before 8.0.1
* Apache Grails SiteMesh 3 from 7.2.0 before 7.2.5
* Apache Grails SiteMesh 3 from 8.0.0-M2 before 8.0.1
* Apache Grails Views Core from 7.0.0-M4 before 7.0.18
* Apache Grails Views Core from 7.1.0-RC1 before 7.1.8
* Apache Grails Views Core from 7.2.0 before 7.2.5
* Apache Grails Views Core from 8.0.0-M1 before 8.0.1
* Grails GSP from 3.0.0.RC2 through 7.0.0-M3
* Grails Web SiteMesh from 2.4.0.M2 through 6.2.4
* Grails Views Core from 2.1.0.RC1 through 4.0.0-M3


### Description

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Grails layout, view and template resolution (grails-gsp-core, grails-layout, grails-views-core from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0, with grails-layout starting at 7.0.0-RC1; and grails-sitemesh3 from 7.2.0 through 7.2.4 and from 8.0.0-M2 through 8.0.0).<br><br>Where an application takes a layout name (&lt;meta name="layout"&gt;, render(layout: ...), &lt;g:applyLayout&gt; or a controller layout) or a view or template name (render or &lt;g:render&gt;) from a request, an attacker could resolve and render templates outside the intended directory. Where GSPs are loaded from the file system (in development, when grails.gsp.view.dir is set, or in a WAR with GSP reloading enabled), '..' segments or percent-encoded sequences ('%2e%2e', '%2f') could reach above grails-app/views and render and execute any readable '.gsp' file on disk. A view, template or layout name starting with '/WEB-INF' or '/grails-app/views/' followed by a resource location such as 'file:' or 'classpath:' was resolved by the ApplicationContext resource loader regardless of how GSPs were packaged, including in packaged applications. With JSON or markup views installed, a view or template name containing '..' segments could reach above grails-app/views in development and render and execute '.gson' or '.gml' files elsewhere on disk (JSON views also incorporate the request Accept-Version header into the path they look up).<br><br>This issue also affects org.grails:grails-gsp (3.0.0.RC2 through 7.0.0-M3), org.grails:grails-web-sitemesh (2.4.0.M2 through 6.2.4) and org.grails:views-core (2.1.0.RC1 through 4.0.0-M3), released before Grails joined the ASF, for which no fix will be released.<br><br>Users are recommended to upgrade to Apache Grails 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue by keeping layout, view and template resolution within their intended directory and rejecting '%' and resource-scheme locations. Applications should also never pass untrusted request values directly as a layout, view or template name, and should instead map request values to a fixed set of allowed names.

### References
* https://lists.apache.org/thread/v6k3n3qo7t5v0cd8rbnpo85br4brmclt


### Credits
* Scott Murphy Heiberg (finder)


## Denial of service via long number texts in data binding ## { #CVE-2026-138316 }

CVE-2026-138316 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138316) [\[CVE json\]](./CVE-2026-138316.cve.json) [\[OSV json\]](./CVE-2026-138316.osv.json)



_Last updated: 2026-12-15T11:14:50.861Z_

### Affected

* Apache Grails Databinding Core from 7.0.0-M4 before 7.0.18
* Apache Grails Databinding Core from 7.1.0-RC1 before 7.1.8
* Apache Grails Databinding Core from 7.2.0 before 7.2.5
* Apache Grails Databinding Core from 8.0.0-M1 before 8.0.1
* Grails Databinding from 2.3.0 through 7.0.0-M3


### Description

Inefficient Algorithmic Complexity vulnerability in the data binding of Apache Grails Databinding Core from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for seconds per request, and with a few requests at once to make the application unresponsive, via a request with a long number text, such as a form field, a repeated form field or a quoted JSON value, alone or in a JSON array, of 400,000 digits, that data binding converted for a property of type BigDecimal, BigInteger or Number, or an array or a list of one of them, of a command object or domain class. Converting such a text took time that grows with the square of its length.<div><br></div><div>This issue also affects org.grails:grails-databinding from 2.3.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.</div><div><br></div><div>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. A text of more than 1,000 characters is then not converted to a BigDecimal, BigInteger or Number, also not as an element of an array or a list, and gives a type mismatch error.</div>

### References
* https://lists.apache.org/thread.html/cc3ngdqwrf0pm2o45bsz2p1zg6dhz18n


## Denial of service via JSON numbers with a large exponent in data binding ## { #CVE-2026-138232 }

CVE-2026-138232 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138232) [\[CVE json\]](./CVE-2026-138232.cve.json) [\[OSV json\]](./CVE-2026-138232.osv.json)



_Last updated: 2026-12-15T11:12:39.093Z_

### Affected

* Apache Grails Databinding Core from 7.0.0-M4 before 7.0.18
* Apache Grails Databinding Core from 7.1.0-RC1 before 7.1.8
* Apache Grails Databinding Core from 7.2.0 before 7.2.5
* Apache Grails Databinding Core from 8.0.0-M1 before 8.0.1
* Apache Grails Web Databinding from 7.0.0-M4 before 7.0.18
* Apache Grails Web Databinding from 7.1.0-RC1 before 7.1.8
* Apache Grails Web Databinding from 7.2.0 before 7.2.5
* Apache Grails Web Databinding from 8.0.0-M1 before 8.0.1
* Apache Grails Controllers from 7.0.0-M4 before 7.0.18
* Apache Grails Controllers from 7.1.0-RC1 before 7.1.8
* Apache Grails Controllers from 7.2.0 before 7.2.5
* Apache Grails Controllers from 8.0.0-M1 before 8.0.1
* Apache Grails Datamapping Validation from 7.0.0-M4 before 7.0.18
* Apache Grails Datamapping Validation from 7.1.0-RC1 before 7.1.8
* Apache Grails Datamapping Validation from 7.2.0 before 7.2.5
* Apache Grails Datamapping Validation from 8.0.0-M1 before 8.0.1
* Grails Databinding from 2.3.0 through 7.0.0-M3


### Description

Inefficient Algorithmic Complexity vulnerability in the data binding and validation of Apache Grails (grails-databinding-core, grails-web-databinding, grails-controllers and grails-datamapping-validation) from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for minutes per request, and with a few requests at once to make the application unresponsive, via a JSON request body of about 20 bytes with a number that has a large exponent, such as 1e-99999999, which data binding converted for a property of type Integer, Long or BigInteger of a command object or domain class, or for the id by which an element of a collection of domain classes or a domain class action argument is looked up, or which a scale constraint on a BigDecimal property rounded in validation. Converting or rounding such a number took time that grows faster than its exponent.<div><br></div><div>This issue also affects org.grails:grails-databinding from 2.3.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.</div><div><br></div><div>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. A number whose BigDecimal scale is beyond 1,000 either way, such as 1e-1001 or 1e1001, is then not bound and gives a type mismatch error, and no domain class instance is looked up by it.</div>

### References
* https://lists.apache.org/thread.html/4vjkrj5nqv7xghgn0g4zwrkrgj286o41


## Denial of service via long numbers in JSON parsed by request.JSON or JSON.parse ## { #CVE-2026-138230 }

CVE-2026-138230 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-138230) [\[CVE json\]](./CVE-2026-138230.cve.json) [\[OSV json\]](./CVE-2026-138230.osv.json)



_Last updated: 2026-12-15T11:11:26.915Z_

### Affected

* Apache Grails Web Common from 7.0.0-M4 before 7.0.18
* Apache Grails Web Common from 7.1.0-RC1 before 7.1.8
* Apache Grails Web Common from 7.2.0 before 7.2.5
* Apache Grails Web Common from 8.0.0-M1 before 8.0.1
* Grails Web Common from 3.3.11 through 3.3.18
* Grails Web Common from 4.0.0 through 7.0.0-M3


### Description

Inefficient Algorithmic Complexity vulnerability in the JSON parsing of Apache Grails Web Common, which request.JSON and JSON.parse use, from 7.0.0-M4 through 7.0.17, from 7.1.0-RC1 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows a remote attacker to hold a request thread for seconds per request, and with a few requests at once to make the application unresponsive, via a JSON body with a long number, such as one of 400,000 digits, to an action that reads request.JSON, or via untrusted text passed to JSON.parse. Converting such a number took time that grows with the square of its length.<div><br></div><div>This issue also affects org.grails:grails-web-common from 3.3.11 through 3.3.18 and from 4.0.0 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.</div><div><br></div><div>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. An unquoted JSON value of more than 1,000 characters is then kept as a string.</div>

### References
* https://lists.apache.org/thread.html/pc9f77yx0yb8d31zl2yywck959wj7nm5


## Encrypted JWTs are accepted without a signature ## { #CVE-2026-129701 }

CVE-2026-129701 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129701) [\[CVE json\]](./CVE-2026-129701.cve.json) [\[OSV json\]](./CVE-2026-129701.osv.json)



_Last updated: 2026-12-15T11:11:10.452Z_

### Affected

* Apache Grails Spring Security REST from 7.0.0-M4 before 7.0.18
* Apache Grails Spring Security REST from 7.1.0 before 7.1.8
* Apache Grails Spring Security REST from 7.2.0 before 7.2.5
* Apache Grails Spring Security REST from 8.0.0-M1 before 8.0.1
* Grails Spring Security REST Plugin from 1.5.0.M3 through 7.0.0-M3


### Description

<div><span>Improper Verification of Cryptographic Signature vulnerability in the encrypted JWT support of Apache Grails Spring Security REST from 7.0.0-M4 through 7.0.17,</span> <span>from 7.1.0 through 7.1.7,</span> <span>from 7.2.0 through 7.2.4,</span> <span>and from 8.0.0-M1 through 8.0.0 allows an unauthenticated remote attacker who has the application</span><span>'</span><span>s RSA public key to authenticate as any user via a JWT encrypted to that key,</span> <span>which the plugin accepted without a signature when grails.plugin.springsecurity.rest.token.storage.jwt.useEncryptedJwt is enabled.</span> <span>The plugin also deserialized the principal claim of such a token,</span> <span>so an attacker can execute code where a class usable for that is on the application</span><span>'</span><span>s classpath.</span> <span>Applications that use the default signed JWTs are not affected.</span></div><div><span><br></span></div><div><span>This issue also affects org.grails.plugins</span><span>:</span><span>spring-security-rest from 1.5.0.M3 through 7.0.0-M3,</span> <span>released before Grails joined the ASF,</span> <span>for which no fix will be released.</span></div><div><span><br></span></div><div><span>Users are recommended to upgrade to version</span> <span>7.0.18, 7.1.8, 7.2.5 or 8.0.1,</span> <span>which fix this issue.</span> <span>Tokens issued before the upgrade are no longer accepted,</span> <span>so users have to log in again.</span></div>

### References
* https://lists.apache.org/thread.html/zp06lyrqodptzl94x7gpo95x13yhhv40


### Credits
* buiih (GitHub: buihuyyy) (reporter)


## OAuth login redirects the REST access token to a callback URL from the request ## { #CVE-2026-129108 }

CVE-2026-129108 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129108) [\[CVE json\]](./CVE-2026-129108.cve.json) [\[OSV json\]](./CVE-2026-129108.osv.json)



_Last updated: 2026-12-15T11:10:43.132Z_

### Affected

* Apache Grails Spring Security REST from 7.0.0-M4 through 7.0.2
* Apache Grails Spring Security REST at 8.0.0-M1
* Grails Spring Security REST Plugin from 1.2.4 through 7.0.0-M3


### Description

<div><span>URL Redirection to Untrusted Site</span><span><span>&nbsp;</span>('</span><span>Open Redirect</span><span>')<span>&nbsp;</span></span><span>vulnerability in the Apache Grails Spring Security REST plugin.</span></div><div><span><br></span></div><div><span>When an application configures an OAuth provider,</span><span><span>&nbsp;</span></span><code>/oauth/authenticate/&lt;provider&gt;</code><span><span>&nbsp;</span></span><span>accepted any URL in its</span><span><span>&nbsp;</span></span><code>callback</code><span><span>&nbsp;</span></span><span>parameter.</span><span><span>&nbsp;</span></span><span>After the user completed the provider login,</span><span><span>&nbsp;</span></span><span>the plugin redirected the browser to that URL with a newly issued REST access token appended.</span><span><span>&nbsp;</span></span><span>A link to the endpoint could therefore send a user</span><span>'</span><span>s access token to another site,</span><span><span>&nbsp;</span></span><span>which could then call the application</span><span>'</span><span>s REST API as that user.</span></div><div><span><br></span></div><div><span>Users are recommended to upgrade to Grails 7.0.18,</span><span><span>&nbsp;</span></span><span>7.1.8,</span><span><span>&nbsp;</span></span><span>7.2.5 or 8.0.1,</span><span><span>&nbsp;</span></span><span>where the plugin redirects only to callback URLs of the origins listed in</span><span><span>&nbsp;</span></span><code>grails.plugin.springsecurity.rest.oauth.allowedCallbackOrigins</code><span>.</span><span><span>&nbsp;</span></span><span>In the plugin versions released with Grails 7.0.14 to 7.0.17,</span><span><span>&nbsp;</span></span><span>7.1.4 to 7.1.7,</span><span><span>&nbsp;</span></span><span>7.2.x up to 7.2.4 and 8.0.0,</span><span><span>&nbsp;</span></span><span>the parameter fails before the URL is stored,</span><span><span>&nbsp;</span></span><span>so those versions are not affected.</span></div><div><span><br></span></div><div><span>This issue also affects org.grails.plugins</span><span>:</span><span>spring-security-rest from 1.2.4 through 7.0.0-M3,</span><span><span>&nbsp;</span></span><span>released before Grails joined the ASF,</span><span><span>&nbsp;</span></span><span>for which no fix will be released.</span></div>

### References
* https://lists.apache.org/thread.html/t9q8z84vws5rc9hjy9chy9pmm3ovflsg


### Credits
* buiih (GitHub: buihuyyy) (reporter)


## Missing authorization during startup ## { #CVE-2026-118031 }

CVE-2026-118031 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-118031) [\[CVE json\]](./CVE-2026-118031.cve.json) [\[OSV json\]](./CVE-2026-118031.osv.json)



_Last updated: 2026-12-15T11:10:08.452Z_

### Affected

* Apache Grails Spring Security from 7.0.0-M4 before 7.0.18
* Apache Grails Spring Security from 7.1.0 before 7.1.8
* Apache Grails Spring Security from 7.2.0 before 7.2.5
* Apache Grails Spring Security from 8.0.0-M1 before 8.0.1
* Grails Spring Security Plugin from 5.0.0-RC1 through 7.0.0-M3


### Description

Missing Authorization vulnerability in the security filter chain initialization in Apache Grails Spring Security from 7.0.0-M4 before 7.0.18, from 7.1.0 before 7.1.8, from 7.2.0 before 7.2.5, and from 8.0.0-M1 before 8.0.1 on embedded servlet containers allows an unauthenticated remote attacker to access endpoints protected by @Secured annotations, static rules or Requestmap entries via HTTP requests sent during application startup, before the plugin has built its security filter chains.<br><div><br></div><div>This issue also affects org.grails.plugins:spring-security-core from 5.0.0-RC1 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released.</div><div><br></div>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.

### References
* https://lists.apache.org/thread.html/3oqbq2y10gcc2gjxfjdllxdwb4zr8sp7


### Credits
* Ali Alsatrawi (reporter)


## GORM tenant isolation bypass via lookups by id on MongoDB, the in-memory datastore and Neo4j ## { #CVE-2026-113636 }

CVE-2026-113636 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113636) [\[CVE json\]](./CVE-2026-113636.cve.json) [\[OSV json\]](./CVE-2026-113636.osv.json)



_Last updated: 2026-12-15T11:09:42.981Z_

### Affected

* Apache Grails Data Mapping Core through 7.0.17
* Apache Grails Data Mapping Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Mapping Core from 7.2.0 through 7.2.4
* Apache Grails Data Mapping Core from 8.0.0-M1 through 8.0.0


### Description

Authorization Bypass Through User-Controlled Key (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy lookups by id (grails-datamapping-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker who is a user of one tenant to read the instances of other tenants and, where the application updates or deletes the instance it looked up, to change or delete them via an id passed to get, read, exists, load or proxy on GORM for MongoDB and the in-memory datastore, or to getAll on the in-memory datastore and, in 8.0.0-M6 through 8.0.0, GORM for Neo4j, which looked the instance up by its key without restricting it to the current tenant. GORM for Hibernate is not affected.<br><br>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.<br><br>Earlier GORM releases distributed separately from Apache Grails, from GORM for MongoDB 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.

### References
* https://lists.apache.org/thread.html/2zldp694zvpnrdsvdqqb8pv9kpo0v4bj


## GORM tenant isolation bypass via a tenant resolver that returns null ## { #CVE-2026-113635 }

CVE-2026-113635 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113635) [\[CVE json\]](./CVE-2026-113635.cve.json) [\[OSV json\]](./CVE-2026-113635.osv.json)



_Last updated: 2026-12-15T11:09:26.925Z_

### Affected

* Apache Grails Data Mapping Core through 7.0.17
* Apache Grails Data Mapping Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Mapping Core from 7.2.0 through 7.2.4
* Apache Grails Data Mapping Core from 8.0.0-M1 through 8.0.0
* Apache Grails Data Hibernate 5 Core through 7.0.17
* Apache Grails Data Hibernate 5 Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Hibernate 5 Core from 7.2.0 through 7.2.4
* Apache Grails Data Hibernate 5 Core from 8.0.0-M1 through 8.0.0
* Apache Grails Data Hibernate 7 Core from 8.0.0-M2 through 8.0.0


### Description

Incorrect Authorization (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy (grails-datamapping-core, grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows an unauthenticated remote attacker to create records in any tenant where the application binds request data to a multi-tenant domain object and, in 8.0.0-M6 through 8.0.0 with GORM for MongoDB, GORM for Neo4j or the in-memory datastore, to read the data of every tenant via a request for which the application's TenantResolver returns null, as one that reads the tenant from the logged-in user does for an anonymous request, which GORM did not treat as a missing tenant.<br><br>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.<br><br>Earlier GORM releases distributed separately from Apache Grails, from GORM 6.0.4 (Grails 3.2.3) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.

### References
* https://lists.apache.org/thread.html/49h83njovo8m5rd86544zh3kq696vdnq


## GORM for Hibernate tenant isolation bypass via collections, load and proxy ## { #CVE-2026-113634 }

CVE-2026-113634 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113634) [\[CVE json\]](./CVE-2026-113634.cve.json) [\[OSV json\]](./CVE-2026-113634.osv.json)



_Last updated: 2026-12-15T11:09:10.817Z_

### Affected

* Apache Grails Data Hibernate 5 Core through 7.0.17
* Apache Grails Data Hibernate 5 Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Hibernate 5 Core from 7.2.0 through 7.2.4
* Apache Grails Data Hibernate 5 Core from 8.0.0-M1 through 8.0.0
* Apache Grails Data Hibernate 7 Core from 8.0.0-M2 through 8.0.0


### Description

Incorrect Authorization (tenant isolation bypass) in GORM for Hibernate DISCRIMINATOR multi-tenancy (grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker who is a user of one tenant to read the instances of other tenants via an id that the application passes to load or proxy, or via a collection of a multi-tenant entity that the tenant filter did not restrict: one that Hibernate loaded lazily in a session where no query had restricted the tenant or after Tenants.withoutId, fetched by join with an instance loaded by id, fetched by join through another association or, on Hibernate 5, by a criteria query on an entity that isn't multi-tenant, or a many-to-many collection.<br><br>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.<br><br>Earlier GORM for Hibernate releases distributed separately from Apache Grails, from GORM 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.

### References
* https://lists.apache.org/thread.html/v8j7x21fk3clxl67whdcq5prkp225w2b


## GORM tenant isolation turned off by a resolved tenant id of "DEFAULT" ## { #CVE-2026-113467 }

CVE-2026-113467 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113467) [\[CVE json\]](./CVE-2026-113467.cve.json) [\[OSV json\]](./CVE-2026-113467.osv.json)



_Last updated: 2026-12-15T11:08:55.485Z_

### Affected

* Apache Grails Data Mapping Core through 7.0.17
* Apache Grails Data Mapping Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Mapping Core from 7.2.0 through 7.2.4
* Apache Grails Data Mapping Core from 8.0.0-M1 through 8.0.0
* Apache Grails Data Hibernate 5 Core through 7.0.17
* Apache Grails Data Hibernate 5 Core from 7.1.0-RC1 through 7.1.7
* Apache Grails Data Hibernate 5 Core from 7.2.0 through 7.2.4
* Apache Grails Data Hibernate 5 Core from 8.0.0-M1 through 8.0.0
* Apache Grails Data Hibernate 7 Core from 8.0.0-M2 through 8.0.0


### Description

Incorrect Authorization (tenant isolation bypass) in GORM DISCRIMINATOR multi-tenancy (grails-datamapping-core, grails-data-hibernate5-core and grails-data-hibernate7-core) in Apache Grails 7.0.0 through 7.0.17, 7.1.0-RC1 through 7.1.7, 7.2.0 through 7.2.4, and 8.0.0-M1 through 8.0.0 on all platforms allows a remote attacker to read the data of every tenant through GORM for Hibernate and, where the application binds request data to a multi-tenant domain object, to create records in other tenants or move records there via a request that the application's TenantResolver resolves to the name of the default connection source, "DEFAULT" in Grails 7 and "default" in Grails 8, which GORM treated as running without a tenant, for example a request for the host DEFAULT.example.com (default.example.com in Grails 8) or for a host name without a dot with SubDomainTenantResolver. In 8.0.0-M6 through 8.0.0, with a numeric tenant id, GORM for MongoDB, GORM for Neo4j and the in-memory datastore read and wrote the tenant 0 instead.<br><br>Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue.<br><br>Earlier GORM releases distributed separately from Apache Grails, from GORM 6.0.0 (Grails 3.2.0) on, are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.

### References
* https://lists.apache.org/thread.html/9mkv227zw34hbj9fmd6d40ztyfqcl883


## GORM for MongoDB query operator injection via Map criterion values ## { #CVE-2026-93663 }

CVE-2026-93663 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-93663) [\[CVE json\]](./CVE-2026-93663.cve.json) [\[OSV json\]](./CVE-2026-93663.osv.json)



_Last updated: 2026-12-15T11:08:39.621Z_

### Affected

* Apache Grails Data MongoDB BSON through 7.0.16
* Apache Grails Data MongoDB BSON from 7.1.0-RC1 through 7.1.6
* Apache Grails Data MongoDB BSON from 7.2.0 through 7.2.3
* Apache Grails Data MongoDB BSON from 8.0.0-M1 through 8.0.0-M6
* Apache Grails Data MongoDB Core through 7.0.16
* Apache Grails Data MongoDB Core from 7.1.0-RC1 through 7.1.6
* Apache Grails Data MongoDB Core from 7.2.0 through 7.2.3
* Apache Grails Data MongoDB Core from 8.0.0-M1 through 8.0.0-M6


### Description

Improper Neutralization of Special Elements in Data Query Logic (NoSQL operator injection) in GORM for MongoDB query handling (grails-data-mongodb-bson and grails-data-mongodb-core) in Apache Grails 7.0.0 through 7.0.16, 7.1.0-RC1 through 7.1.6, 7.2.0 through 7.2.3, and 8.0.0-M1 through 8.0.0-M6 on all platforms allows an unauthenticated remote attacker to change the meaning of GORM queries, including bypassing equality lookups that applications use for authentication or authorization decisions and inferring stored values through operators such as $regex via a nested request parameter that supplies a Map containing MongoDB operator keys (for example ?token.$ne=x) as a criterion value to findWhere, findAllWhere, a criteria query, the where DSL or a dynamic finder.<br><br>Users are recommended to upgrade to version 7.0.17, 7.1.7, 7.2.4 or 8.0.0, which fix this issue.<br><br>Earlier GORM for MongoDB releases distributed separately from Apache Grails are end of life, also affected, and will not receive a fix; users should upgrade to a supported Grails line.

### References
* https://lists.apache.org/thread.html/c6qcjz3kd34xl0qwc6l0o1cto6r93pxw
