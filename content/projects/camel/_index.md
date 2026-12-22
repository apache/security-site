---
title: Apache Camel security advisories
description: Security information for Apache Camel
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache Camel? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=Camel).

You can read more about the security policy on:

- [Apache Camel security model](https://camel.apache.org/manual/security-model.html)
- [Apache Camel K security model](https://github.com/apache/camel-k/blob/main/docs/threat-model.md)
- [Apache Camel Kafka Connector security model](https://camel.apache.org/camel-kafka-connector/next/security-model.html)
- [Apache Camel Kamelets security model](https://camel.apache.org/camel-kamelets/next/security-model.html)
- [Apache Camel Karaf security model](https://github.com/apache/camel-karaf/blob/main/docs/modules/ROOT/pages/security-model.adoc)
- [Apache Camel Kit security model](https://github.com/apache/camel-kit/blob/main/docs/security-model.md)
- [Apache Camel Quarkus security model](https://camel.apache.org/camel-quarkus/next/user-guide/security-model.html)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security pages linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Karavan: deactivating or deleting a user does not revoke the user's access ## { #CVE-2026-148715 }

CVE-2026-148715 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-148715) [\[CVE json\]](./CVE-2026-148715.cve.json) [\[OSV json\]](./CVE-2026-148715.osv.json)



_Last updated: 2026-12-18T11:01:49.945Z_

### Affected

* Apache Camel Karavan from 4.14.2 before 4.22.3


### Description

<p>Incorrect Authorization vulnerability in Apache Camel Karavan.</p><p>Incorrect Authorization vulnerability in Apache Camel Karavan. Setting a Karavan user to inactive, or deleting the user, from the access management page only changed the status recorded on the user. None of the authentication paths read that status: password login, cookie sessions and API tokens. A user who had been deactivated or deleted could therefore still log in with the existing password, keep using sessions opened before the change, and keep using API tokens created before it. The login and session paths kept the roles the account held, and in Karavan an authenticated identity can use the whole platform.</p><p>This issue affects Apache Camel Karavan: from 4.14.2 before 4.22.3.</p><p>Users are recommended to upgrade to version 4.22.3, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-148715.html
* https://github.com/apache/camel-karavan/commit/6c812137763d7274a73063b862acb021de2a57fe


### Credits
* Peter Wilfahrt (reporter)
* Marat Gubaidullin (remediation developer)
* Andrea Cosentino (coordinator)


## Camel-XMPP endpoint cache can deliver messages to the wrong participant or send them from the wrong account ## { #CVE-2026-135919 }

CVE-2026-135919 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135919) [\[CVE json\]](./CVE-2026-135919.cve.json) [\[OSV json\]](./CVE-2026-135919.osv.json)



_Last updated: 2026-12-03T12:19:03.077Z_

### Affected

* Apache Camel from 4.0.0 before 4.24.0


### Description

<p>Exposure of Data Element to Wrong Session vulnerability in Apache Camel XMPP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.24.0.</p><p>Apache Camel's camel-xmpp component kept its own endpoint cache keyed only by the XMPP scheme, host, port and query string, omitting the user and the chat participant that carry identity in an XMPP endpoint URI. Because of that, two routes configured for different participants or different users on the same server could be collapsed onto a single cached endpoint, so a message could be delivered to the wrong participant and messages could be sent through the wrong account's credentials. The fix removes the component-level endpoint cache so that each distinct endpoint URI yields its own endpoint (connections are still shared per account), and ships in Apache Camel 4.24.0, 4.22.3 and 4.18.6.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-135919.html
* https://issues.apache.org/jira/browse/CAMEL-25841
* https://github.com/apache/camel/pull/28262


### Credits
* Shashank Mohan Jain (finder)
* Shashank Mohan Jain (remediation developer)


## Camel-AWS2-Kinesis endpoints reused the first endpoint's client across region and credential configurations ## { #CVE-2026-135918 }

CVE-2026-135918 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135918) [\[CVE json\]](./CVE-2026-135918.cve.json) [\[OSV json\]](./CVE-2026-135918.osv.json)



_Last updated: 2026-12-03T12:18:51.118Z_

### Affected

* Apache Camel from 4.0.0 before 4.24.0


### Description

<p>Exposure of Data Element to Wrong Session and Exposure of Resource to Wrong Sphere vulnerability in Apache Camel AWS2 Kinesis component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.24.0.</p><p>In affected versions, all endpoints of a single camel-aws2-kinesis component instance shared one lazily-initialized Kinesis client. The client was built from the AWS region and credentials of whichever endpoint started first and then handed back to every other endpoint, so an endpoint configured for a different region or account could produce to or consume from the first endpoint's region and account, and stopping one endpoint could close the client the others were still using. The fix gives each endpoint its own client built from its own configuration and stops Camel from closing a client the user supplied.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-135918.html
* https://issues.apache.org/jira/browse/CAMEL-25909
* https://github.com/apache/camel/pull/28433


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (finder)
* Shashank Mohan Jain (remediation developer)


## Camel-A2A nested agent route shares control headers between the consumer and producer, letting a remote caller alter the outbound request and the reply identity ## { #CVE-2026-135917 }

CVE-2026-135917 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135917) [\[CVE json\]](./CVE-2026-135917.cve.json) [\[OSV json\]](./CVE-2026-135917.osv.json)



_Last updated: 2026-12-03T12:18:42.100Z_

### Affected

* Apache Camel from 4.21.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Unintended Proxy or Intermediary ('Confused Deputy') vulnerability in Apache Camel A2A component.</p><p>This issue affects Apache Camel: from 4.21.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>Apache Camel's camel-a2a component provides both an A2A agent-server consumer and an A2A agent-client producer, which before the fix shared a single CamelA2A* message-header namespace. In a nested orchestrator route that consumes an A2A request and then calls a downstream A2A agent on the same exchange, metadata the consumer parsed from the incoming (untrusted) request reused the same header names the producer reads as its control inputs, so a remote caller could influence the operation and context of the downstream request and the task identity reflected back in the reply. The fix separates the consumer's request/reply metadata into distinct header names from the producer's control headers, so the two legs of a nested route no longer collide.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3.</p>

### References
* https://camel.apache.org/security/CVE-2026-135917.html
* https://issues.apache.org/jira/browse/CAMEL-25931
* https://github.com/apache/camel/pull/28501
* https://github.com/apache/camel/pull/28552


### Credits
* Andrea Cosentino (finder)
* Luigi De Masi (remediation developer)


## Camel-JSch SCP producer protocol injection via a line feed or NUL character in the file name ## { #CVE-2026-135916 }

CVE-2026-135916 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135916) [\[CVE json\]](./CVE-2026-135916.cve.json) [\[OSV json\]](./CVE-2026-135916.osv.json)



_Last updated: 2026-12-03T12:18:33.695Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in Apache Camel JSch component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The camel-jsch SCP producer assembled the SCP transfer control stream by writing a message-supplied file name into line-feed-delimited protocol lines without rejecting a line feed (U+000A) or a NUL (U+0000) character. Because the file name can originate in untrusted message data, a name containing one of those characters was not kept within its intended control line when the producer sent the file to the remote SCP process. The fix rejects any file name that contains a line feed or a NUL before the transfer begins, so such a name is never transmitted.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-135916.html
* https://issues.apache.org/jira/browse/CAMEL-26066
* https://github.com/apache/camel/pull/29285
* https://github.com/apache/camel/pull/29319
* https://github.com/apache/camel/pull/29320


### Credits
* Andrea Cosentino (finder)
* Federico Mariani (remediation developer)


## Camel-Undertow WebSocket OAuth token validation is shared across endpoints, allowing authentication bypass ## { #CVE-2026-135915 }

CVE-2026-135915 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-135915) [\[CVE json\]](./CVE-2026-135915.cve.json) [\[OSV json\]](./CVE-2026-135915.osv.json)



_Last updated: 2026-12-03T12:18:23.239Z_

### Affected

* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Undertow component.</p><p>This issue affects Apache Camel: from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In affected versions of the camel-undertow component, the WebSocket handler scoped OAuth (oauthProfile) token-validation state to the connection rather than to the individual endpoint, while its other WebSocket security checks (security provider, allowed roles and custom handlers) were scoped per endpoint. When a single WebSocket path is served over time by endpoints configured with different OAuth profiles, a connection validated under one endpoint's profile could be treated as OAuth-validated for another endpoint whose profile never validated it, which is an authentication/authorization bypass by an untrusted WebSocket peer. The fix scopes OAuth validation per endpoint URI so a connection is only treated as valid for the specific endpoint whose profile validated it.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3.</p>

### References
* https://camel.apache.org/security/CVE-2026-135915.html
* https://issues.apache.org/jira/browse/CAMEL-25994
* https://github.com/apache/camel/pull/28297
* https://github.com/apache/camel/pull/28337


### Credits
* Andrea Cosentino (finder)
* Claus Ibsen (remediation developer)


## Camel-Redis RedisAggregationRepository deserializes Redis values with Redisson's default Kryo5Codec without a class filter ## { #CVE-2026-133005 }

CVE-2026-133005 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-133005) [\[CVE json\]](./CVE-2026-133005.cve.json) [\[OSV json\]](./CVE-2026-133005.osv.json)



_Last updated: 2026-12-03T12:18:13.589Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Redis component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-redis RedisAggregationRepository.doStart() built its Redisson client without setting a codec, so Redisson installed Kryo5Codec with registration not required and a JavaSerializer registered for Throwable, and every value the repository read back from Redis (at route start-up, from the aggregation interval task, and during recovery) was deserialized through unrestricted Kryo instantiation and an unfiltered ObjectInputStream, even with useRecovery=false. An attacker able to write to the Redis store used as the aggregation repository could place a crafted serialized value that leads to remote code execution when a usable gadget chain is present on the classpath. The fixed releases apply a class allow-list to the codec and an ObjectInputFilter on the Java-serialization path.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-133005.html
* https://issues.apache.org/jira/browse/CAMEL-27225
* https://github.com/apache/camel/pull/30368
* https://github.com/apache/camel/pull/30393
* https://github.com/apache/camel/pull/30394


### Credits
* Mario Madersbacher (finder)
* Claus Ibsen (remediation developer)


## Camel-FTP FTPS endpoints trust any server certificate within its validity dates when no trust material is configured ## { #CVE-2026-132829 }

CVE-2026-132829 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132829) [\[CVE json\]](./CVE-2026-132829.cve.json) [\[OSV json\]](./CVE-2026-132829.osv.json)



_Last updated: 2026-12-03T12:18:03.143Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Certificate Validation vulnerability in Apache Camel FTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>A camel-ftp ftps endpoint configured with neither sslContextParameters nor ftpClientTrustStoreParameters (FtpsEndpoint.createFtpClient) trusted any server certificate that was merely within its validity dates, without verifying who signed it, so an attacker able to intercept the connection could present an untrusted certificate and act as a man in the middle, exposing credentials and transferred files in both directions. The fixed releases validate the FTPS server certificate against configured trust material and fail a secured connection when none is available.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-132829.html
* https://issues.apache.org/jira/browse/CAMEL-27229
* https://github.com/apache/camel/pull/30373
* https://github.com/apache/camel/pull/30381
* https://github.com/apache/camel/pull/30383


### Credits
* Claus Ibsen (finder)
* Claus Ibsen (remediation developer)


## Camel-Vertx-HTTP sends requests to an https:// address over plain HTTP when no sslContextParameters is configured ## { #CVE-2026-132828 }

CVE-2026-132828 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132828) [\[CVE json\]](./CVE-2026-132828.cve.json) [\[OSV json\]](./CVE-2026-132828.osv.json)



_Last updated: 2026-12-03T12:17:54.707Z_

### Affected

* Apache Camel from 4.21.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Cleartext Transmission of Sensitive Information vulnerability in Apache Camel Vertx HTTP component.</p><p>This issue affects Apache Camel: from 4.21.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The camel-vertx-http producer sent requests for an https:// address over plain, unencrypted HTTP whenever no sslContextParameters was configured (direct mode, in DefaultVertxHttpBinding.prepareHttpRequest and the VertxHttpEndpoint WebClientOptions), so the request URL, headers, any credentials and the body were transmitted in clear text instead of being protected by TLS. A network attacker able to observe or intercept the traffic could read or modify it. The fixed releases do not downgrade an https:// endpoint to cleartext when no TLS configuration is present.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-132828.html
* https://issues.apache.org/jira/browse/CAMEL-27228
* https://github.com/apache/camel/pull/30372
* https://github.com/apache/camel/pull/30380


### Credits
* Claus Ibsen (finder)
* Claus Ibsen (remediation developer)


## spring-rabbitmq-source and spring-rabbitmq-sink disable TLS certificate and host name verification for amqps ## { #CVE-2026-132172 }

CVE-2026-132172 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-132172) [\[CVE json\]](./CVE-2026-132172.cve.json) [\[OSV json\]](./CVE-2026-132172.osv.json)



_Last updated: 2026-12-10T19:00:47.331Z_

### Affected

* Apache Camel Kamelets from 4.4.0 before 4.24.0


### Description

<p>In Apache Camel Kamelets, the spring-rabbitmq-source and spring-rabbitmq-sink Kamelets support TLS through the protocol option (amqp or amqps). Both build a Spring CachingConnectionFactory from the URI {{protocol}}://{{host}}:{{port}}, and for an amqps:// URI the RabbitMQ client enables TLS with a configuration that does not validate the broker certificate against any trust store and does not verify the broker host name. The Kamelets also expose no option to supply a trust store. A user who selects amqps therefore obtains an encrypted connection with no server authentication, which an attacker on the network path between the integration and the broker can man-in-the-middle to read and modify messages and to capture the broker credentials sent at connection time.</p>
<p>The vulnerable template has been present since the spring-rabbitmq Kamelets were introduced in 4.4.0 and affects all releases before 4.24.0, as well as the 4.22.x and 4.18.x maintenance lines.</p>
<p>The issue is fixed in Apache Camel Kamelets 4.24.0 only. The 4.22.x and 4.18.x maintenance lines are not fixed; on those lines, use the camel-spring-rabbitmq component directly with an explicit trust store (SSLContextParameters) instead of the spring-rabbitmq Kamelets with amqps.</p>

### References
* https://camel.apache.org/security/CVE-2026-132172.html
* https://github.com/apache/camel-kamelets/issues/3210
* https://github.com/apache/camel-kamelets/pull/3211


### Credits
* Claus Ibsen (finder)


## Camel-Core: message-supplied option values of a dynamic endpoint (toD, enrich, pollEnrich) are resolved as property placeholders and #class: references ## { #CVE-2026-130612 }

CVE-2026-130612 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-130612) [\[CVE json\]](./CVE-2026-130612.cve.json) [\[OSV json\]](./CVE-2026-130612.osv.json)



_Last updated: 2026-12-03T12:17:20.138Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Use of Externally-Controlled Input to Select Classes or Code ('Unsafe Reflection') and Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Camel Core component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel, the option values of a dynamically-computed endpoint URI - such as the URI built from message content by the toD, enrich and pollEnrich EIPs (and recipientList, routingSlip, dynamicRouter, wireTap) - are processed by the generic endpoint option binding, which resolves Camel property placeholders ({{...}}) and bean/class references (#class:, #bean:, #type:). As a result an untrusted message sender can cause configuration values and secrets (environment variables, system properties, vault/secret functions, registry bean state) to be disclosed into an option value, and attacker-selected classes to be instantiated during endpoint creation. The earlier fix tracked as CAMEL-24282 made only the per-message URI string literal for the toD/enrich path and did not cover the option-binding step.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-130612.html
* https://issues.apache.org/jira/browse/CAMEL-27160
* https://github.com/apache/camel/pull/30389
* https://github.com/apache/camel/pull/30396
* https://github.com/apache/camel/pull/30397
* https://github.com/apache/camel/pull/30398


### Credits
* Shashank Mohan Jain (finder)
* Claus Ibsen (remediation developer)
* Andrea Cosentino (remediation developer)


## Camel-FTP command injection - a CR or LF in a file or directory name sends an extra FTP command ## { #CVE-2026-129902 }

CVE-2026-129902 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129902) [\[CVE json\]](./CVE-2026-129902.cve.json) [\[OSV json\]](./CVE-2026-129902.osv.json)



_Last updated: 2026-12-03T12:17:08.211Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in Apache Camel FTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-ftp passed file and directory names straight onto the FTP control connection (FtpOperations and the FtpsOperations that extends it), so a name containing a carriage return or line feed injected a second FTP command that the server executed, letting a crafted file or directory name issue additional FTP commands beyond the intended operation. The fixed releases reject file and directory names that contain CR or LF before they reach the control connection.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-129902.html
* https://issues.apache.org/jira/browse/CAMEL-27054
* https://github.com/apache/camel/pull/30211
* https://github.com/apache/camel/pull/30424
* https://github.com/apache/camel/pull/30425


### Credits
* Federico Mariani (finder)
* Claus Ibsen (remediation developer)


## Camel-Main logs secret jwtKeystorePassword and camel.vault options unmasked in the startup summary ## { #CVE-2026-129893 }

CVE-2026-129893 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-129893) [\[CVE json\]](./CVE-2026-129893.cve.json) [\[OSV json\]](./CVE-2026-129893.osv.json)



_Last updated: 2026-12-03T12:16:55.447Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Insertion of Sensitive Information into Log File vulnerability in Apache Camel Main component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>Several secret camel-main options, including jwtKeystorePassword and a number of camel.vault options, were declared sensitive but their names were absent from SensitiveUtils.SENSITIVE_KEYS, so every log path that masks secrets with SensitiveUtils - including the camel-main start-up auto-configuration summary, which camel-kafka-connector inherits - printed their values in clear text. The fixed releases add these option names to the sensitive-key set so their values are masked in logs.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-129893.html
* https://issues.apache.org/jira/browse/CAMEL-27049
* https://github.com/apache/camel/pull/30204
* https://github.com/apache/camel/pull/30240
* https://github.com/apache/camel/pull/30241


### Credits
* Federico Mariani (finder)
* Claus Ibsen (remediation developer)


## Camel-SFTP passes file names to JSch as glob patterns, so wildcards act on other files in the directory ## { #CVE-2026-128984 }

CVE-2026-128984 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-128984) [\[CVE json\]](./CVE-2026-128984.cve.json) [\[OSV json\]](./CVE-2026-128984.osv.json)



_Last updated: 2026-12-03T12:16:34.918Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel SFTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-sftp (the JSch-based sftp in the camel-ftp module, SftpOperations) passed file names to JSch put, get, rm and rename as glob patterns rather than literal names, so a name containing ? or * matched and acted on other files in the same directory, allowing an unintended file to be read, overwritten or deleted. The fixed releases pass the file names to JSch literally.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-128984.html
* https://issues.apache.org/jira/browse/CAMEL-26925
* https://github.com/apache/camel/pull/29848
* https://github.com/apache/camel/pull/30186
* https://github.com/apache/camel/pull/30187


### Credits
* Federico Mariani (finder)
* Claus Ibsen (remediation developer)


## Camel-WordPress keeps site credentials in JVM-wide shared state, so one endpoint can use another endpoint's site or credentials ## { #CVE-2026-128982 }

CVE-2026-128982 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-128982) [\[CVE json\]](./CVE-2026-128982.cve.json) [\[OSV json\]](./CVE-2026-128982.osv.json)



_Last updated: 2026-12-03T12:16:25.036Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Resource to Wrong Sphere vulnerability in Apache Camel WordPress component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-wordpress kept the site's API base and credentials in JVM-wide shared state (WordpressServiceProvider), so when more than one camel-wordpress endpoint was configured in the same JVM one endpoint could use the credentials or target site of another, sending a request with the wrong site's credentials. The fixed releases give each endpoint its own client so the configured credentials and target stay bound to the endpoint. The related camel-stripe half of the original report is tracked as a separate CVE.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-128982.html
* https://issues.apache.org/jira/browse/CAMEL-26927
* https://github.com/apache/camel/pull/29856
* https://github.com/apache/camel/pull/30113
* https://github.com/apache/camel/pull/30114


### Credits
* Claus Ibsen (finder)
* Claus Ibsen (remediation developer)


## Camel-WhatsApp: the WhatsApp producer logs the full REST response body at INFO, exposing message recipient identifiers ## { #CVE-2026-127042 }

CVE-2026-127042 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-127042) [\[CVE json\]](./CVE-2026-127042.cve.json) [\[OSV json\]](./CVE-2026-127042.osv.json)



_Last updated: 2026-12-03T11:53:02.309Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Insertion of Sensitive Information into Log File vulnerability in Apache Camel WhatsApp component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The camel-whatsapp component's producer (WhatsAppServiceRestAPIAdapter) writes the full REST response body returned by the WhatsApp Cloud API to the application log at INFO on every send, with no opt-in. Because a successful response echoes the submitted recipient value and the WhatsApp contact id (contacts[].input, contacts[].wa_id) and carries provider message identifiers, those routing identifiers are copied into routine production logs and any downstream log aggregation. The fix stops logging the response body at INFO and logs only the response status code.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-127042.html
* https://issues.apache.org/jira/browse/CAMEL-26891
* https://github.com/apache/camel/pull/29736
* https://github.com/apache/camel/pull/29775
* https://github.com/apache/camel/pull/29776


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-OData can disclose configured backend authentication in HTTP response headers ## { #CVE-2026-126635 }

CVE-2026-126635 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-126635) [\[CVE json\]](./CVE-2026-126635.cve.json) [\[OSV json\]](./CVE-2026-126635.osv.json)



_Last updated: 2026-12-03T12:16:15.402Z_

### Affected

* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel OData component.</p><p>This issue affects Apache Camel: from 4.23.0 before 4.24.0.</p><p>In an integration returning an OData result through the default servlet HTTP binding, the authentication that the camel-odata endpoint generates from its configured Basic or Bearer options can be copied into the originating exchange and emitted to the caller as an HTTP response header. The remote OData service does not need to reflect it. Exposure requires the endpoint to have backend authentication configured and a response path that does not strip the added header. The fix keeps the internal OData request headers out of the mapped result so the configured credentials are not returned to the caller.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-126635.html
* https://issues.apache.org/jira/browse/CAMEL-26853
* https://github.com/apache/camel/pull/29627


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Hazelcast hazelcast-seda consumer unmarshals a DefaultExchangeHolder without the transferExchange gate ## { #CVE-2026-122029 }

CVE-2026-122029 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-122029) [\[CVE json\]](./CVE-2026-122029.cve.json) [\[OSV json\]](./CVE-2026-122029.osv.json)



_Last updated: 2026-12-03T12:15:54.068Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Hazelcast component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The camel-hazelcast hazelcast-seda consumer unmarshalled a DefaultExchangeHolder taken from the shared Hazelcast structure without checking that transferExchange was enabled, so a crafted serialized object placed on that structure was deserialized through an unfiltered ObjectInputStream, restoring attacker-controlled headers and exchange state and allowing deserialization of untrusted data. The fixed releases gate the unmarshalling behind the transferExchange option.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-122029.html
* https://issues.apache.org/jira/browse/CAMEL-26278
* https://github.com/apache/camel/pull/29310
* https://github.com/apache/camel/pull/29614
* https://github.com/apache/camel/pull/29615


### Credits
* Andrea Cosentino (finder)
* Zhixi "Jace" Sun, independent security researcher (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty unmarshalls DefaultExchangeHolder without the transferExchange gate when using ObjectDecoder ## { #CVE-2026-121883 }

CVE-2026-121883 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-121883) [\[CVE json\]](./CVE-2026-121883.cve.json) [\[OSV json\]](./CVE-2026-121883.osv.json)



_Last updated: 2026-12-03T12:15:39.808Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Netty component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-netty, when using Netty's object codec (ObjectDecoder) on a TCP consumer, NettyPayloadHelper unmarshalled incoming DefaultExchangeHolder objects without verifying whether transferExchange=true was enabled on the endpoint. An unauthenticated network attacker could transmit a crafted serialized DefaultExchangeHolder to take control of the resulting Exchange state, replacing its body, properties, variables, and headers (including Camel internal control headers) without passing through configured header filters.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-121883.html
* https://issues.apache.org/jira/browse/CAMEL-26587
* https://github.com/apache/camel/pull/29165
* https://github.com/apache/camel/pull/29188
* https://github.com/apache/camel/pull/29189


### Credits
* Zhixi "Jace" Sun, independent security researcher (finder)
* Andrea Cosentino (remediation developer)


## Camel-JPA: String values of CamelJpaParameters header are evaluated as Simple expressions ## { #CVE-2026-121149 }

CVE-2026-121149 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-121149) [\[CVE json\]](./CVE-2026-121149.cve.json) [\[OSV json\]](./CVE-2026-121149.osv.json)



_Last updated: 2026-12-03T12:15:07.522Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Camel JPA component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-jpa, string values provided in the CamelJpaParameters header map are evaluated as Simple expressions by the JPA producer. When a route populates this header with values originating from an external message, those values are evaluated as expressions with the exchange in scope, potentially leading to unauthorized data access or method execution.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-121149.html
* https://issues.apache.org/jira/browse/CAMEL-26533
* https://github.com/apache/camel/pull/29084
* https://github.com/apache/camel/pull/29089
* https://github.com/apache/camel/pull/29088


### Credits
* Claus Ibsen (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty-HTTP endpoints that differ only in options share one producer, reusing another endpoint's TLS and header filter ## { #CVE-2026-120400 }

CVE-2026-120400 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120400) [\[CVE json\]](./CVE-2026-120400.cve.json) [\[OSV json\]](./CVE-2026-120400.osv.json)



_Last updated: 2026-12-03T12:14:22.615Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Resource to Wrong Sphere vulnerability in Apache Camel Netty HTTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In camel-netty-http, endpoints that differed only in options shared a single producer when invoked through a ProducerTemplate or toD, because NettyHttpComponent.createEndpoint built a cache key that omitted the security-relevant options, so one endpoint could reuse another endpoint's TLS settings, hostname verification, trust store, client certificate and header filter instead of its own. The fixed releases include those options in the producer cache key so each endpoint uses its own security configuration.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-120400.html
* https://issues.apache.org/jira/browse/CAMEL-26485
* https://github.com/apache/camel/pull/29731
* https://github.com/apache/camel/pull/29768
* https://github.com/apache/camel/pull/29769


### Credits
* Claus Ibsen (finder)
* Claus Ibsen (remediation developer)


## Camel-Mina synchronous producer can return a previous request's reply to a later exchange when disconnectOnNoReply is false ## { #CVE-2026-120397 }

CVE-2026-120397 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120397) [\[CVE json\]](./CVE-2026-120397.cve.json) [\[OSV json\]](./CVE-2026-120397.osv.json)



_Last updated: 2026-12-03T12:14:00.905Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Data Element to Wrong Session vulnerability in Apache Camel Mina component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>A synchronous camel-mina producer (sync=true) keeps a single, uncorrelated response handler and latch per producer, and a sync producer is pooled and reused across exchanges. When the non-default disconnectOnNoReply=false is configured, a producer whose request has timed out keeps its session open and is reused by a later exchange, so a reply the remote peer delivers after the timeout can be accepted by that later exchange as its own successful result, returning one caller's reply to a different caller. The default configuration (disconnectOnNoReply=true) closes the timed-out session before reuse and is not affected.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-120397.html
* https://issues.apache.org/jira/browse/CAMEL-26488
* https://github.com/apache/camel/pull/28865
* https://github.com/apache/camel/pull/28887
* https://github.com/apache/camel/pull/28888


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth: Missing Audience and Authorized Party Validation for Access Tokens in ServletOAuth ## { #CVE-2026-119026 }

CVE-2026-119026 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-119026) [\[CVE json\]](./CVE-2026-119026.cve.json) [\[OSV json\]](./CVE-2026-119026.osv.json)



_Last updated: 2026-12-03T12:13:45.090Z_

### Affected

* Apache Camel from 4.11.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel OAuth component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-oauth component (from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), when using OAuthBearerTokenProcessor on the Jakarta Servlet backend (ServletOAuth), incoming access tokens were validated for signature and expiration, but audience (aud) and authorized party (azp) validation checks were bypassed. An actor possessing an access token minted by the identity provider for a different client or audience could present it to access routes protected by OAuthBearerTokenProcessor as the token's subject.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-119026.html
* https://issues.apache.org/jira/browse/CAMEL-26404
* https://github.com/apache/camel/pull/28689
* https://github.com/apache/camel/pull/28700
* https://github.com/apache/camel/pull/28701


### Credits
* Shahid Shaikh (bOkAt) (finder)
* Andrea Cosentino (remediation developer)


## Camel-LRA: LRA Coordinator Start Response Allows SSRF on Join, Complete, and Compensate ## { #CVE-2026-117529 }

CVE-2026-117529 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-117529) [\[CVE json\]](./CVE-2026-117529.cve.json) [\[OSV json\]](./CVE-2026-117529.osv.json)



_Last updated: 2026-12-03T12:13:25.367Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Server-Side Request Forgery (SSRF) vulnerability in Apache Camel LRA component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-lra component (before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), when starting a new Long Running Action (LRA), the URL returned by the LRA coordinator was used directly to coordinate subsequent participant join, complete, and compensate actions without validating that the URL is hosted by the configured coordinator or one of the allowed coordinator URLs. If the coordinator is compromised or an intermediary alters the start response, Camel could be coerced into sending unsolicited HTTP PUT requests to arbitrary network endpoints (blind SSRF).</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-117529.html
* https://issues.apache.org/jira/browse/CAMEL-26340
* https://github.com/apache/camel/pull/28560
* https://github.com/apache/camel/pull/28599
* https://github.com/apache/camel/pull/28600


### Credits
* hataehoon (finder)
* Andrea Cosentino (remediation developer)


## Camel-CometD Cross-Origin Ambient Credential Access via Default JSONP Transport ## { #CVE-2026-116629 }

CVE-2026-116629 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116629) [\[CVE json\]](./CVE-2026-116629.cve.json) [\[OSV json\]](./CVE-2026-116629.osv.json)



_Last updated: 2026-12-03T12:13:12.756Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Origin Validation Error vulnerability in Apache Camel CometD component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-cometd, CometD's BayeuxServer was instantiated without restricting the allowed transports. Consequently, CometD's legacy JSONP transport (callback-polling) was enabled by default and could not be disabled via endpoint or component configuration. A cross-origin web page could issue GET requests via script tags with ambient browser credentials (such as cookies or TLS client certificates) and read the callback response. Users are advised to upgrade to 4.24.0, 4.22.3, or 4.18.6, where allowedTransports defaults to "websocket,long-polling", or configure allowedTransports explicitly.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-116629.html
* https://issues.apache.org/jira/browse/CAMEL-26335
* https://github.com/apache/camel/pull/28555
* https://github.com/apache/camel/pull/28561
* https://github.com/apache/camel/pull/28562


### Credits
* Federico Mariani (finder)
* Andrea Cosentino (remediation developer)


## Camel-Minio: Producer Silently Ignores Configured Server-Side Encryption Options ## { #CVE-2026-116628 }

CVE-2026-116628 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116628) [\[CVE json\]](./CVE-2026-116628.cve.json) [\[OSV json\]](./CVE-2026-116628.osv.json)



_Last updated: 2026-12-03T12:12:55.406Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Missing Encryption of Sensitive Data vulnerability in Apache Camel Minio component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-minio component (all versions before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), MinioProducer did not apply the configured serverSideEncryption or serverSideEncryptionCustomerKey endpoint options when performing putObject and copyObject operations. When routes were configured with server-side encryption options, objects were uploaded and copied to object storage without encryption at rest. For customer-provided encryption keys (SSE-C), objects could be retrieved without requiring the customer key.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-116628.html
* https://issues.apache.org/jira/browse/CAMEL-26336
* https://github.com/apache/camel/pull/28553
* https://github.com/apache/camel/pull/28615
* https://github.com/apache/camel/pull/28619


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Shiro: Cross-Policy Authentication Bypass via JVM-Global SecurityManager ## { #CVE-2026-116484 }

CVE-2026-116484 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116484) [\[CVE json\]](./CVE-2026-116484.cve.json) [\[OSV json\]](./CVE-2026-116484.osv.json)



_Last updated: 2026-12-03T12:11:24.351Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Shiro component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-shiro (all versions before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), INI-based ShiroSecurityPolicy constructors set their SecurityManager in JVM-global static state, and ShiroSecurityProcessor obtained the subject globally via SecurityUtils.getSubject() rather than from the route's policy. In applications configuring multiple Shiro policies with different realms in the same JVM, credentials valid only in one realm could authenticate on routes protected by another policy.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-116484.html
* https://issues.apache.org/jira/browse/CAMEL-26323
* https://github.com/apache/camel/pull/28522
* https://github.com/apache/camel/pull/28570
* https://github.com/apache/camel/pull/28569


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth: Session Identifier Logged at Default INFO Level and Not Rotated on Authentication ## { #CVE-2026-116379 }

CVE-2026-116379 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116379) [\[CVE json\]](./CVE-2026-116379.cve.json) [\[OSV json\]](./CVE-2026-116379.osv.json)



_Last updated: 2026-12-03T12:11:06.325Z_

### Affected

* Apache Camel from 4.11.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Insertion of Sensitive Information into Log File vulnerability in Apache Camel OAuth component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-oauth component (from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), the default InMemorySessionStore logged newly created session identifiers at the default INFO level. Additionally, upon successful completion of the OAuth authorization code flow callback, the authenticated user profile was attached to the existing session without rotating the session identifier. An actor with read access to application logs could obtain the session identifier and present it in the session cookie to access protected routes as the authenticated user.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-116379.html
* https://issues.apache.org/jira/browse/CAMEL-26319
* https://github.com/apache/camel/pull/28512
* https://github.com/apache/camel/pull/28621
* https://github.com/apache/camel/pull/28616


### Credits
* hataehoon (finder)
* Andrea Cosentino (remediation developer)


## Camel-Stripe: Endpoints with Different Accounts Use API Key of Last Started Producer ## { #CVE-2026-116377 }

CVE-2026-116377 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-116377) [\[CVE json\]](./CVE-2026-116377.cve.json) [\[OSV json\]](./CVE-2026-116377.osv.json)



_Last updated: 2026-12-03T12:10:39.095Z_

### Affected

* Apache Camel from 4.17.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Resource to Wrong Sphere vulnerability in Apache Camel Stripe component.</p><p>This issue affects Apache Camel: from 4.17.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-stripe component (from 4.17.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), StripeProducer configured the API key and API base URL by setting JVM-global Stripe SDK static properties instead of endpoint-scoped options. In an application with multiple Stripe endpoints configured for different accounts or base URLs in the same JVM, operations from one endpoint could be sent using another endpoint's API key or to another endpoint's custom API base.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-116377.html
* https://issues.apache.org/jira/browse/CAMEL-26318
* https://github.com/apache/camel/pull/28510
* https://github.com/apache/camel/pull/28617
* https://github.com/apache/camel/pull/28620


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty-HTTP Endpoint Security Options Mutate Component-Shared Security Configuration ## { #CVE-2026-115689 }

CVE-2026-115689 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115689) [\[CVE json\]](./CVE-2026-115689.cve.json) [\[OSV json\]](./CVE-2026-115689.osv.json)



_Last updated: 2026-12-03T12:10:03.451Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Netty HTTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel camel-netty-http, when NettyHttpSecurityConfiguration is configured on the component, endpoints created by the component shared the same configuration instance. When an endpoint URI specified securityConfiguration.* options (such as disabling authentication for a public route), the component's shared security configuration object was mutated in place. As a result, other routes sharing the component's security configuration could have their authentication disabled or altered, allowing unauthorized callers to access protected endpoints without credentials.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-115689.html
* https://issues.apache.org/jira/browse/CAMEL-26068
* https://github.com/apache/camel/pull/28351
* https://github.com/apache/camel/pull/28366
* https://github.com/apache/camel/pull/28369


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty-HTTP Route Dispatch Across Host Listeners on Shared Port ## { #CVE-2026-115674 }

CVE-2026-115674 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115674) [\[CVE json\]](./CVE-2026-115674.cve.json) [\[OSV json\]](./CVE-2026-115674.osv.json)



_Last updated: 2026-12-03T12:09:47.883Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Access Control vulnerability in Apache Camel Netty HTTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-netty-http maintains server listening sockets per host and port, but multiplexed request dispatch across consumers on the same port using a shared per-port handler. When an application configured multiple netty-http consumers on the same port bound to different host addresses (such as loopback and a public interface, or TLS and plain HTTP), requests received on one listener could be dispatched to consumers bound to another address. An external client could reach routes intended only for loopback interfaces, or access TLS-only routes over an unencrypted plaintext listener on the same port.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. Upgrade to Apache Camel 4.24.0, 4.22.3, or 4.18.6. For deployments unable to upgrade immediately, avoid configuring multiple consumers on the same port with differing host bind addresses or conflicting TLS configurations in camel-netty-http.</p>

### References
* https://camel.apache.org/security/CVE-2026-115674.html
* https://issues.apache.org/jira/browse/CAMEL-26065
* https://github.com/apache/camel/pull/28352
* https://github.com/apache/camel/pull/28516
* https://github.com/apache/camel/pull/28517


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Vert.x Components Silently Discard Custom Restrictive TrustManager Configurations ## { #CVE-2026-115278 }

CVE-2026-115278 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-115278) [\[CVE json\]](./CVE-2026-115278.cve.json) [\[OSV json\]](./CVE-2026-115278.osv.json)



_Last updated: 2026-12-03T12:09:01.620Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Certificate Validation vulnerability in Apache Camel Vert.x components.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel Vert.x components (camel-vertx-common, camel-vertx-http, camel-vertx-websocket, camel-platform-http-vertx), when TLS is configured through SSLContextParameters using a standalone custom TrustManager (such as for certificate pinning or custom certificate validation policies), the Vert.x SSL adapter did not apply the custom TrustManager and fell back to the default trust configuration. As a result, certificates trusted by the fallback trust store could be accepted even if rejected by the configured TrustManager.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-115278.html
* https://issues.apache.org/jira/browse/CAMEL-25964
* https://github.com/apache/camel/pull/28305
* https://github.com/apache/camel/pull/28345
* https://github.com/apache/camel/pull/28346


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-AS2 Cross-Partner MDN Credential and Allow-List Confusion via Shared Per-Port Server Connection ## { #CVE-2026-114367 }

CVE-2026-114367 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-114367) [\[CVE json\]](./CVE-2026-114367.cve.json) [\[OSV json\]](./CVE-2026-114367.osv.json)



_Last updated: 2026-12-03T12:08:32.667Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Resource to Wrong Sphere vulnerability in Apache Camel AS2 component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-as2 keeps one server connection per listening port and builds it from the first endpoint configured on that port. The signing and decrypting material was already selected per request path, but the credentials used to authenticate an asynchronous Message Disposition Notification (mdnUserName, mdnPassword, mdnAccessToken) and the asyncMdnAllowedHosts list were taken from that first endpoint for every consumer on the port. Where a deployment serves several trading partners on one port under different request paths, the receipt for a message sent to another partner's path was therefore delivered with the first partner's credentials, to a sender-chosen address constrained only by the first partner's allow-list, while the other consumer's own credentials and allow-list were ignored without any warning.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS releases stream should upgrade to 4.22.3; users on the 4.18.x LTS releases stream should upgrade to 4.18.6. AS2 consumers that share a port now deliver asynchronous MDNs with their own credentials and allowed-host list. For deployments that cannot upgrade immediately, run one listening port per trading partner (a separate Camel context in the same JVM shares the per-port server connection and does not isolate them), or configure the MDN credentials and asyncMdnAllowedHosts only on the first consumer of a port when every consumer on that port belongs to the same partner. The camel-4.14.x line reached end of life before this fix and does not receive it.</p>

### References
* https://camel.apache.org/security/CVE-2026-114367.html
* https://issues.apache.org/jira/browse/CAMEL-25918
* https://github.com/apache/camel/pull/28274
* https://github.com/apache/camel/pull/28347
* https://github.com/apache/camel/pull/28348


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Google-Mail, -Drive, -Calendar, -Sheets: credential confusion - the component kept one API client built from the credentials of the first endpoint and served it to every endpoint ## { #CVE-2026-113632 }

CVE-2026-113632 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-113632) [\[CVE json\]](./CVE-2026-113632.cve.json) [\[OSV json\]](./CVE-2026-113632.osv.json)



_Last updated: 2026-12-03T12:07:55.541Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0
* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0
* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0
* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Data Element to Wrong Session vulnerability in Apache Camel Google Mail, Google Drive, Google Calendar and Google Sheets components.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The google-mail, google-mail-stream, google-drive, google-calendar, google-calendar-stream, google-sheets and google-sheets-stream components created a single Google API client per component, from the credentials (clientId, clientSecret, refreshToken or accessToken, or serviceAccountKey with delegate) of the first endpoint that needed one, and handed that client to every other endpoint of the component regardless of the credentials configured on it. In an application whose routes use several Google accounts, every endpoint therefore acted as the first account: messages were read and sent in its mailbox, and files, events and spreadsheets were read and changed in it, without any log entry. An application that uses a single Google account is not affected.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-113632.html
* https://issues.apache.org/jira/browse/CAMEL-25889
* https://github.com/apache/camel/pull/28217
* https://github.com/apache/camel/pull/28439
* https://github.com/apache/camel/pull/28442


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-XSLT-Saxon: XML external entity processing - XsltSaxonAggregationStrategy built a Saxon TransformerFactory without external-access restrictions ## { #CVE-2026-112253 }

CVE-2026-112253 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-112253) [\[CVE json\]](./CVE-2026-112253.cve.json) [\[OSV json\]](./CVE-2026-112253.osv.json)



_Last updated: 2026-12-03T12:07:42.991Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Camel XSLT Saxon component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>Apache Camel's camel-xslt-saxon XsltSaxonAggregationStrategy built its Saxon TransformerFactory without the external-access restrictions Camel applies to its other XML transformers (FEATURE_SECURE_PROCESSING and the ACCESS_EXTERNAL_DTD and ACCESS_EXTERNAL_STYLESHEET limits), so a DTD or external entity contained in an already-Source message body being aggregated was resolved during the transformation. A message whose body was an XML Source and carried an external entity or DTD reference could therefore trigger XML External Entity (XXE) processing, such as reading local files or performing server-side requests, when it was aggregated through XsltSaxonAggregationStrategy. The fixed releases configure the Saxon TransformerFactory with the same secure-processing and external-access restrictions Camel applies to its other XML transformers.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-112253.html
* https://issues.apache.org/jira/browse/CAMEL-25827
* https://github.com/apache/camel/pull/28160
* https://github.com/apache/camel/pull/28557
* https://github.com/apache/camel/pull/28558


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Smooks XML External Entity Processing and File Disclosure via Message Bodies Already Converted to a Smooks Source (Incomplete Fix for CVE-2026-88901) ## { #CVE-2026-112194 }

CVE-2026-112194 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-112194) [\[CVE json\]](./CVE-2026-112194.cve.json) [\[OSV json\]](./CVE-2026-112194.osv.json)



_Last updated: 2026-12-03T12:07:25.046Z_

### Affected

* Apache Camel from 4.7.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Camel Smooks component.</p><p>This issue affects Apache Camel: from 4.7.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>Improper Restriction of XML External Entity Reference in the Smooks component (camel-smooks) of Apache Camel allows an attacker who supplies the XML message body to read local files, or to cause requests to hosts the document names, when the route passes that body to the Smooks component or SmooksProcessor already converted to a Smooks Source, such as a StringSource, StreamSource, ReaderSource, ByteSource or URLSource. The fix for CVE-2026-88901 parses the XML body with a hardened parser only when the body is not already a Smooks Source, so such a body is still parsed by the default Smooks XML reader, which resolves external entities, even when allowExternalEntities is left at its default of false; configurations that declare their own reader, such as EDI, CSV or JSON, are not affected. This issue affects Apache Camel: from 4.7.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0; users are recommended to upgrade to version 4.24.0, or to 4.22.3 or 4.18.6 on the LTS streams, which fix the issue.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-112194.html
* https://issues.apache.org/jira/browse/CAMEL-25787
* https://github.com/apache/camel/pull/28095
* https://github.com/apache/camel/pull/28158
* https://github.com/apache/camel/pull/28161


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-111580 }

CVE-2026-111580 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111580) [\[CVE json\]](./CVE-2026-111580.cve.json) [\[OSV json\]](./CVE-2026-111580.osv.json)



_Last updated: 2026-12-03T12:06:40.270Z_

### Affected

* Apache Camel from 4.0.0 before 4.24.0


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Netty component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.24.0.</p><p>A synchronous Apache Camel camel-netty consumer (plain TCP or UDP) that failed to process an inbound message could place the internal processing exception in the reply returned to the remote client, disclosing internal exception type, message and related application detail across the consumer boundary when the consumer is configured with a textline or object-capable codec. A new muteException consumer option, enabled by default from Apache Camel 4.24.0, returns a generic error instead of the internal exception. This issue affects camel-netty from 4.0.0 before 4.24.0; users on earlier 4.x releases, including the 4.18.x and 4.22.x maintenance lines, should upgrade to 4.24.0.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-111580.html
* https://issues.apache.org/jira/browse/CAMEL-25902
* https://github.com/apache/camel/pull/28222


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-OpenSearch discloses configured credentials to cross-origin redirect targets ## { #CVE-2026-111558 }

CVE-2026-111558 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111558) [\[CVE json\]](./CVE-2026-111558.cve.json) [\[OSV json\]](./CVE-2026-111558.osv.json)



_Last updated: 2026-12-03T12:06:29.841Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel OpenSearch component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-opensearch followed cross-origin redirects and re-sent the configured credentials to the redirect target, disclosing them to a host the operator did not configure. The fixed releases bind the credentials to the configured host and do not forward them on a cross-origin redirect.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-111558.html
* https://issues.apache.org/jira/browse/CAMEL-25708
* https://github.com/apache/camel/pull/27948
* https://github.com/apache/camel/pull/28050
* https://github.com/apache/camel/pull/28051


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Elasticsearch-Rest-Client discloses configured credentials to cross-origin redirect targets ## { #CVE-2026-111557 }

CVE-2026-111557 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111557) [\[CVE json\]](./CVE-2026-111557.cve.json) [\[OSV json\]](./CVE-2026-111557.osv.json)



_Last updated: 2026-12-03T12:04:29.739Z_

### Affected

* Apache Camel from 4.3.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Elasticsearch Rest Client component.</p><p>This issue affects Apache Camel: from 4.3.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-elasticsearch-rest-client followed cross-origin redirects and re-sent the configured credentials to the redirect target, disclosing them to a host the operator did not configure. The fixed releases bind the credentials to the configured host and do not forward them on a cross-origin redirect.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-111557.html
* https://issues.apache.org/jira/browse/CAMEL-25707
* https://github.com/apache/camel/pull/27949
* https://github.com/apache/camel/pull/28050
* https://github.com/apache/camel/pull/28051


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Elasticsearch discloses configured credentials to cross-origin redirect targets ## { #CVE-2026-111556 }

CVE-2026-111556 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111556) [\[CVE json\]](./CVE-2026-111556.cve.json) [\[OSV json\]](./CVE-2026-111556.osv.json)



_Last updated: 2026-12-03T12:04:07.594Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Elasticsearch component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-elasticsearch followed cross-origin redirects and re-sent the configured credentials to the redirect target, disclosing them to a host the operator did not configure. The fixed releases bind the credentials to the configured host and do not forward them to a cross-origin redirect target.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-111556.html
* https://issues.apache.org/jira/browse/CAMEL-25706
* https://github.com/apache/camel/pull/27946
* https://github.com/apache/camel/pull/28050
* https://github.com/apache/camel/pull/28051


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Undertow: the HTTP producer decoded percent-encoded characters in the request path and query, allowing CRLF injection into the requests it sent ## { #CVE-2026-111476 }

CVE-2026-111476 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-111476) [\[CVE json\]](./CVE-2026-111476.cve.json) [\[OSV json\]](./CVE-2026-111476.osv.json)



_Last updated: 2026-12-03T12:02:56.433Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in Apache Camel Undertow component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The Apache Camel camel-undertow HTTP producer built the path and query of its outbound requests from the decoded form of the target URI, so percent-encoded characters supplied through the request path and query (or through REST query-parameter values) were decoded before Undertow's HTTP client wrote the outgoing request, which it does without validation. A remote client of a route that forwards to a camel-undertow producer could thereby influence the structure of the request the producer sent to the backend. The issue is fixed by rejecting request targets and header values that contain control characters.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-111476.html
* https://issues.apache.org/jira/browse/CAMEL-25704
* https://github.com/apache/camel/pull/27944
* https://github.com/apache/camel/pull/28065
* https://github.com/apache/camel/pull/28064


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Milo OPC UA Client Does Not Validate the OPC UA Server Certificate ## { #CVE-2026-110481 }

CVE-2026-110481 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110481) [\[CVE json\]](./CVE-2026-110481.cve.json) [\[OSV json\]](./CVE-2026-110481.osv.json)



_Last updated: 2026-12-03T12:02:28.163Z_

### Affected

* Apache Camel from 4.16.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Certificate Validation vulnerability in Apache Camel Milo component.</p><p>This issue affects Apache Camel: from 4.16.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The Apache Camel camel-milo OPC UA client - and the camel-milo browse consumer, which shares its configuration - did not install a certificate validator, so Eclipse Milo's default validator was used and the OPC UA server's certificate was not validated against a trust list even when a secure (non-None) OPC UA security policy was selected, and no configuration option was available to enable validation. The fixed releases validate the server certificate against a configured trust list (file-based trust list, an explicit validator bean, or an explicit insecure opt-in) and make a secured endpoint fail when no trust material is configured.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-110481.html
* https://issues.apache.org/jira/browse/CAMEL-25645
* https://github.com/apache/camel/pull/27824
* https://github.com/apache/camel/pull/28053
* https://github.com/apache/camel/pull/28054


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-SSH Host Key Verification Bypass via Substring Matching of known_hosts Entries ## { #CVE-2026-110480 }

CVE-2026-110480 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110480) [\[CVE json\]](./CVE-2026-110480.cve.json) [\[OSV json\]](./CVE-2026-110480.osv.json)



_Last updated: 2026-12-03T12:00:48.452Z_

### Affected

* Apache Camel from 2.20.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Incorrect Comparison and Authentication Bypass by Spoofing vulnerability in Apache Camel SSH component.</p><p>This issue affects Apache Camel: from 2.20.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel's camel-ssh component, the ResourceBasedSSHKeyVerifier used when a knownHostsResource is configured selected the server's trusted key by matching the connecting host against known_hosts entries with substring comparison and first-match-wins, instead of OpenSSH host-pattern semantics applied to the configured connection host. As a result the public key listed for a different but textually overlapping entry could be accepted when validating the server the client connects to, so host-key verification could confirm the wrong server's identity even with strict checking (failOnUnknownHost=true) enabled. This is fixed in 4.18.6, 4.22.3 and 4.24.0, which match the configured host with OpenSSH-compatible patterns (globbing, negation, hashed and revoked entries, all lines considered) and fail closed on an unreadable resource or entry.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-110480.html
* https://issues.apache.org/jira/browse/CAMEL-25644
* https://github.com/apache/camel/pull/27821
* https://github.com/apache/camel/pull/28215
* https://github.com/apache/camel/pull/28218


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-GraphQL follows cross-origin redirects and re-sends the configured credentials to the new origin ## { #CVE-2026-110477 }

CVE-2026-110477 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110477) [\[CVE json\]](./CVE-2026-110477.cve.json) [\[OSV json\]](./CVE-2026-110477.osv.json)



_Last updated: 2026-12-03T12:00:05.436Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel GraphQL component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>camel-graphql sent the configured accessToken or basic credentials with every request, including a request to another origin that an HTTP redirect pointed to, disclosing them to an origin the operator did not configure. From 4.0.0 to 4.18.5 the component followed redirects by default; from 4.19.0 it follows them only when followRedirects is enabled on the http component it uses. The fixed releases send the credentials only to the scheme, host and port of httpUri.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-110477.html
* https://issues.apache.org/jira/browse/CAMEL-25638
* https://github.com/apache/camel/pull/27819
* https://github.com/apache/camel/pull/27865
* https://github.com/apache/camel/pull/27866


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-PQC: shared secret confusion between concurrent exchanges - one KeyGenerator instance, and for the hybrid operations one KeyAgreement instance, was shared across concurrent key encapsulation operations without synchronization ## { #CVE-2026-110471 }

CVE-2026-110471 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-110471) [\[CVE json\]](./CVE-2026-110471.cve.json) [\[OSV json\]](./CVE-2026-110471.osv.json)



_Last updated: 2026-12-03T11:59:50.263Z_

### Affected

* Apache Camel from 4.12.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Concurrent Execution using Shared Resource with Improper Synchronization ('Race Condition') vulnerability in Apache Camel PQC component.</p><p>This issue affects Apache Camel: from 4.12.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>The key encapsulation operations of the camel-pqc component, including the hybrid ones, and the PQC data format used a single javax.crypto.KeyGenerator instance, and the hybrid operations a single KeyAgreement instance, for every exchange without synchronizing access. A key encapsulation KeyGenerator is stateful and is not thread safe: it is initialised either to generate an encapsulation or to extract one, and then produces its result from that state. With concurrent exchanges sharing one instance, the initialisation of one operation and the generation of another interleave, so an operation can return the encapsulation and the secret key that belong to another exchange, which leaves data encrypted under a secret that another party holds, or it can fail. In the hybrid operations the classical key agreement keeps the combined secret unknown to the other party, so the outcome there is a failed exchange. The data format is affected in its default configuration, and so is a KeyGenerator registered as a bean, which is autowired into every pqc endpoint. Reaching it requires concurrent traffic through the same endpoint or data format, which is the ordinary condition for a Camel route under load.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. The fixed releases use a new KeyGenerator (and, for the hybrid operations, a new KeyAgreement) for every operation when Camel creates the instance itself, and a configured instance is used by one exchange at a time. For deployments that cannot upgrade immediately, restrict the affected route to a single concurrent consumer so that no two exchanges use the instance at once.</p>

### References
* https://camel.apache.org/security/CVE-2026-110471.html
* https://issues.apache.org/jira/browse/CAMEL-25603
* https://github.com/apache/camel/pull/27768
* https://github.com/apache/camel/pull/27905
* https://github.com/apache/camel/pull/27884


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Chunk expands untrusted message data as template code, disclosing other headers and variables ## { #CVE-2026-109146 }

CVE-2026-109146 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109146) [\[CVE json\]](./CVE-2026-109146.cve.json) [\[OSV json\]](./CVE-2026-109146.osv.json)



_Last updated: 2026-12-03T11:59:31.243Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Neutralization of Special Elements Used in a Template Engine vulnerability in Apache Camel Chunk component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>camel-chunk re-parsed untrusted message body and header content as Chunk template code, so template directives contained in attacker-controlled data were evaluated and could read other message headers and template variables. The fixed releases render the message data literally instead of re-parsing it as a template.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-109146.html
* https://issues.apache.org/jira/browse/CAMEL-25585
* https://github.com/apache/camel/pull/27721
* https://github.com/apache/camel/pull/27868
* https://github.com/apache/camel/pull/27873


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-LRA server-side request forgery through an untrusted Long-Running-Action header ## { #CVE-2026-109130 }

CVE-2026-109130 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109130) [\[CVE json\]](./CVE-2026-109130.cve.json) [\[OSV json\]](./CVE-2026-109130.osv.json)



_Last updated: 2026-12-03T11:57:11.385Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Server-Side Request Forgery (SSRF) vulnerability in Apache Camel LRA component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>In camel-lra, the Long-Running-Action header supplied with an incoming request was trusted to identify the LRA coordinator, so an untrusted header value could make the component join or contact an attacker-chosen coordinator URL, a server-side request forgery against hosts reachable from the Camel process. The fixed releases only join LRAs hosted by the configured LRA coordinator.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-109130.html
* https://issues.apache.org/jira/browse/CAMEL-25584
* https://github.com/apache/camel/pull/27725
* https://github.com/apache/camel/pull/27769
* https://github.com/apache/camel/pull/27772


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-LRA participant callbacks are unauthenticated, so a remote caller can trigger the compensation and completion steps ## { #CVE-2026-109128 }

CVE-2026-109128 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109128) [\[CVE json\]](./CVE-2026-109128.cve.json) [\[OSV json\]](./CVE-2026-109128.osv.json)



_Last updated: 2026-12-03T11:56:41.899Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Missing Authentication for Critical Function vulnerability in Apache Camel LRA component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>In camel-lra, the participant callbacks that the LRA coordinator invokes to compensate or complete a long-running action were not authenticated, so an unauthenticated caller who could reach the callback endpoints could invoke the registered compensation and completion steps of a long-running action directly, driving the participant's business logic without going through the coordinator. The fixed releases verify participant callbacks with an optional shared secret.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. After upgrading, set the callbackSecret option of the LRA saga service (camel.lra.callbackSecret) so that the participant callbacks are signed and verified. The option is not set by default: without it the callbacks are still accepted unverified and a warning is logged at startup, so the participant endpoints must only be reachable by the LRA coordinator.</p>

### References
* https://camel.apache.org/security/CVE-2026-109128.html
* https://issues.apache.org/jira/browse/CAMEL-25578
* https://github.com/apache/camel/pull/27719
* https://github.com/apache/camel/pull/27804
* https://github.com/apache/camel/pull/27811


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth login cross-site request forgery because the bearer token processor was stateful and bound token request parameters to the browser session ## { #CVE-2026-109120 }

CVE-2026-109120 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109120) [\[CVE json\]](./CVE-2026-109120.cve.json) [\[OSV json\]](./CVE-2026-109120.osv.json)



_Last updated: 2026-12-03T11:56:31.699Z_

### Affected

* Apache Camel from 4.11.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Cross-Site Request Forgery (CSRF) vulnerability in Apache Camel OAuth component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>camel-oauth's OAuthBearerTokenProcessor was stateful and bound the bearer token request parameters it read to the browser session, so an attacker could cause bearer token request parameters to be bound to a victim's browser session, a login cross-site request forgery that let the victim operate under an identity the attacker influenced. The fixed releases make OAuthBearerTokenProcessor stateless and read the credentials per request instead of binding them to the session.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-109120.html
* https://issues.apache.org/jira/browse/CAMEL-25568
* https://github.com/apache/camel/pull/27718
* https://github.com/apache/camel/pull/27782
* https://github.com/apache/camel/pull/27783


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Telegram webhook accepts unauthenticated updates on a predictable default path ## { #CVE-2026-109112 }

CVE-2026-109112 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-109112) [\[CVE json\]](./CVE-2026-109112.cve.json) [\[OSV json\]](./CVE-2026-109112.osv.json)



_Last updated: 2026-12-03T11:56:20.630Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Missing Authentication for Critical Function vulnerability in Apache Camel Telegram component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.</p><p>When the Telegram bot token was configured on the camel-telegram component, the webhook consumer accepted updates on a predictable default path without verifying that they came from Telegram, so a party able to reach the path could post crafted updates that the route processed as genuine. The fixed releases verify the Telegram Bot API secret token on webhook updates.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. When Camel registers the webhook at startup (webhookAutoRegister=true, the default), nothing else is needed. When the webhook is registered in another way, register it again with the secret token (see the webhookSecretToken option), otherwise the upgraded consumer rejects the updates.</p>

### References
* https://camel.apache.org/security/CVE-2026-109112.html
* https://issues.apache.org/jira/browse/CAMEL-25564
* https://github.com/apache/camel/pull/27716
* https://github.com/apache/camel/pull/27781
* https://github.com/apache/camel/pull/27778


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Thrift: the SSL consumer does not fully apply the configured SSL settings, so the configured trust managers and the required client authentication are not enforced on the consumer ## { #CVE-2026-107505 }

CVE-2026-107505 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107505) [\[CVE json\]](./CVE-2026-107505.cve.json) [\[OSV json\]](./CVE-2026-107505.osv.json)



_Last updated: 2026-12-03T11:56:11.203Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Thrift component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The camel-thrift SSL consumer built its TLS listener from the key store alone, so the trust managers and the required-client-authentication setting that the operator configured through Camel's SSLContextParameters were not applied by the consumer. A consumer configured for mutual TLS therefore did not enforce the client-certificate requirement its configuration had set, and the protected key was opened with the key-store password rather than the key-manager key password. The fix rebuilds the server socket from the full SSLContextParameters so the configured trust managers and the need/want client-authentication setting are applied.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-107505.html
* https://issues.apache.org/jira/browse/CAMEL-25461
* https://github.com/apache/camel/pull/28154
* https://github.com/apache/camel/pull/28226
* https://github.com/apache/camel/pull/28236


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-A2A derives the task owner from a shared API key or a missing token subject, exposing tasks across callers ## { #CVE-2026-107489 }

CVE-2026-107489 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107489) [\[CVE json\]](./CVE-2026-107489.cve.json) [\[OSV json\]](./CVE-2026-107489.osv.json)



_Last updated: 2026-12-03T11:54:45.781Z_

### Affected

* Apache Camel from 4.21.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel A2A component.</p><p>This issue affects Apache Camel: from 4.21.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>camel-a2a derived the task owner from a shared API key, or from a missing subject claim when the token had none, so tasks were not isolated per authenticated caller and one caller could see or act on another caller's tasks. The fixed releases derive the caller profile so tasks are scoped to the authenticated caller.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3.</p>

### References
* https://camel.apache.org/security/CVE-2026-107489.html
* https://issues.apache.org/jira/browse/CAMEL-25458
* https://github.com/apache/camel/pull/28155
* https://github.com/apache/camel/pull/28221


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Thrift Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-107487 }

CVE-2026-107487 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107487) [\[CVE json\]](./CVE-2026-107487.cve.json) [\[OSV json\]](./CVE-2026-107487.osv.json)



_Last updated: 2026-12-03T11:54:29.390Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Thrift component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>The Apache Camel camel-thrift component runs a Thrift RPC server for its consumer. When processing of an inbound call failed, the consumer returned the route's own exception - including its internal message - to the remote (untrusted) client, disclosing internal application and Exchange state across the consumer's trust boundary. A new muteException consumer option, enabled by default, now answers an undeclared failure with a generic Thrift error while still returning exceptions that are declared in the service IDL, so clients written against the contract keep working.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-107487.html
* https://issues.apache.org/jira/browse/CAMEL-25460
* https://github.com/apache/camel/pull/28154
* https://github.com/apache/camel/pull/28226
* https://github.com/apache/camel/pull/28236


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Thrift: a consumer configured for the SSL negotiation type in the default asynchronous mode started a plaintext server, and the unsupported SASL negotiation type was silently treated as plaintext on both the consumer and the producer ## { #CVE-2026-107486 }

CVE-2026-107486 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107486) [\[CVE json\]](./CVE-2026-107486.cve.json) [\[OSV json\]](./CVE-2026-107486.osv.json)



_Last updated: 2026-12-03T11:53:53.869Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Cleartext Transmission of Sensitive Information vulnerability in Apache Camel Thrift component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In the camel-thrift component of Apache Camel, a consumer configured with the SSL negotiation type while left in the default asynchronous mode (synchronous=false) started its server without TLS, and the SASL negotiation type - documented as not implemented - was silently treated as plaintext on both the consumer and the producer. A transport that the operator had configured to be secure therefore ran in cleartext instead of the component refusing to start. The fix makes both configurations fail closed at startup.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-107486.html
* https://issues.apache.org/jira/browse/CAMEL-25459
* https://github.com/apache/camel/pull/28154
* https://github.com/apache/camel/pull/28226
* https://github.com/apache/camel/pull/28236


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## Camel-Platform-HTTP-Main management server access restrictions are not applied when it shares the HTTP server port ## { #CVE-2026-107485 }

CVE-2026-107485 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-107485) [\[CVE json\]](./CVE-2026-107485.cve.json) [\[OSV json\]](./CVE-2026-107485.osv.json)



_Last updated: 2026-12-03T11:53:42.639Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.3
* Apache Camel from 4.23.0 before 4.24.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Platform HTTP Main component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.</p><p>In Apache Camel's camel-platform-http-main, when the Camel Main application HTTP server and the management HTTP server are configured to share the same port, the management server's own access restrictions (host binding, context path, TLS, and authentication) are not applied to the shared server. As a result the management endpoints can be served under the broader application-server exposure instead of the operator's configured management boundary. This issue affects Apache Camel from 4.14.0; users should upgrade to 4.18.6, 4.22.3 or 4.24.0 depending on their release line.</p><p>Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-107485.html
* https://issues.apache.org/jira/browse/CAMEL-25462
* https://github.com/apache/camel/pull/28175
* https://github.com/apache/camel/pull/28216
* https://github.com/apache/camel/pull/28233


### Credits
* Shashank Mohan Jain (finder)
* Andrea Cosentino (remediation developer)


## camel-netty-http matches security-constraint roles by substring instead of exact value ## { #CVE-2026-105968 }

CVE-2026-105968 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-105968) [\[CVE json\]](./CVE-2026-105968.cve.json) [\[OSV json\]](./CVE-2026-105968.osv.json)



_Last updated: 2026-12-02T09:16:00.628Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Improper Authorization vulnerability in Apache Camel Netty HTTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.</p><p>Camel-netty-http compared security-constraint roles using substring matching rather than exact comparison, so an authenticated user whose role name was a substring of a required role (for example a user holding "admin" against a constraint requiring "superadmin") could satisfy a constraint it should not, bypassing the intended authorization. The fixed releases match constraint roles by exact value.</p><p>Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0.</p>

### References
* https://camel.apache.org/security/CVE-2026-105968.html
* https://issues.apache.org/jira/browse/CAMEL-25376
* https://github.com/apache/camel/pull/27432
* https://github.com/apache/camel/pull/27441
* https://github.com/apache/camel/pull/27481


### Credits
* Yuval Saggie and Mor Weinberger (powered by Echo Frontier) (finder)
* Andrea Cosentino (remediation developer)


## camel-undertow does not enforce the security provider and allowed roles on WebSocket endpoints ## { #CVE-2026-105966 }

CVE-2026-105966 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-105966) [\[CVE json\]](./CVE-2026-105966.cve.json) [\[OSV json\]](./CVE-2026-105966.osv.json)



_Last updated: 2026-12-02T09:16:51.198Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Missing Authorization vulnerability in Apache Camel Undertow component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.</p><p>Camel-undertow did not enforce the configured securityProvider and allowedRoles on WebSocket endpoints, so a client could open a WebSocket consumer without passing the authentication and role checks that apply to the HTTP endpoints, reaching a route intended to be protected. The fixed releases run the security-constraint checks for WebSocket consumers as well.</p><p>Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0.</p>

### References
* https://camel.apache.org/security/CVE-2026-105966.html
* https://issues.apache.org/jira/browse/CAMEL-25375
* https://github.com/apache/camel/pull/27435
* https://github.com/apache/camel/pull/27489
* https://github.com/apache/camel/pull/27492


### Credits
* Yuval Saggie and Mor Weinberger (powered by Echo Frontier) (finder)
* Andrea Cosentino (remediation developer)


## camel-spring-ws does not apply the HeaderFilterStrategy to outbound SOAP responses, disclosing Camel-internal headers to clients ## { #CVE-2026-103873 }

CVE-2026-103873 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103873) [\[CVE json\]](./CVE-2026-103873.cve.json) [\[OSV json\]](./CVE-2026-103873.osv.json)



_Last updated: 2026-11-30T15:40:40.478Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.6
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Spring-Ws component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.</p><p>In camel-spring-ws, the configured HeaderFilterStrategy was not applied to outbound SOAP responses, so Camel-internal headers (names beginning with Camel, camel or org.apache.camel.) that were set on the exchange during routing were copied into the SOAP response returned to the remote client. A remote client could therefore observe internal routing state that should not leave the application. The fixed releases apply the outbound header filter to SOAP responses so that Camel-internal headers are not disclosed.</p><p>Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0. As a workaround, a removeHeaders EIP can be used before the response is produced to strip the Camel-internal headers.</p>

### References
* https://camel.apache.org/security/CVE-2026-103873.html
* https://issues.apache.org/jira/browse/CAMEL-25340
* https://github.com/apache/camel/pull/27377
* https://github.com/apache/camel/pull/27423
* https://github.com/apache/camel/pull/27424


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)
* Claude Security (tool)


## unvalidated Kubernetes resources applied from a project's kubernetes.yaml ## { #CVE-2026-103413 }

CVE-2026-103413 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103413) [\[CVE json\]](./CVE-2026-103413.cve.json) [\[OSV json\]](./CVE-2026-103413.osv.json)



_Last updated: 2026-10-09T12:53:54.572Z_

### Affected

* Apache Camel Karavan from 4.0.0 before 4.22.1


### Description

<p>Improper input validation vulnerability in Apache Camel Karavan.</p><p>When a deployment was started, Karavan unmarshalled a project's `kubernetes.yaml` and applied every resource it contained to the cluster without restricting the resource kinds, without rejecting security-sensitive pod options, and without pinning the target namespace. An authenticated user of any role could therefore have Karavan apply arbitrary Kubernetes resources within the reach of its service account, including pods requesting hostNetwork, hostPID, hostIPC, hostPath volumes, host ports, privileged containers, privilege escalation or added capabilities.</p><p>This issue affects Apache Camel Karavan: from 4.0.0 before 4.22.1.</p><p>Users are recommended to upgrade to version 4.22.1, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-103413.html
* https://github.com/apache/camel-karavan/commit/a773db372eab9f180110ad6129d58004a1bce571


### Credits
* MopMonk-AI (reporter)
* Marat Gubaidullin (remediation developer)
* Andrea Cosentino (coordinator)


## project file name path traversal when committing a project to Git ## { #CVE-2026-103412 }

CVE-2026-103412 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-103412) [\[CVE json\]](./CVE-2026-103412.cve.json) [\[OSV json\]](./CVE-2026-103412.osv.json)



_Last updated: 2026-10-09T12:53:10.953Z_

### Affected

* Apache Camel Karavan from 3.18.0 before 4.22.1


### Description

<p>Improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Apache Camel Karavan.</p><p>A project file name supplied through the project file API was used verbatim as a path segment when the project was written to the working copy for a Git commit, so a name containing `../` sequences caused the file content to be written outside the project directory, to any location writable by the Karavan process. An authenticated user of any role could use this to overwrite application configuration or files on the application classpath and so execute code in the Karavan container.</p><p>This issue affects Apache Camel Karavan: from 3.18.0 before 4.22.1.</p><p>Users are recommended to upgrade to version 4.22.1, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-103412.html
* https://github.com/apache/camel-karavan/commit/5e4252494817af0cd2697216bd02f361037fedcf


### Credits
* CyberLeo (reporter)
* Marat Gubaidullin (remediation developer)
* Andrea Cosentino (coordinator)


## Camel-CoAP Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-101259 }

CVE-2026-101259 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-101259) [\[CVE json\]](./CVE-2026-101259.cve.json) [\[OSV json\]](./CVE-2026-101259.osv.json)



_Last updated: 2026-10-26T08:36:31.157Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel CoAP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>When the CoAP consumer could not build its response once the route had completed, CamelCoapResource caught the resulting exception and sent its message back to the CoAP client as the payload of a 5.00 Internal Server Error response. The typical case is a type conversion failure: the consumer converts the final message body to the byte[] payload, and the CamelCoapMaxAge and CamelCoapETag headers to their types, after the route has returned, and therefore outside the route's error handler. On the affected releases the message of such a failure names the class of the value being converted, carries the value's string form, and ends with the class name and message of the underlying cause, so a remote CoAP client could read internal detail about the deployment: class and package names, the string form of the value, such as the path of a file body, and whatever the cause carries, which in practice can include paths, host names and connection detail of a backend. The consumer had no option to suppress this, unlike the HTTP consumers, which offer a muteException option for that purpose. The exception raised by a failing route was not sent: the consumer did not check whether the exchange had failed, and answered a route failure with 2.05 Content and whatever body the message held at that point. Reaching the disclosure therefore requires a route whose completed response a remote client can make unconvertible, which depends on how the route is written.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier, and the 4.15.x to 4.17.x and 4.19.x to 4.21.x release lines, reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. The upgrade is enough on its own: the new muteException consumer option defaults to true on all three fixed release lines, so the error response carries no payload without any configuration change. For deployments that cannot upgrade immediately, make sure the response can always be built once the route has completed: convert the body to byte[] or String as the last step of each route that consumes from a coap endpoint, for example with convertBodyTo, give the CamelCoapMaxAge and CamelCoapETag headers only values of their own types, and add an onException handler that marks the failure as handled and sets the response body explicitly, so that a conversion failure is raised and replaced inside the route rather than in the consumer.</p>

### References
* https://camel.apache.org/security/CVE-2026-101259.html
* https://issues.apache.org/jira/browse/CAMEL-25087
* https://github.com/apache/camel/pull/26994
* https://github.com/apache/camel/pull/27046
* https://github.com/apache/camel/pull/27048
* https://camel.apache.org/security/CVE-2026-84180.html
* https://camel.apache.org/security/CVE-2026-85246.html
* https://camel.apache.org/security/CVE-2026-85257.html
* https://camel.apache.org/security/CVE-2026-85315.html


### Credits
* Zhixi "Jace" Sun, independent security researcher (finder)
* Andrea Cosentino (remediation developer)


## Camel-AWS2-S3 Producer Evaluates Untrusted S3 Object Keys From the CamelAwsS3Key Header as Simple Expressions ## { #CVE-2026-95664 }

CVE-2026-95664 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-95664) [\[CVE json\]](./CVE-2026-95664.cve.json) [\[OSV json\]](./CVE-2026-95664.osv.json)



_Last updated: 2026-10-26T08:40:29.466Z_

### Affected

* Apache Camel from 4.8.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Camel AWS2-s3 component.</p><p>This issue affects Apache Camel: from 4.8.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>For the object it uploads, reads or deletes, the camel-aws2-s3 producer takes the key from the CamelAwsS3Key message header and falls back to the keyName option configured on the endpoint only when that header is absent. Since 4.8.0, AWS2S3Utils.determineKey() also passed the resulting value to the Simple language whenever it contained ${ or $simple{, so that a route could use a dynamic key, and the evaluation applied to a value taken from the header as well as to the configured option. The header is not route configuration, however: the aws2-s3 consumer sets CamelAwsS3Key on the exchanges it creates to the key of the object it read, that is, the name of the object in the bucket. In a route that does nothing more than consume from one aws2-s3 endpoint and produce to another, the name of each consumed object therefore reached the producer, and a name containing either marker was evaluated as an expression, although the route author never asked for any evaluation, and configuring keyName on the producer did not prevent it, because the header took precedence. A key that a route copied into the header from other message content was evaluated in the same way. Anyone able to choose the name of an object in a bucket that such a route consumes, typically a principal allowed to upload to that bucket, could therefore have Simple expressions of their choosing evaluated in the Camel process. The Simple language can read JVM system properties, environment variables and configuration properties, which commonly carry credentials, and, where camel-bean is on the classpath, invoke methods on beans in the registry. The evaluated result became the key the producer used, so reading a value back additionally required the ability to see object names in the destination bucket, while a method invocation took effect without it; together with the need to name an object in a consumed bucket, this is why the severity is assessed medium. The bucket name went through the same evaluation, but the consumer only ever places the bucket configured on its own endpoint in a bucket header, never a value derived from a remote object, so the bucket name was not reachable in this way. Releases before 4.8.0 used the key from the header as given and are not affected.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.8.x to 4.17.x and 4.19.x to 4.21.x release lines reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. After upgrading, a key or bucket name supplied through a message header is used literally, so a route that put an unevaluated Simple expression in the CamelAwsS3Key or CamelAwsS3OverrideBucketName header must evaluate it in the route instead, for example with setHeader and simple(), or configure it as the keyName or bucketName option of the endpoint. For deployments that cannot upgrade immediately, do not let a key derived from an object name or from other untrusted message content reach an aws2-s3 producer unchecked: in routes that pass exchanges from an aws2-s3 consumer to an aws2-s3 producer, either remove the CamelAwsS3Key header before the producer with removeHeader(“CamelAwsS3Key”), so that the keyName configured on the endpoint is used, or reject exchanges whose CamelAwsS3Key header contains ${ or $simple{. Configuring keyName alone is not a workaround, because the header takes precedence over it. As defence in depth, allow only trusted principals to write to buckets that Camel routes consume.</p>

### References
* https://camel.apache.org/security/CVE-2026-95664.html
* https://issues.apache.org/jira/browse/CAMEL-24901
* https://github.com/apache/camel/pull/26746
* https://github.com/apache/camel/pull/26840
* https://github.com/apache/camel/pull/26842
* https://github.com/apache/camel/pull/26841
* https://github.com/apache/camel/pull/26889
* https://issues.apache.org/jira/browse/CAMEL-20971
* https://camel.apache.org/security/CVE-2026-78164.html
* https://camel.apache.org/security/CVE-2026-83531.html
* https://camel.apache.org/security/CVE-2025-27636.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Camel-Keycloak Security Policy Accepts Expired Access Tokens Because Cached Token Introspection Results Are Not Bounded by the Token Expiry ## { #CVE-2026-95663 }

CVE-2026-95663 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-95663) [\[CVE json\]](./CVE-2026-95663.cve.json) [\[OSV json\]](./CVE-2026-95663.osv.json)



_Last updated: 2026-10-26T08:42:12.055Z_

### Affected

* Apache Camel from 4.16.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Insufficient Session Expiration vulnerability in Apache Camel Keycloak component.</p><p>This issue affects Apache Camel: from 4.16.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>When token introspection is enabled on the camel-keycloak KeycloakSecurityPolicy (useTokenIntrospection=true), the security processor validates the access token of a request by sending it to Keycloak's OAuth 2.0 token introspection endpoint, and accepts the token while the response reports it as active. The introspection endpoint reports a token as inactive once its exp (expiration) time has passed, so on this path the active flag is what enforces token expiry. Introspection results are cached by default (introspectionCacheEnabled=true, introspectionCacheTtl=60 seconds), and both cache implementations shipped with the component, ConcurrentMapTokenCache and CaffeineTokenCache, expired an entry a fixed time after it was inserted, without bounding that lifetime by the exp claim that the cached response already carried. KeycloakSecurityProcessor in turn checked only the active flag of the result, on every path that uses introspection, and never compared exp with the current time. A response cached shortly before the token expired was therefore served to later requests carrying the same token for up to the configured time-to-live after the token's expiry, and those requests were admitted with the roles and permissions the expired token had carried, although RFC 7662, which defines token introspection, states that a response containing exp must not be cached beyond that time. The access token is supplied by the caller with each request, typically as a bearer token in the Authorization header, so a caller holding a token that was valid moments earlier could keep using it after it expired, for as long as the cached entry lived. The window is bounded by introspectionCacheTtl, which is 60 seconds by default and 300 to 600 seconds where the documentation's recommendation for internal services was followed, and it opens only for a token that the same Camel process introspected and cached while the token was still active. The issue grants nothing beyond what the token already carried: it allows no token forgery and no privilege escalation, and token introspection is not enabled by default, which is why the severity is assessed medium. The local JWT verification path, used when introspection is disabled, is not affected by this issue.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.16.x, 4.17.x and 4.19.x to 4.21.x release lines reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. For deployments that cannot upgrade immediately, set introspectionCacheEnabled=false on the KeycloakSecurityPolicy, so that every request is checked against the introspection endpoint, which reports an expired token as inactive, at the cost of one introspection call per request. Lowering introspectionCacheTtl only narrows the window and does not close it.</p>

### References
* https://camel.apache.org/security/CVE-2026-95663.html
* https://issues.apache.org/jira/browse/CAMEL-24902
* https://github.com/apache/camel/pull/26747
* https://github.com/apache/camel/pull/27182
* https://github.com/apache/camel/pull/27183
* https://camel.apache.org/security/CVE-2026-46455.html
* https://camel.apache.org/security/CVE-2026-85301.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Camel-Docling Unvalidated Output Path Header Enables Writing Conversion Output to an Arbitrary Directory ## { #CVE-2026-95629 }

CVE-2026-95629 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-95629) [\[CVE json\]](./CVE-2026-95629.cve.json) [\[OSV json\]](./CVE-2026-95629.osv.json)



_Last updated: 2026-10-26T08:44:20.378Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel Docling component.</p><p>This issue affects Apache Camel: from 4.15.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>DoclingProducer runs the external docling tool in CLI mode, the default, and tells it where to write the converted document through the --output flag. When the CamelDoclingOutputFilePath header was set, addOutputDirectoryArguments handed its value to that flag verbatim: the value was not normalized, an absolute path or a path containing .. segments was accepted as given, and no endpoint option could confine it to a directory. The custom-argument validation added by the fix for CVE-2026-40047 refuses the --output and -o flags in the CamelDoclingCustomArguments header and tells callers to choose the output directory with this header instead, so the one value that decides where docling writes reached the command line without any of the checks applied to custom arguments. Docling writes the conversion result, as Markdown, HTML, JSON or text, into that directory, naming the file after the input file, and the producer afterwards removes only its own temporary directory, so the file is left in place. A party able to set the header could therefore have conversion output created in any directory the Camel process can write to. The content of such a file is the conversion of the document carried by the message, so it is shaped by whoever supplies that document without being written byte for byte, and when the document content arrives in the message body the producer stores it under a random temporary name, which the output file then carries. The header belongs to the Camel header namespace, which consumers applying Camel's default header filtering, such as the JMS and Kafka consumers, remove from incoming messages, so the issue is reached where a route forwards externally influenced values into the header or where a consumer maps incoming headers without that filtering. The docling-serve mode does not use the header.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The fix adds an outputBaseDirectory endpoint option that is unset by default, so after upgrading, set it on every docling endpoint whose CamelDoclingOutputFilePath header can carry a value influenced from outside the deployment; without it the header is normalized but can still name any directory. The 4.15.x to 4.17.x and 4.19.x to 4.21.x release lines reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. For deployments that cannot upgrade immediately, do not build the CamelDoclingOutputFilePath header from values that originate outside the deployment, remove that header from messages that arrive from outside before they reach a docling endpoint, and make sure that consumers which map incoming message headers drop the Camel header namespace, so that only the route itself chooses the output directory.</p>

### References
* https://camel.apache.org/security/CVE-2026-95629.html
* https://issues.apache.org/jira/browse/CAMEL-24894
* https://github.com/apache/camel/pull/26737
* https://github.com/apache/camel/pull/27365
* https://github.com/apache/camel/pull/27362
* https://camel.apache.org/security/CVE-2026-40047.html
* https://camel.apache.org/security/CVE-2026-78163.html


### Credits
* Zhixi "Jace" Sun, independent security researcher (finder)
* Andrea Cosentino (remediation developer)


## Camel-Docling Custom CLI Argument Path Validation Does Not Reject Absolute Paths (Incomplete Fix of CVE-2026-40047) ## { #CVE-2026-95628 }

CVE-2026-95628 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-95628) [\[CVE json\]](./CVE-2026-95628.cve.json) [\[OSV json\]](./CVE-2026-95628.osv.json)



_Last updated: 2026-10-26T08:48:46.102Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel Docling component.</p><p>This issue affects Apache Camel: from 4.15.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>DoclingProducer builds the command line of the external docling tool and appends to it the custom arguments supplied in the CamelDoclingCustomArguments header, a list of strings whose flags the fix for CVE-2026-40047 restricted to an allowlist. That fix also introduced validatePathSafety to keep path-like argument values inside the intended directory, but the method only looked for relative traversal: it rejected a value containing a traversal sequence such as ../ and a value whose normalized form still held a .. element. It never checked whether a value was an absolute path, and an absolute path without traversal segments contains neither, so it passed unchanged. Every path-like value went through this check, whether it was a separate list element following its flag or was attached to the flag after an equals sign, so an absolute path was accepted in either form, for example as the directory given to the allowlisted --artifacts-path flag, which tells docling where to find its model artifacts. Such a value reached the docling command line as given, so a party able to choose the custom arguments could point the docling process at any directory the Camel process can access, outside the working directory that the check was meant to keep path values in, which is the outcome the CVE-2026-40047 fix set out to prevent. Only the CLI mode, which is the default, passes custom arguments to docling. The header belongs to the Camel header namespace, which consumers applying Camel's default header filtering, such as the JMS and Kafka consumers, remove from incoming messages, so the issue is reached where a route forwards externally influenced values into the header or where a consumer maps incoming headers without that filtering.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.15.x to 4.17.x and 4.19.x to 4.21.x release lines reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. For deployments that cannot upgrade immediately, do not build the CamelDoclingCustomArguments header from values that originate outside the deployment, remove that header from messages that arrive from outside before they reach a docling endpoint, and make sure that consumers which map incoming message headers drop the Camel header namespace, so that only the route itself chooses the custom arguments.</p>

### References
* https://camel.apache.org/security/CVE-2026-95628.html
* https://issues.apache.org/jira/browse/CAMEL-24893
* https://github.com/apache/camel/pull/26738
* https://github.com/apache/camel/pull/26743
* https://github.com/apache/camel/pull/26744
* https://camel.apache.org/security/CVE-2026-40047.html
* https://camel.apache.org/security/CVE-2026-78163.html


### Credits
* Zhixi "Jace" Sun, independent security researcher (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth Cross-Scope Token Reuse via an Under-Keyed JVM-Global Client Credentials Token Cache ## { #CVE-2026-94386 }

CVE-2026-94386 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-94386) [\[CVE json\]](./CVE-2026-94386.cve.json) [\[OSV json\]](./CVE-2026-94386.osv.json)



_Last updated: 2026-10-26T14:46:09.977Z_

### Affected

* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Use of Cache Containing Sensitive Information vulnerability in Apache Camel Oauth component.</p><p>This issue affects Apache Camel: from 4.19.0 before 4.22.2.</p><p>OAuthClientCredentialsTokenResolver obtains OAuth 2.0 bearer tokens through the client credentials grant on behalf of the components that authenticate their outbound calls with a named OAuth profile, such as camel-openai, camel-langchain4j-agent, camel-huggingface, camel-docling, camel-a2a, camel-spring-ai-chat and the IBM watsonx components, and of applications that call the OAuthClientAuthenticationFactory SPI directly. It kept the tokens it obtained in a static cache shared by every resolver instance and every CamelContext in the JVM, and keyed that cache on the token endpoint and the client ID only, although the token request also carries the client secret and the requested scope. Two profiles that share a token endpoint and a client ID but request different scopes, or authenticate with different client secrets, therefore mapped to the same cache entry: the profile that resolved a token first populated the entry, and the other profile was then handed that token, with no token request made under its own configuration, for as long as the token remained valid. Token caching is enabled by default, and pointing several profiles at one identity provider client is an ordinary use of the profile support rather than an opt-in to an insecure setting. The outcome is an outbound request that carries a token issued for another profile's scope, which can grant broader authority than the calling profile was configured for, or reach a service the token was not issued for; with identity providers that derive a token's audience from the requested scope, a different scope can mean a token for a different service altogether. A profile configured with a different client secret was likewise served the token obtained with the other secret, without authenticating with its own. The profiles are configured by the deployment, which is trusted, so no untrusted input reaches the cache: the party that gains is the service that receives a token it was not meant to receive, which, if hostile or compromised, can replay that token within its scope. Reaching the issue requires a deployment that defines more than one profile sharing a token endpoint and client ID while differing in scope or client secret.</p><div>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. The 4.19.x to 4.21.x release lines reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. For deployments that cannot upgrade immediately, disable token caching on every OAuth profile that shares a token endpoint and client ID with another profile, by setting camel.oauth.NAME.cache-tokens=false for a named profile or camel.oauth.cache-tokens=false for the default one, so that each resolution requests a token with that profile’s own scope and client secret, at the cost of a token request on every resolution. Alternatively, register a separate client at the identity provider for each profile that needs a different scope or client secret, so that no two such profiles share a client ID.</div>

### References
* https://camel.apache.org/security/CVE-2026-94386.html
* https://issues.apache.org/jira/browse/CAMEL-24872
* https://github.com/apache/camel/pull/26681
* https://github.com/apache/camel/pull/27779
* https://camel.apache.org/security/CVE-2026-85317.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Camel-FOP Resolves External DTDs and Entities From Untrusted XSL-FO Input When a Third-Party JAXP TransformerFactory Is Present ## { #CVE-2026-91858 }

CVE-2026-91858 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-91858) [\[CVE json\]](./CVE-2026-91858.cve.json) [\[OSV json\]](./CVE-2026-91858.osv.json)



_Last updated: 2026-10-19T10:47:46.661Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1


### Description

<p>FopProducer transforms the incoming XSL-FO message body by creating a javax.xml.transform.TransformerFactory through TransformerFactory.newInstance() and enabling only FEATURE_SECURE_PROCESSING before running an identity transform over the body. On the JDK's built-in transformer, that feature alone already empties the accessExternalDTD and accessExternalStylesheet limits, so an external DTD or entity is refused. When a third-party JAXP TransformerFactory such as Saxon-HE is on the classpath, for example because the application also uses camel-xslt-saxon or camel-saxon, TransformerFactory.newInstance() returns that implementation instead, and FEATURE_SECURE_PROCESSING on its own does not restrict external resource access on it. A DOCTYPE with an external subset, or an external general entity, declared in the XSL-FO document is then resolved and expanded while the body is transformed. An external sender whose XSL-FO reaches a fop producer could therefore read files readable by the Camel process and cause the process to issue requests to hosts the document names. camel-fop does not bring such a factory itself, and excludes Xalan, so a default deployment using the JDK transformer is not affected; the issue is reachable only where another component has placed an alternative JAXP TransformerFactory on the classpath. Releases on the 4.14.x line and earlier reached end of life before this issue was resolved and do not receive a fix.</p>

### References
* https://camel.apache.org/security/CVE-2026-91858.html
* https://issues.apache.org/jira/browse/CAMEL-24605
* https://github.com/apache/camel/pull/26108
* https://github.com/apache/camel/pull/26168
* https://github.com/apache/camel/pull/26169


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Saxon XML External Entity Processing - XQueryBuilder Parsed a Message Body That Was Already a javax.xml.transform.Source With Saxon's Default Parser Settings, so an External Entity Declared in That Body Was Resolved ## { #CVE-2026-90885 }

CVE-2026-90885 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-90885) [\[CVE json\]](./CVE-2026-90885.cve.json) [\[OSV json\]](./CVE-2026-90885.osv.json)



_Last updated: 2026-10-26T14:47:01.918Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.2


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Camel Saxon component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.2.</p><p>XQueryBuilder in camel-saxon, which evaluates expressions for the xquery language and the xquery component, built its default Saxon Configuration with parse options that set only a whitespace stripping rule, leaving the XML parser at its defaults, under which a DOCTYPE declaration is accepted and external entities are resolved. A message body of type String or byte[], or any body read as an InputStream, is first turned into a javax.xml.transform.Source by Camel's own XML type converters, which configure the parser against external entities, so those bodies were not affected. A body that was already a Source, however, was handed to Saxon unchanged, and when that Source still had to be parsed, as a stream-based Source does, Saxon parsed it with that Configuration, bypassing the protection applied to the other body types. Such a body arises, for example, after a route converts the message with convertBodyTo(Source.class), or when a component or processor earlier in the route sets the body to a stream-based Source. A DOCTYPE with an external subset, or an external entity, declared in that body was therefore resolved and expanded into the document the expression was evaluated against. An external sender whose XML reaches an XQuery expression or an xquery endpoint in that form could read files readable by the Camel process and cause the process to issue requests to hosts the document names. No non-default option is required, since the default Configuration is used whenever the route does not supply one of its own.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier, as well as the 4.15.x to 4.17.x and 4.19.x to 4.21.x release lines, reached end of life before this issue was resolved and will not receive a fix, so deployments on them must move to a supported release. For deployments that cannot upgrade immediately, do not evaluate XQuery over a message body that is already a javax.xml.transform.Source when that body carries XML from an untrusted sender, or set the configuration option of the xquery endpoint or language to a Saxon Configuration whose parse options refuse a DOCTYPE declaration and disable external entities and external DTD loading, which is what the fixed releases now apply by default.</p>

### References
* https://camel.apache.org/security/CVE-2026-90885.html
* https://issues.apache.org/jira/browse/CAMEL-24691
* https://github.com/apache/camel/pull/26344
* https://github.com/apache/camel/pull/26728
* https://github.com/apache/camel/pull/26730
* https://camel.apache.org/security/CVE-2026-85250.html


### Credits
* Leon Zlobecki (finder)
* Andrea Cosentino (remediation developer)


## Camel-Smooks XML External Entity Processing, external entities resolved by default ## { #CVE-2026-88901 }

CVE-2026-88901 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-88901) [\[CVE json\]](./CVE-2026-88901.cve.json) [\[OSV json\]](./CVE-2026-88901.osv.json)



_Last updated: 2026-10-19T10:44:06.011Z_

### Affected

* Apache Camel from 4.7.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 4.7.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>Improper Restriction of XML External Entity Reference in the Smooks component (camel-smooks) in Apache Camel allows an attacker who supplies the XML message body to read local files or issue requests to internal network locations via an external entity declaration in that body. This issue affects Apache Camel: from 4.7.0 before 4.18.5, from 4.19.0 before 4.22.1. The Smooks data format (.unmarshal().smooks(...)) and the Smooks component (smooks:) parse the incoming XML body with the reader Smooks resolves by default, which is the Woodstox SAX parser. That reader resolves external general and parameter entities and loads external DTDs, and camel-smooks applied none of the parser hardening that the other Camel XML components apply. A DOCTYPE with an external subset, or an external general entity, declared in the XML document is therefore resolved and expanded while the body is unmarshalled, and the resolved content is bound into the unmarshalled result and returned on InOut routes. An external sender whose XML reaches a camel-smooks data format or endpoint could therefore read files readable by the Camel process and cause the process to issue requests to hosts the document names. No non-default option is required, since resolving external entities was the default behaviour. Configurations that declare their own reader - EDI, CSV, JSON, or a custom reader - do not use the XML reader and are not affected. Users are recommended to upgrade to version 4.18.5, 4.22.1 or 4.23.0, which fixes the issue.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. camel-smooks now parses the XML body with a javax.xml.parsers.DocumentBuilder that does not resolve external general or parameter entities and does not load external DTDs, and hands Smooks the resulting document, matching the secure XML processing configuration used by org.apache.camel.converter.jaxp.XmlConverter and the other Camel XML components. This hardening is applied only when the Smooks configuration parses XML with its default reader, so EDI, CSV, JSON and custom-reader configurations, and the marshalling direction, are unchanged. A new allowExternalEntities option, disabled by default, restores the previous behaviour for trusted legacy configurations that rely on external entity resolution. The camel-4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. For deployments that cannot upgrade immediately, do not apply camel-smooks to XML received from untrusted senders.</p>

### References
* https://camel.apache.org/security/CVE-2026-88901.html
* https://issues.apache.org/jira/browse/CAMEL-24677
* https://github.com/apache/camel/pull/26270
* https://github.com/apache/camel/pull/26327
* https://github.com/apache/camel/pull/26329


### Credits
* h1ei1 (finder)
* Andrea Cosentino (remediation developer)


## Camel-JGroups: Unsafe Java Deserialization of Cluster Messages in the JGroups Consumer Can Lead to Remote Code Execution ## { #CVE-2026-88900 }

CVE-2026-88900 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-88900) [\[CVE json\]](./CVE-2026-88900.cve.json) [\[OSV json\]](./CVE-2026-88900.osv.json)



_Last updated: 2026-10-19T11:07:29.585Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Camel-Jgroups component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>JGroupsEndpoint.createExchange(Message), which CamelJGroupsReceiver calls for every message the jgroups consumer receives before the exchange is routed, set the exchange body from org.jgroups.Message.getObject(). For an ObjectMessage, which is the message type the Camel jgroups producer sends, JGroups Java-deserializes the payload through an ObjectInputStream on its own receive thread as the message arrives, and getObject() returns the resulting object. No java.io.ObjectInputFilter was applied on that path unless the deployment had set a JVM-wide serialization filter: camel-jgroups installed none, and the JGroups versions shipped with the affected releases apply none of their own, so any serializable class on the application classpath could be instantiated and its deserialization callbacks run. Unless a channel or the channelProperties option is configured, the consumer creates its channel with new JChannel(), the stock JGroups protocol stack, which multicasts over UDP without the AUTH protocol and without encryption, so any host able to reach the cluster's multicast group or bind port can join the cluster and send messages to the consumer without credentials. Such a host could send a crafted serialized object that leads to remote code execution in the Camel process when a usable deserialization gadget chain is present on the classpath, and no non-default option was required on the consumer. Because JGroups materializes the object before Camel's receiver runs, a check performed by Camel can only inspect the deserialized result and cannot stop code that runs during deserialization, so closing the issue also requires a control that applies before the payload is read, as described in the mitigation. Exploitation requires network access to the cluster's multicast group or bind port, which with the default UDP multicast transport means a host on an adjacent network, and a usable gadget chain on the classpath, which is why the severity is assessed as high rather than critical.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier, and the 4.15.x to 4.17.x and 4.19.x to 4.21.x release lines, reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release.</p>

### References
* https://camel.apache.org/security/CVE-2026-88900.html
* https://issues.apache.org/jira/browse/CAMEL-24676
* https://issues.apache.org/jira/browse/CAMEL-25223
* https://github.com/apache/camel/pull/26267
* https://github.com/apache/camel/pull/26281
* https://github.com/apache/camel/pull/26283
* https://github.com/apache/camel/pull/27205
* https://github.com/apache/camel/pull/26282
* https://github.com/apache/camel/pull/26326
* https://camel.apache.org/security/CVE-2026-40860.html


### Credits
* h1ei1 (finder)
* Andrea Cosentino (remediation developer)


## Camel Quarkus: Forced Xalan TransformerFactory drops upstream external-DTD/stylesheet hardening ## { #CVE-2026-88789 }

CVE-2026-88789 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-88789) [\[CVE json\]](./CVE-2026-88789.cve.json)

_Last updated: 2026-10-01T10:51:21.371Z_

### Affected

* Apache Camel Quarkus from 3.2.0 before 3.33.3
* Apache Camel Quarkus from 3.34.0 before 3.40.0
* Apache Camel Quarkus at 3.33.3 unaffected
* Apache Camel Quarkus at 3.40.0 unaffected


### Description

Improper Restriction of XML External Entity Reference in the XSLT support extension (camel-quarkus-support-xalan) in Apache Camel Quarkus from 3.2.0 before 3.33.3 and from 3.34.0 before 3.40.0 on all platforms allows an attacker who supplies the XML document being transformed to read local files or issue requests to internal network locations via an external entity declaration in that document.<br><br>The extension supplies its own Xalan-backed TransformerFactory to the xslt component and registers it as the JAXP default. Xalan-J 2.7.x predates JAXP 1.5 and does not honour javax.xml.XMLConstants.ACCESS_EXTERNAL_DTD or ACCESS_EXTERNAL_STYLESHEET, so the external access restrictions Apache Camel applies to the TransformerFactory it creates were not in effect. On the xslt component path this affects message bodies that reach the transformer already as a javax.xml.transform.Source; bodies of other types are converted to a SAXSource by Apache Camel with external entities and external DTD loading disabled, and are not affected. Because the factory is also the JAXP default, other code in the application obtaining one through TransformerFactory.newInstance() loses the same restrictions without error.<br><br>Applications are affected if they use any of camel-quarkus-xslt, camel-quarkus-xslt-saxon, camel-quarkus-tika or camel-quarkus-xmlsecurity, each of which brings the XSLT support extension onto the classpath. For all but camel-quarkus-xslt, the exposure is limited to the JAXP default factory, since those extensions do not perform XSLT transformations themselves.<br><br>Users are recommended to upgrade to version 3.33.3 or 3.40.0, which fixes this issue.

### References
* https://github.com/apache/camel-quarkus/commit/9a570b64977b0e24f85d67c2b2220aeac9fa5274
* https://github.com/apache/camel-quarkus/commit/9dd11779580cd88e4ab01b23717cd0167f26155c
* https://github.com/apache/camel-quarkus/issues/9115
* https://camel.apache.org/security/CVE-2026-88789.html


## Camel-HTTP OAuth2 Token Confusion via an Under-Keyed JVM-Global Token Cache ## { #CVE-2026-85317 }

CVE-2026-85317 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85317) [\[CVE json\]](./CVE-2026-85317.cve.json)

_Last updated: 2026-10-19T10:43:38.051Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Use of Cache Containing Sensitive Information vulnerability in Apache Camel HTTP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The OAuth2 client token cache is global to the JVM, and its key omitted several of the fields that determine what a token actually authorises: the requested scope, the resource indicator, and the token endpoint the token was obtained from. Two endpoints differing only in those fields therefore shared a cache entry, and an endpoint could be served a token minted for a different scope, a different resource, or by a different authorization server. The consequence is a request carrying broader authority than the endpoint was configured for, or a token presented to a party it was not issued for. Reaching it requires a deployment that configures more than one OAuth2 endpoint differing in exactly those fields, which is why the severity is assessed low.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The cache key now includes every field that shapes the token, so entries are no longer shared between endpoints that differ in any of them. For deployments that cannot upgrade immediately, run endpoints that differ in scope, resource indicator or token endpoint in separate JVMs so that they do not share the cache.</p>

### References
* https://camel.apache.org/security/CVE-2026-85317.html
* https://issues.apache.org/jira/browse/CAMEL-24456
* https://github.com/apache/camel/pull/25834
* https://github.com/apache/camel/pull/25937
* https://github.com/apache/camel/pull/25938


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Platform-HTTP Unintended Proxy Mode via Prefix Path Matching ## { #CVE-2026-85316 }

CVE-2026-85316 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85316) [\[CVE json\]](./CVE-2026-85316.cve.json)

_Last updated: 2026-10-19T10:42:59.099Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Insufficient Granularity of Access Control vulnerability in Apache Camel Platform HTTP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The component decided whether an endpoint ran in proxy mode by testing whether its configured path started with the string proxy, rather than by matching the path exactly. Any endpoint whose path merely begins with those characters - proxyStatus, proxy-config, proxying and so on - therefore became a proxy endpoint without the route author asking for it. A proxy endpoint forwards requests onward, so an endpoint that was intended to serve its own content instead relays traffic on behalf of whoever calls it, which is both a request forgery primitive and an exposure of whatever the forwarding path can reach.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Proxy mode is now selected by an exact path match rather than by prefix. For deployments that cannot upgrade immediately, rename any endpoint path that begins with proxy but is not intended to be a proxy.</p>

### References
* https://camel.apache.org/security/CVE-2026-85316.html
* https://issues.apache.org/jira/browse/CAMEL-24455
* https://github.com/apache/camel/pull/25833
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-gRPC Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-85315 }

CVE-2026-85315 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85315) [\[CVE json\]](./CVE-2026-85315.cve.json)

_Last updated: 2026-10-19T10:42:08.903Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel gRPC component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When a route behind a gRPC consumer failed, the exception's message was placed into the gRPC status description. Unlike the status cause, which stays local to the server, the description is transmitted to the calling client, so an external caller able to provoke a failure could read the internal error message. What that discloses depends on the exception, and in practice includes class and package names, paths, host names and connection detail carried in messages. This is the gRPC member of the same unmuted-consumer-exception family as the knative, mina and CXF advisories published alongside it.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. A muteException consumer option, defaulting to true, puts a generic description in the status instead of the route exception's message. Set muteException=false to restore the previous output. For deployments that cannot upgrade immediately, map failures onto an explicit status in an onException handler so the framework never copies the exception message into the description.</p>

### References
* https://camel.apache.org/security/CVE-2026-85315.html
* https://issues.apache.org/jira/browse/CAMEL-24478
* https://github.com/apache/camel/pull/25839
* https://github.com/apache/camel/pull/25934
* https://github.com/apache/camel/pull/25935


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Mail Header Injection via Unfiltered mail.smtp Headers in the MimeMultipart Data Format (Incomplete Fix of CVE-2026-46584) ## { #CVE-2026-85314 }

CVE-2026-85314 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85314) [\[CVE json\]](./CVE-2026-85314.cve.json)

_Last updated: 2026-10-19T10:41:43.984Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Input Validation vulnerability in Apache Camel Mail component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>CVE-2026-46584 addressed mail headers reaching the Exchange without passing through a header filter, but the MimeMultipart data format retained an unfiltered path: unmarshalling a multipart message mapped mail.smtp headers onto the Exchange with no filter applied. Those names sit outside the Camel namespace that consumer filters block, so a message crafted by an external sender could still set them, and the mail.smtp namespace influences how a downstream mail producer connects and sends. This is an incomplete fix of CVE-2026-46584 rather than a new class of defect: a deployment that applied that advisory and considered camel-mail settled remained exposed on this path.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The MimeMultipart data format now applies the header filter on unmarshal, closing the path CVE-2026-46584 left open. For deployments that cannot upgrade immediately, strip the namespace after the data format with removeHeaders("mail.smtp*") before any mail producer.</p>

### References
* https://camel.apache.org/security/CVE-2026-85314.html
* https://issues.apache.org/jira/browse/CAMEL-24419
* https://github.com/apache/camel/pull/25568
* https://github.com/apache/camel/pull/25765
* https://github.com/apache/camel/pull/25766


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Jetty Cross-Origin Credential Exposure via Allow-All CrossOriginFilter Defaults When enableCORS Is Set ## { #CVE-2026-85313 }

CVE-2026-85313 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85313) [\[CVE json\]](./CVE-2026-85313.cve.json)

_Last updated: 2026-10-19T10:40:55.681Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Permissive Cross-domain Policy with Untrusted Domains vulnerability in Apache Camel Jetty component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>Setting enableCORS on a Jetty endpoint installed Jetty's CrossOriginFilter with its stock defaults, which accept every origin and allow credentials. An operator asking for CORS therefore obtained a policy that lets a page on any origin make credentialed cross-origin requests to the endpoint and read the responses, without any indication that turning the option on had chosen an allow-all policy rather than an empty one to be filled in. This is the same defect class as the platform-http-vertx advisory published alongside it, in a different component.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. enableCORS no longer grants credentials to an origin the operator did not name. A deployment that relied on any origin being accepted must now list its origins explicitly. For deployments that cannot upgrade immediately, configure the CrossOriginFilter parameters explicitly rather than relying on what enableCORS installs, naming the allowed origins.</p>

### References
* https://camel.apache.org/security/CVE-2026-85313.html
* https://issues.apache.org/jira/browse/CAMEL-24450
* https://github.com/apache/camel/pull/25829
* https://github.com/apache/camel/pull/25937
* https://github.com/apache/camel/pull/25938


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Core Saga Participation Hijacking via the Unfiltered Long-Running-Action Header ## { #CVE-2026-85312 }

CVE-2026-85312 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85312) [\[CVE json\]](./CVE-2026-85312.cve.json)

_Last updated: 2026-10-19T10:40:29.240Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Input Validation vulnerability in Apache Camel Core component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The saga processor consulted a header named Long-Running-Action to decide which saga an exchange belonged to. The name carries no Camel prefix, so it sits outside the namespace that consumer header filters block, and an external sender could supply it on an inbound message. That let the sender name the saga the exchange joined, attaching their request to a long-running action started by someone else, or causing compensation to be associated with an action they did not initiate. The header is only consulted by a saga service that uses it, which bounds the exposure to deployments running sagas over an LRA coordinator.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The header is now consulted only for a saga service that actually uses it, rather than on every exchange. For deployments that cannot upgrade immediately, strip the header at the trust boundary with removeHeaders("Long-Running-Action") on every consumer that accepts messages from an untrusted sender.</p>

### References
* https://camel.apache.org/security/CVE-2026-85312.html
* https://issues.apache.org/jira/browse/CAMEL-24449
* https://github.com/apache/camel/pull/25828
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Keycloak Issuer Validation Bypass When the Introspection Response Omits the iss Claim ## { #CVE-2026-85301 }

CVE-2026-85301 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85301) [\[CVE json\]](./CVE-2026-85301.cve.json)

_Last updated: 2026-10-19T10:39:44.385Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Authentication vulnerability in Apache Camel Keycloak component.<br><br>This issue affects Apache Camel: from 4.15.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p><br>The security processor validated the issuer of an introspected token only when the introspection response actually carried an iss claim. When the claim was absent the check was skipped rather than treated as a failure, so a token that the configured issuer did not mint could be accepted provided the introspection endpoint answered without naming an issuer. Reaching this requires an introspection endpoint that omits iss and accepts tokens from more than one issuer, which is not the default Keycloak arrangement, hence the low severity; where that arrangement exists the consequence is that the deployment authenticates a caller it should have rejected.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. An absent iss claim is now treated as a validation failure rather than as a reason to skip the check. For deployments that cannot upgrade immediately, ensure the introspection endpoint returns the iss claim, and that it serves exactly one issuer.</p>

### References
* https://camel.apache.org/security/CVE-2026-85301.html
* https://issues.apache.org/jira/browse/CAMEL-24448
* https://github.com/apache/camel/pull/25827
* https://github.com/apache/camel/pull/25858
* https://github.com/apache/camel/pull/25859


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-PQC Private Key Disclosure via Key Material Written with Default File Permissions ## { #CVE-2026-85300 }

CVE-2026-85300 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85300) [\[CVE json\]](./CVE-2026-85300.cve.json)

_Last updated: 2026-10-19T10:40:03.699Z_

### Affected

* Apache Camel from 4.12.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Incorrect Default Permissions vulnerability in Apache Camel PQC component.<br><br>This issue affects Apache Camel: from 4.12.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When the component wrote generated key material to disk it did so with the permissions the process default umask produced, rather than restricting the file to its owner. On a host whose umask allows group or world read, the private key was therefore readable by other local accounts. The exposure is to a local party rather than to the remote sender that the Camel threat model treats as the primary adversary, which is why the severity is assessed low, but the consequence where it applies is complete: possession of the private key defeats every signature and key exchange the deployment performs with it.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Key material is now written with owner-only permissions. For deployments that cannot upgrade immediately, place the key directory on a path only the service account can traverse, and tighten the process umask. Key material already written with permissive permissions should be treated as exposed and rotated.</p>

### References
* https://camel.apache.org/security/CVE-2026-85300.html
* https://issues.apache.org/jira/browse/CAMEL-24447
* https://github.com/apache/camel/pull/25826
* https://github.com/apache/camel/pull/25856
* https://github.com/apache/camel/pull/25857


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-AS2 Cross-Partner Signing Key Confusion via Shared Per-Request State ## { #CVE-2026-85296 }

CVE-2026-85296 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85296) [\[CVE json\]](./CVE-2026-85296.cve.json)

_Last updated: 2026-10-19T10:38:10.220Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Exposure of Data Element to Wrong Session vulnerability in Apache Camel AS2 component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>Signing material belonging to an individual request was stored in state that is shared across requests rather than confined to the request being processed. Where a deployment serves more than one trading partner, concurrent or successive requests could therefore observe each other's material, and a Message Disposition Notification could be signed with the key of a partner other than the one the receipt was for. The result is cross-partner key confusion: a receipt attributable to the wrong partner, and one partner's signing material used while handling another partner's exchange. AS2 deployments are typically multi-partner by design, so the condition is reached by ordinary concurrent traffic rather than by anything the attacker must arrange.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Per-request signing keys are now confined to the request being processed in ResponseMDN. For deployments that cannot upgrade immediately, run a separate Camel context per trading partner so that no signing material is shared between them.</p>

### References
* https://camel.apache.org/security/CVE-2026-85296.html
* https://issues.apache.org/jira/browse/CAMEL-24429
* https://github.com/apache/camel/pull/25641
* https://github.com/apache/camel/pull/25869
* https://github.com/apache/camel/pull/25870


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-MLLP Protected Health Information Disclosure to Logs by Default ## { #CVE-2026-85260 }

CVE-2026-85260 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85260) [\[CVE json\]](./CVE-2026-85260.cve.json)

_Last updated: 2026-10-19T10:37:41.859Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Insertion of Sensitive Information into Log File vulnerability in Apache Camel MLLP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The camel-mllp component carries a logPhi option that governs whether HL7 payload content may be written to the log. It defaulted to true, so a deployment that did nothing logged protected health information out of the box. Two further paths wrote payload content to the log regardless of the setting, so even an operator who had turned logPhi off was still exposed on those paths. MLLP is used to carry HL7 clinical messages, so the content concerned is patient data, and it reached ordinary application logs where it is subject to whatever retention, aggregation and access the deployment applies to logs generally rather than to clinical records.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. logPhi now defaults to false and is honoured on the paths that previously ignored it. This is a changed default: a deployment that relied on payload logging must now set logPhi=true explicitly. Because the upgrade guide for a change like this lives on the main branch only, operators upgrading within the 4.18.x or 4.22.x lines should treat this advisory as the notice of that change. For deployments that cannot upgrade immediately, set logPhi=false and be aware that two paths will continue to log payload content until the fix is applied; restrict access to the logs accordingly.</p>

### References
* https://camel.apache.org/security/CVE-2026-85260.html
* https://issues.apache.org/jira/browse/CAMEL-24454
* https://github.com/apache/camel/pull/25832
* https://github.com/apache/camel/pull/25944
* https://github.com/apache/camel/pull/25946


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-CXF Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-85257 }

CVE-2026-85257 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85257) [\[CVE json\]](./CVE-2026-85257.cve.json)

_Last updated: 2026-10-19T10:37:13.645Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel CXF component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When a route behind a CXF SOAP consumer failed with an exception the service contract does not declare, the exception was described back to the SOAP client in the fault: CXF copies the message into the SOAP faultstring, and can be configured to place the stack trace in the fault detail. An external caller able to provoke a failure could therefore read internal detail about the deployment - class and package names, and whatever the exception message carries. Declared faults, annotated @WebFault, are a different matter: those are part of the published contract that clients are written against, and suppressing them would break the service rather than protect anything.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. A muteException consumer option, defaulting to true, replaces an undeclared route failure with a generic fault carrying no class name, message or stack trace. Faults the contract declares are reported exactly as before. Set muteException=false to restore the previous output. For deployments that cannot upgrade immediately, declare the exceptions the service is allowed to report and map every other failure onto one of them in an onException handler, so no undeclared exception reaches the fault.</p>

### References
* https://camel.apache.org/security/CVE-2026-85257.html
* https://issues.apache.org/jira/browse/CAMEL-24477
* https://github.com/apache/camel/pull/25742
* https://github.com/apache/camel/pull/25934
* https://github.com/apache/camel/pull/25935


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Platform-HTTP Request-Header Echo Suppression Bypassed by Header-Name Casing ## { #CVE-2026-85254 }

CVE-2026-85254 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85254) [\[CVE json\]](./CVE-2026-85254.cve.json)

_Last updated: 2026-10-19T10:36:45.497Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Handling of Case Sensitivity vulnerability in Apache Camel Platform HTTP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The guard that prevents a request header being reflected into the response compared header names case sensitively, while HTTP header names are case insensitive. A caller could therefore defeat the suppression simply by varying the case of the header name. HTTP/2 makes the problem unconditional rather than optional: the protocol requires header names to be lowercase on the wire, so the comparison never matched and the suppression was inert for every request on an HTTP/2 connection. The consequence is that content the caller chose is echoed back in the response, which is the basis for response-splitting and cache-poisoning style attacks against whatever sits in front of the Camel endpoint.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Request header names are now compared case insensitively, so the suppression holds regardless of casing and works under HTTP/2. For deployments that cannot upgrade immediately, strip the headers in question in front of the Camel endpoint, or remove them from the response in the route rather than relying on the built-in suppression.</p>

### References
* https://camel.apache.org/security/CVE-2026-85254.html
* https://issues.apache.org/jira/browse/CAMEL-24453
* https://github.com/apache/camel/pull/25831
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-HTTP Credential Disclosure to Cross-Host Redirect Targets ## { #CVE-2026-85251 }

CVE-2026-85251 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85251) [\[CVE json\]](./CVE-2026-85251.cve.json)

_Last updated: 2026-10-19T10:36:08.345Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel HTTP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>Two paths handed credentials to a redirect target, which is a host chosen by the remote server rather than by the route, once followRedirects=true. OAuth2ClientConfigurer registers its interceptor with addRequestInterceptorFirst, and HttpClient runs protocol-level request interceptors inside ProtocolExec, which sits below RedirectExec in the exec chain; the interceptor therefore ran again for every redirect hop and re-attached Authorization: Bearer  to whatever host the Location header named. Separately, credentials were registered against an AuthScope matching any host, so basic and digest credentials were presented to a redirect target as well. A remote endpoint - or anyone who can influence its responses - could therefore collect the bearer token or the configured credentials simply by answering with a redirect to a host it controls.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Credentials are now sent only to the authority the endpoint was configured with, and are not re-attached when a redirect crosses to another host. For deployments that cannot upgrade immediately, set followRedirects=false on endpoints that carry credentials, and handle any redirect explicitly in the route so that the destination is chosen by the route rather than by the remote server.</p>

### References
* https://camel.apache.org/security/CVE-2026-85251.html
* https://issues.apache.org/jira/browse/CAMEL-24452
* https://github.com/apache/camel/pull/25830
* https://github.com/apache/camel/pull/25937
* https://github.com/apache/camel/pull/25938


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-XPath XML External Entity Processing and File Disclosure via the documentType=InputSource Option ## { #CVE-2026-85250 }

CVE-2026-85250 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85250) [\[CVE json\]](./CVE-2026-85250.cve.json)

_Last updated: 2026-10-19T10:35:20.691Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Restriction of XML External Entity Reference vulnerability in Apache Camel XPath component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>With documentType set to InputSource, XPathBuilder handed the payload straight to javax.xml.xpath, which builds a DocumentBuilder of its own using the JDK defaults. The hardening applied to Camel's default document type was therefore bypassed: a DOCTYPE declaration that is refused on the default type was accepted here, and the external entity it declared was resolved and expanded into the evaluated document. An external sender whose XML reaches such an expression could read files readable by the Camel process and cause the process to issue requests to hosts it names. The two document types disagreeing on parser configuration is what made this reachable, since a deployment choosing InputSource for streaming reasons had no indication it was also choosing a weaker parser.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The InputSource document type now goes through the same hardened parser as the default type, so a DOCTYPE is refused. Note that it also shares that type's documented escape hatch: the same DocumentBuilderFactory system properties that relax the default type relax this one, so a deployment that has set them remains unprotected by design. For deployments that cannot upgrade immediately, do not use documentType=InputSource on expressions evaluated over untrusted XML; the default document type already refuses a DOCTYPE.</p>

### References
* https://camel.apache.org/security/CVE-2026-85250.html
* https://issues.apache.org/jira/browse/CAMEL-24475
* https://github.com/apache/camel/pull/25683
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Tika Header Injection via Unfiltered Document Metadata ## { #CVE-2026-85249 }

CVE-2026-85249 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85249) [\[CVE json\]](./CVE-2026-85249.cve.json)

_Last updated: 2026-10-19T10:34:38.658Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Input Validation vulnerability in Apache Camel Tika component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The Tika producer mapped every metadata key parsed out of the submitted document onto the Exchange as a header, with no filter applied. Document metadata is attacker-controlled content: the party that supplies the file chooses the metadata keys it carries. A crafted document could therefore set Exchange headers that the rest of the route depends on, including headers in the Camel namespace such as CamelFileName, which downstream components use to decide where content is written. The pattern is the same header-injection class as the consumer advisories published previously, reached here through parsed file content rather than through a protocol header.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Parsed document metadata is now filtered through a HeaderFilterStrategy before it is mapped onto the Exchange. A route that was reading a metadata-derived header the filter now blocks will see it missing. For deployments that cannot upgrade immediately, strip the Camel namespace after the Tika producer with removeHeaders("Camel*") before any component that acts on those headers.</p>

### References
* https://camel.apache.org/security/CVE-2026-85249.html
* https://issues.apache.org/jira/browse/CAMEL-24423
* https://github.com/apache/camel/pull/25819
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-PQC Signature Verification Bypass via a Shared Unsynchronized Signature Instance ## { #CVE-2026-85248 }

CVE-2026-85248 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85248) [\[CVE json\]](./CVE-2026-85248.cve.json)

_Last updated: 2026-10-19T10:34:15.128Z_

### Affected

* Apache Camel from 4.12.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Concurrent Execution using Shared Resource with Improper Synchronization ('Race Condition') vulnerability in Apache Camel PQC component.<br><br>This issue affects Apache Camel: from 4.12.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p><br>The producer held a single java.security.Signature instance and used it for every exchange without synchronizing access. Signature is stateful and is not thread safe: update() accumulates the data to be signed or verified, and verify() consumes that accumulated state. With concurrent exchanges sharing one instance the update and verify calls of different messages interleave, so a verification can complete against data that belongs to another exchange, or against a partially accumulated buffer. The outcome is non-deterministic and includes a verification reporting success for a message whose signature was never actually checked, which defeats the guarantee the component exists to provide. Reaching it requires concurrent traffic through the same endpoint, which is the ordinary condition for a Camel route under load.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The Signature instance is no longer shared across concurrent exchanges. For deployments that cannot upgrade immediately, restrict the affected route to a single concurrent consumer so that no two exchanges use the instance at once.</p>

### References
* https://camel.apache.org/security/CVE-2026-85248.html
* https://issues.apache.org/jira/browse/CAMEL-24445
* https://github.com/apache/camel/pull/25825
* https://github.com/apache/camel/pull/25850
* https://github.com/apache/camel/pull/25851


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Knative Improper Certificate Validation When SSL Is Enabled Without a Truststore ## { #CVE-2026-85247 }

CVE-2026-85247 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85247) [\[CVE json\]](./CVE-2026-85247.cve.json)

_Last updated: 2026-10-19T10:33:38.575Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Certificate Validation vulnerability in Apache Camel Knative component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When SSL was enabled on the Knative HTTP client but no truststore was configured, the client options fell back to trusting every presented certificate rather than to the JVM's default trust anchors. A deployment that switched TLS on without also configuring a truststore therefore obtained an encrypted connection with no peer authentication, which an attacker positioned on the network path can terminate and read. The dangerous state is reached by omission rather than by an explicit opt-in, which is what makes it a framework defect: turning TLS on should not be the thing that turns certificate validation off.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. With no truststore configured the trust options are now left unset so the JVM default trust anchors apply, the same fallback SSLContextParameters and the rest of Camel use. Trusting every certificate is now reached only by asking for it explicitly through the trust.all property, which remains available for development against a cluster with a self-signed certificate. For deployments that cannot upgrade immediately, configure a truststore explicitly wherever SSL is enabled. After upgrading, a deployment that was relying on the implicit trust-all behaviour must either configure a truststore or set the trust.all property deliberately.</p>

### References
* https://camel.apache.org/security/CVE-2026-85247.html
* https://issues.apache.org/jira/browse/CAMEL-24443
* https://github.com/apache/camel/pull/25824
* https://github.com/apache/camel/pull/25944
* https://github.com/apache/camel/pull/25946


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Mina Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-85246 }

CVE-2026-85246 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85246) [\[CVE json\]](./CVE-2026-85246.cve.json)

_Last updated: 2026-10-19T10:33:15.346Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Mina component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When processing of an exchange failed, the Mina consumer wrote exchange.getException() straight back over the socket to the remote peer. Over a textline codec that hands the peer the exception's class name and message; over the object codec it hands over the serialised exception, cause chain included. A remote peer able to provoke a failure could therefore read internal detail about the deployment - class and package names, and whatever a message or nested cause happens to carry, which in practice can include paths, host names and connection detail. The consumer had no option to suppress this, unlike the HTTP-family consumers aligned by CAMEL-23651.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. A muteException consumer option, defaulting to true, replaces the route exception with a generic one carrying no class name, message or stack trace, while still writing a reply so that a synchronous peer is not left to time out. Set muteException=false to restore the previous behaviour. For deployments that cannot upgrade immediately, add an onException handler that sets the reply body explicitly, so the framework never writes the exception back to the peer.</p>

### References
* https://camel.apache.org/security/CVE-2026-85246.html
* https://issues.apache.org/jira/browse/CAMEL-24476
* https://github.com/apache/camel/pull/25741
* https://github.com/apache/camel/pull/25934
* https://github.com/apache/camel/pull/25935


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Thrift Cross-Exchange Data Disclosure via a Shared Deserialization Target ## { #CVE-2026-85245 }

CVE-2026-85245 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85245) [\[CVE json\]](./CVE-2026-85245.cve.json)

_Last updated: 2026-10-19T10:32:43.154Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Exposure of Data Element to Wrong Session vulnerability in Apache Camel Thrift component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The Thrift data format unmarshalled incoming data into the shared defaultInstance of the target type rather than into a fresh copy, and returned that shared object as the exchange body. Because the instance is shared process-wide, state written while unmarshalling one message stayed on the object and was visible to every later message that used the same type. Fields absent from a later payload retained the previous message's values, so content belonging to one sender could be read while processing another sender's message, and concurrent exchanges could observe each other's partially written state. In a deployment that serves more than one tenant or user through the same route, that is disclosure of one party's data to another.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Unmarshalling now deserializes into a copy, so each exchange gets its own instance and no state carries between messages. For deployments that cannot upgrade immediately, copy the unmarshalled body into a new instance immediately after the data format runs, and do not retain references to the returned object.</p>

### References
* https://camel.apache.org/security/CVE-2026-85245.html
* https://issues.apache.org/jira/browse/CAMEL-24442
* https://github.com/apache/camel/pull/25823
* https://github.com/apache/camel/pull/25940
* https://github.com/apache/camel/pull/25942


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Crypto-PGP Integrity Verification Downgrade via Attacker-Controlled Message Structure ## { #CVE-2026-85243 }

CVE-2026-85243 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-85243) [\[CVE json\]](./CVE-2026-85243.cve.json)

_Last updated: 2026-10-19T10:32:20.254Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Validation of Integrity Check Value vulnerability in Apache Camel Crypto PGP component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>unmarshal() verified the modification detection code only when the message was an OpenPGP symmetrically encrypted integrity protected data packet. The older symmetrically encrypted data packet carries no such code, and OpenPGP's CFB mode is malleable without one, so a message using that packet skipped the check altogether. The packet type is chosen by whoever produced the message, which left the sender - or anyone able to rewrite the message in transit - deciding whether the integrity check applied at all. The existing integrity option governs marshalling only and had no decrypt-side counterpart, so a deployment could not require integrity protection on the messages it accepted.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. A requireIntegrityProtection option, defaulting to true, now rejects a message that is not integrity protected. Note that signatureVerificationOption still defaults to optional, so a message carrying no signature is accepted; the two options together are what give a decrypted message authenticity and not only confidentiality. For deployments that cannot upgrade immediately, reject messages that do not use the integrity protected packet before they reach the data format. Routes that must interoperate with a sender still emitting the legacy packet should set requireIntegrityProtection=false after upgrading, and treat the decrypted content as unauthenticated.</p>

### References
* https://camel.apache.org/security/CVE-2026-85243.html
* https://issues.apache.org/jira/browse/CAMEL-24441
* https://github.com/apache/camel/pull/25848
* https://github.com/apache/camel/pull/25944
* https://github.com/apache/camel/pull/25946


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Shiro Authentication Bypass via Skipped Credential Verification on Subject Reuse ## { #CVE-2026-84181 }

CVE-2026-84181 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-84181) [\[CVE json\]](./CVE-2026-84181.cve.json)

_Last updated: 2026-10-19T10:31:40.614Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Authentication vulnerability in Apache Camel Shiro component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The Shiro security processor skipped credential verification when the subject already bound to the current thread carried the same principal as the incoming exchange. Because the thread that carries a Camel exchange is drawn from a pool and reused across exchanges, a subject left bound by an earlier authenticated exchange could satisfy the check for a later one that presented no valid credentials of its own. The password on the incoming exchange was, in that case, never verified. The condition depends on thread reuse and on the principal matching, which is why it is not reached on every request, but it requires nothing of the attacker beyond sending a request naming a principal that is in active use.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The processor now verifies the presented credentials on every exchange rather than accepting a subject already bound to the thread. Setting alwaysReauthenticate=false restores the previous behaviour for deployments that depend on it. For deployments that cannot upgrade immediately, ensure the Shiro subject is cleared from the thread at the end of every exchange so that no subject can be inherited by a later one.</p>

### References
* https://camel.apache.org/security/CVE-2026-84181.html
* https://issues.apache.org/jira/browse/CAMEL-24439
* https://github.com/apache/camel/pull/25822
* https://github.com/apache/camel/pull/25944
* https://github.com/apache/camel/pull/25946


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Knative Information Disclosure via Unmuted Consumer Exceptions ## { #CVE-2026-84180 }

CVE-2026-84180 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-84180) [\[CVE json\]](./CVE-2026-84180.cve.json)

_Last updated: 2026-10-19T10:31:07.820Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Knative component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>When processing of an exchange failed on the consumer side, the Knative HTTP consumer wrote the resulting exception back to the remote caller as the response body, including its class name, message and stack trace. An external sender could therefore provoke a failure and read internal detail about the deployment: class and package names, file system or host names carried in exception messages, and the shape of the route. That detail is useful for building a more targeted attack, and where an exception message embeds configuration or connection strings it is disclosure in its own right. camel-knative was the remaining HTTP-family consumer that had not been aligned with the muteException behaviour established for the other HTTP consumers by CAMEL-23651.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The consumer now honours a muteException option that defaults to true, so a route failure returns an empty body with the error status rather than the exception. Set muteException=false to restore the previous output. For deployments that cannot upgrade immediately, add an onException handler that sets the response body explicitly, so that the framework never writes the exception back to the caller.</p>

### References
* https://camel.apache.org/security/CVE-2026-84180.html
* https://issues.apache.org/jira/browse/CAMEL-24428
* https://github.com/apache/camel/pull/25685
* https://github.com/apache/camel/pull/25835
* https://github.com/apache/camel/pull/25836


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth Login Cross-Site Request Forgery via Missing State Binding in the Authorization Code Flow ## { #CVE-2026-84178 }

CVE-2026-84178 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-84178) [\[CVE json\]](./CVE-2026-84178.cve.json) [\[OSV json\]](./CVE-2026-84178.osv.json)



_Last updated: 2026-10-19T10:30:41.056Z_

### Affected

* Apache Camel from 4.11.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1


### Description

<p>Cross-Site Request Forgery (CSRF) vulnerability in Apache Camel OAuth component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>The authorization code callback did not carry a state parameter binding it to the authorization request that started the flow, and the callback did not verify one. An authorization code obtained in any browser could therefore be redeemed at the callback and associated with whichever session presented it, which is login cross-site request forgery: a victim can be silently signed in as an identity the attacker controls, so that actions the victim then performs, and data they then submit, land in the attacker's account. The same unvalidated callback handling also allowed the post-authentication redirect target to be influenced, giving an open redirect from a trusted origin. The state check runs before the authorization code is redeemed, so these paths are reachable without any interaction with the identity provider.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The authorization request now issues a state value bound to the session, and the callback rejects a request whose state is absent or does not match, stopping the route with a 400 response. For deployments that cannot upgrade immediately, terminate the authorization code flow in a component that performs its own state binding rather than relying on the Camel callback. Note that after upgrading, a deployment behind a proxy that drops or rewrites the callback query string will begin to see 400 responses, because the state parameter must survive the round trip.</p>

### References
* https://camel.apache.org/security/CVE-2026-84178.html
* https://issues.apache.org/jira/browse/CAMEL-24437
* https://github.com/apache/camel/pull/25821
* https://github.com/apache/camel/pull/25944
* https://github.com/apache/camel/pull/25946


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Platform-HTTP-Vertx Cross-Origin Credential Exposure via Wildcard Origin Reflection ## { #CVE-2026-84176 }

CVE-2026-84176 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-84176) [\[CVE json\]](./CVE-2026-84176.cve.json)

_Last updated: 2026-10-19T10:29:59.843Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Permissive Cross-domain Policy with Untrusted Domains vulnerability in Apache Camel Platform HTTP Vertx component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p><br>createCorsHandler() set Access-Control-Allow-Credentials: true outside the origin check, so the header went out on every response to a request carrying an Origin header, including responses to origins the handler had just decided not to allow. When camel.server.cors.origins is unset, the handler treats every origin as allowed and echoes the caller's own Origin back as Access-Control-Allow-Origin. Together those produce the credentialed any-origin configuration that the fetch specification refuses to express as a literal wildcard, which is precisely why reflecting the origin is the usual way around that rule. A page on any origin could therefore make credentialed cross-origin requests to the Camel endpoint and read the responses.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. Access-Control-Allow-Credentials is now sent only when the request origin matched an origin the operator actually configured. With no origin list the origin is still reflected, as before, but credentials are not granted, and Vary: Origin is now set whenever the origin is reflected so that a shared cache cannot serve one origin's response to another. For deployments that cannot upgrade immediately, set camel.server.cors.origins to the explicit list of origins that need access rather than leaving it unset.</p>

### References
* https://camel.apache.org/security/CVE-2026-84176.html
* https://issues.apache.org/jira/browse/CAMEL-24436
* https://github.com/apache/camel/pull/25820
* https://github.com/apache/camel/pull/25937
* https://github.com/apache/camel/pull/25938


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Dynamic-Router Control Endpoint Compiles Predicate Expressions Supplied by Control Messages ## { #CVE-2026-83531 }

CVE-2026-83531 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-83531) [\[CVE json\]](./CVE-2026-83531.cve.json) [\[OSV json\]](./CVE-2026-83531.osv.json)



_Last updated: 2026-10-19T10:29:32.109Z_

### Affected

* Apache Camel from 4.4.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1


### Description

<p>Improper Control of Generation of Code ('Code Injection'), Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 4.4.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The dynamic-router-control endpoint, introduced in 4.4.0, lets routing participants manage Dynamic Router subscriptions by sending control messages. When it handled a subscribe or update request, DynamicRouterControlProducer took the subscription predicate and the name of the language used to compile it from the incoming message, either from the predicate and expressionLanguage fields of a DynamicRouterControlMessage body or from the CamelDynamicRouterPredicate and CamelDynamicRouterExpressionLanguage headers. DynamicRouterControlService then resolved that language from the CamelContext and compiled the expression into a Predicate, with no allow-list and no opt-in. The compiled predicate was added to the channel's rule base and evaluated against every exchange routed through the corresponding dynamic-router endpoint for as long as the subscription existed. A route that forwards messages from an external transport to the control endpoint, as shown in the component documentation for routing participants in other JVMs or applications, therefore let any actor able to send a message on that transport supply an expression of their choosing, which was evaluated with the privileges of the Camel process. Any expression language available on the classpath could be selected, including the simple language, which is always present and was the default on the header path, so removing optional expression languages from the classpath did not prevent the issue. Exploitation requires the ability to send a message on a transport whose route forwards it to a dynamic-router-control endpoint; no other authentication or user interaction is needed. Releases before 4.4.0 are not affected, because their control channel took predicate expressions only from the endpoint URI configured by the route author.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. After upgrading, a control message that carries a predicate expression or an expression language is rejected unless the new allowPredicateFromMessage option is enabled on the dynamic-router-control endpoint; enable it only when every sender of control messages is trusted. For deployments that cannot upgrade immediately, do not forward messages from untrusted or shared transports to a dynamic-router-control endpoint. Where control messages must cross such a transport, authenticate the sender and make sure the predicate and expression language of each subscription are set by the route rather than taken from the incoming message, for example by removing the CamelDynamicRouterPredicate and CamelDynamicRouterExpressionLanguage headers and clearing the predicate and expressionLanguage fields of a DynamicRouterControlMessage before it reaches the endpoint. Removing optional expression languages from the classpath is not a sufficient workaround. As defence in depth, restrict who can send to the transports that feed the control endpoint, and on 4.23.0 and 4.22.1 set the allowedSchemes option of the dynamic-router endpoint to limit which endpoints a subscription's destinationUri may name.</p>

### References
* https://camel.apache.org/security/CVE-2026-83531.html
* https://issues.apache.org/jira/browse/CAMEL-24576
* https://github.com/apache/camel/pull/25992
* https://github.com/apache/camel/pull/26018
* https://github.com/apache/camel/pull/26019
* https://github.com/apache/camel/pull/26020


### Credits
* Leon Zlobecki (finder)
* Andrea Cosentino (remediation developer)


## Camel K Builder trait mavenProfiles ValueSources resolve tenant-named secrets in operator namespace ## { #CVE-2026-80354 }

CVE-2026-80354 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80354) [\[CVE json\]](./CVE-2026-80354.cve.json) [\[OSV json\]](./CVE-2026-80354.osv.json)



_Last updated: 2026-09-10T07:43:22.127Z_

### Affected

* Apache Camel K from 2.0.0 before 2.9.3
* Apache Camel K from 2.10.1 before 2.10.2


### Description

<p>Authorization bypass through User-Controlled key vulnerability in Apache Camel K.</p><p>An authorization vulnerability in custom resource resolution allows a tenant to reference secrets by name in the operator namespace, potentially exposing secrets belonging to other tenants or operator components.</p><p>This issue affects Apache Camel K: from 2.0.0 before 2.9.3, from 2.10.1 before 2.10.2.</p><p>Users are recommended to upgrade to version 2.9.3, 2.10.2 or 2.11.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-80354.html


## Camel K Master trait serviceAccountName YAML injection lets CR author apply arbitrary objects ## { #CVE-2026-80352 }

CVE-2026-80352 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80352) [\[CVE json\]](./CVE-2026-80352.cve.json) [\[OSV json\]](./CVE-2026-80352.osv.json)



_Last updated: 2026-09-10T07:41:32.066Z_

### Affected

* Apache Camel K from 2.0.0 before 2.9.3
* Apache Camel K from 2.10.1 before 2.10.2


### Description

<p>Improper Control of Generation of Code ('Code Injection') vulnerability in Apache Camel K.</p><p>A YAML injection vulnerability in custom resource configuration allows an authorized CR author to inject arbitrary Kubernetes objects, potentially enabling unauthorized resource creation with the privileges of the operator.</p><p>This issue affects Apache Camel K: from 2.0.0 before 2.9.3, from 2.10.1 before 2.10.2.</p><p>Users are recommended to upgrade to version 2.9.3, 2.10.2 or 2.11.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-80352.html


## Camel K Tenant repositories reach Maven execution inside operator pod ## { #CVE-2026-80351 }

CVE-2026-80351 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80351) [\[CVE json\]](./CVE-2026-80351.cve.json) [\[OSV json\]](./CVE-2026-80351.osv.json)



_Last updated: 2026-09-10T07:42:56.372Z_

### Affected

* Apache Camel K from 2.0.0 before 2.9.3
* Apache Camel K from 2.10.1 before 2.10.2


### Description

<p>Improper neutralization of directives in dynamically evaluated code ('eval injection') vulnerability in Apache Camel K.</p><p>An improper neutralization of directives in dynamically evaluated Maven configuration allows tenant-controlled repository content to influence code execution within the operator pod, potentially enabling tenants to execute arbitrary code with the privileges of the operator.</p><p>This issue affects Apache Camel K: from 2.0.0 before 2.9.3, from 2.10.1 before 2.10.2.</p><p>Users are recommended to upgrade to version 2.9.3, 2.10.2 or 2.11.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-80351.html


## Camel-AS2 Server-Side Request Forgery and Credential Disclosure via Asynchronous MDN Delivery Address ## { #CVE-2026-80344 }

CVE-2026-80344 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80344) [\[CVE json\]](./CVE-2026-80344.cve.json)

_Last updated: 2026-10-19T10:28:47.454Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Server-Side Request Forgery (SSRF) vulnerability in Apache Camel AS2 component.<br><br>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.<br><br>In the AS2 protocol the sender of a message may request that the Message Disposition Notification be returned asynchronously to an address the sender supplies. camel-as2 took that address from the inbound message and used it as the destination for the outgoing receipt without constraining it to anything the deployment had configured. A remote partner therefore chose the host the Camel instance would connect to when delivering the MDN. That gives server-side request forgery from the position of the AS2 receiver, including reaching hosts that are only routable from inside the deployment's network, and where the outbound connection carries credentials configured for MDN delivery those credentials are presented to the attacker-chosen destination.<br><br>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The asynchronous MDN destination is now constrained rather than taken verbatim from the inbound message. For deployments that cannot upgrade immediately, restrict outbound connectivity from the AS2 receiver to the partner endpoints it legitimately delivers receipts to, and do not attach credentials to MDN delivery that are valid for any host other than those partners.</p>

### References
* https://camel.apache.org/security/CVE-2026-80344.html
* https://issues.apache.org/jira/browse/CAMEL-24417
* https://github.com/apache/camel/pull/25637
* https://github.com/apache/camel/pull/25763
* https://github.com/apache/camel/pull/25764


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty-HTTP Security Constraint Bypass via Case-Sensitive Context-Path Matching ## { #CVE-2026-80343 }

CVE-2026-80343 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80343) [\[CVE json\]](./CVE-2026-80343.cve.json)

_Last updated: 2026-10-19T10:27:57.678Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Handling of Case Sensitivity vulnerability in Apache Camel Netty HTTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The camel-netty-http security constraint compared the request path against the configured context path using a case-sensitive match, while the routing that dispatches the request to the endpoint did not apply the same rule. The two comparisons therefore disagreed for any path whose case differed from the configured value. An external caller could alter the case of a character in a path segment so that the security constraint no longer recognised the path as protected, while the request still dispatched to the same endpoint. The result is that the constraint is skipped and the protected route is reached without satisfying it. No credential, prior access or special configuration is required beyond being able to send a request to the consumer.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The constraint now matches the request path with the same case rules the dispatch uses, so the two can no longer disagree. For deployments that cannot upgrade immediately, place the authorization decision in front of the Camel consumer, for example in a reverse proxy that normalises the request path before forwarding.</p>

### References
* https://camel.apache.org/security/CVE-2026-80343.html
* https://issues.apache.org/jira/browse/CAMEL-24412
* https://github.com/apache/camel/pull/25578
* https://github.com/apache/camel/pull/25761
* https://github.com/apache/camel/pull/25762


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-OAuth Authentication Bypass via Fail-Open Processors ## { #CVE-2026-80312 }

CVE-2026-80312 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-80312) [\[CVE json\]](./CVE-2026-80312.cve.json)

_Last updated: 2026-10-19T10:27:32.910Z_

### Affected

* Apache Camel from 4.11.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Authentication vulnerability in Apache Camel OAuth component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The camel-oauth processors that guard a route did not stop the exchange when authentication could not be completed. Where a failure to establish an authenticated session should have terminated routing and returned an error to the caller, the processors fell through and returned control to the route, so the request continued to the protected endpoint as though authentication had succeeded. The effect is a fail-open authentication guard: an unauthenticated caller reached whatever the route did next. The condition is reached on the ordinary request path of a route configured to require OAuth, and needs no special configuration or prior access on the caller's part.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. Users on the 4.22.x LTS releases stream should upgrade to 4.22.1. The processors now stop the exchange and set the appropriate error status whenever an authenticated session cannot be established, so a failed authentication no longer reaches the protected part of the route. For deployments that cannot upgrade immediately, place an explicit authorization check after the OAuth processor rather than relying on it to halt the exchange, and verify that the route stops on failure.</p>

### References
* https://camel.apache.org/security/CVE-2026-80312.html
* https://issues.apache.org/jira/browse/CAMEL-24411
* https://github.com/apache/camel/pull/25567
* https://github.com/apache/camel/pull/25575
* https://github.com/apache/camel/pull/25576


### Credits
* Claude Security (finder)
* Andrea Cosentino (remediation developer)


## camel-azure-files resolved the remote path of a polled file from the name reported in the server directory listing without constraining it to the directory being polled, so a listing entry containing traversal segments could be moved outside ## { #CVE-2026-79986 }

CVE-2026-79986 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79986) [\[CVE json\]](./CVE-2026-79986.cve.json)

_Last updated: 2026-10-19T10:25:56.231Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel Azure Files component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The Camel remote-file consumers poll a directory on a remote server and build the absolute remote path of each file by concatenating the configured directory with the file name reported in the server's directory listing. That concatenation (FtpUtils.absoluteFilePath and GenericFileConsumer) applied no lexical normalization and no check that the result stayed inside the directory being polled, and the resulting path became the operand for every subsequent remote operation on the file: retrieval (FtpOperations.retrieveFile / SftpOperations, reached from GenericFileConsumer where the retrieve name is taken verbatim from GenericFile.getAbsoluteFilePath), deletion when delete=true (GenericFileDeleteProcessStrategy), and renaming when move, preMove, moveFailed or readLock=rename is configured (GenericFileProcessStrategySupport and GenericFileRenameExclusiveReadLockStrategy). Neither isValidFile nor isMatched performed any containment check. A listing entry that is not a single path segment therefore resolved to a path outside the configured polling directory, causing Camel to read, delete or rename files outside it using the endpoint's own credentials. A listing name is not route-controlled data. It is supplied by the remote server, and the FTP control channel carries no integrity protection at all, so an on-path attacker can rewrite a LIST response without holding any credentials; a compromised, malicious or multi-tenant server, or a server backed by a virtual filesystem, can emit such a name directly. Retrieval is reachable in a default consumer configuration, since the remote consumers download every listed file; deletion and renaming additionally require one of the disposition options above, all of which are common. Escape from the directory Camel was configured to poll is unconditional, while escape from the server's own account boundary additionally depends on whether that server confines the account. The jailStartingDirectory option, which is documented as restricting Camel to the starting directory and is enabled by default, governed producer writes and, since the localWorkDirectory containment work, consumer downloads to the local work directory - but it did not constrain this remote operand, so its name and description claimed a boundary that was not enforced here. The same entry point had already been recognised on the local side: the localWorkDirectory download path was constrained so that a remote file name containing parent-directory segments could not resolve outside the local work directory. The remote operand was the remaining half of that surface. This artifact provides the azure-files scheme. Its consumer derives from the same RemoteFileConsumer base class and composed the remote path through a plain concatenation helper, so it inherited the same unconstrained resolution. Reaching it requires a listing name that is not a single path segment, which the Azure Files REST service does not normally return; the exposure was corrected on the same basis as the other remote-file consumers rather than from a demonstrated proof of concept against this scheme.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.22.x releases stream should upgrade to 4.22.1. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. The 4.14.x stream reached end of life and does not receive this fix; users on it should move to a supported releases stream.</p>

### References
* https://camel.apache.org/security/CVE-2026-79986.html
* https://issues.apache.org/jira/browse/CAMEL-24487
* https://github.com/apache/camel/pull/25730
* https://github.com/apache/camel/pull/25745
* https://github.com/apache/camel/pull/25746
* https://github.com/apache/camel/pull/25747


### Credits
* Dilrevx, NSSL, SJTU (reporter)
* Andrea Cosentino (remediation developer)


## camel-smb resolved the remote path of a polled file from the name reported in the server directory listing without constraining it to the directory being polled, so a listing entry containing traversal segments could be moved outside ## { #CVE-2026-79985 }

CVE-2026-79985 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79985) [\[CVE json\]](./CVE-2026-79985.cve.json)

_Last updated: 2026-10-19T10:16:13.175Z_

### Affected

* Apache Camel from 4.2.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel SMB component.</p><p>This issue affects Apache Camel: from 4.2.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The Camel remote-file consumers poll a directory on a remote server and build the absolute remote path of each file by concatenating the configured directory with the file name reported in the server's directory listing. That concatenation (FtpUtils.absoluteFilePath and GenericFileConsumer) applied no lexical normalization and no check that the result stayed inside the directory being polled, and the resulting path became the operand for every subsequent remote operation on the file: retrieval (FtpOperations.retrieveFile / SftpOperations, reached from GenericFileConsumer where the retrieve name is taken verbatim from GenericFile.getAbsoluteFilePath), deletion when delete=true (GenericFileDeleteProcessStrategy), and renaming when move, preMove, moveFailed or readLock=rename is configured (GenericFileProcessStrategySupport and GenericFileRenameExclusiveReadLockStrategy). Neither isValidFile nor isMatched performed any containment check. A listing entry that is not a single path segment therefore resolved to a path outside the configured polling directory, causing Camel to read, delete or rename files outside it using the endpoint's own credentials. A listing name is not route-controlled data. It is supplied by the remote server, and the FTP control channel carries no integrity protection at all, so an on-path attacker can rewrite a LIST response without holding any credentials; a compromised, malicious or multi-tenant server, or a server backed by a virtual filesystem, can emit such a name directly. Retrieval is reachable in a default consumer configuration, since the remote consumers download every listed file; deletion and renaming additionally require one of the disposition options above, all of which are common. Escape from the directory Camel was configured to poll is unconditional, while escape from the server's own account boundary additionally depends on whether that server confines the account. The jailStartingDirectory option, which is documented as restricting Camel to the starting directory and is enabled by default, governed producer writes and, since the localWorkDirectory containment work, consumer downloads to the local work directory - but it did not constrain this remote operand, so its name and description claimed a boundary that was not enforced here. The same entry point had already been recognised on the local side: the localWorkDirectory download path was constrained so that a remote file name containing parent-directory segments could not resolve outside the local work directory. The remote operand was the remaining half of that surface. This artifact provides the smb scheme. Its consumer walks the share listing on its own rather than through RemoteFileConsumer, skipping only the exact "." and ".." entries, so a name carrying traversal segments in any other form was concatenated unchecked. Reaching it requires a server that emits a listing name which is not a single path segment, which a conforming SMB2 implementation does not do; the exposure was corrected on the same basis as the other remote-file consumers rather than from a demonstrated proof of concept against this scheme.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.22.x releases stream should upgrade to 4.22.1. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. The 4.14.x stream reached end of life and does not receive this fix; users on it should move to a supported releases stream.</p>

### References
* https://camel.apache.org/security/CVE-2026-79985.html
* https://issues.apache.org/jira/browse/CAMEL-24487
* https://github.com/apache/camel/pull/25730
* https://github.com/apache/camel/pull/25745
* https://github.com/apache/camel/pull/25746
* https://github.com/apache/camel/pull/25747


### Credits
* Dilrevx, NSSL, SJTU (reporter)
* Andrea Cosentino (remediation developer)


## camel-mina-sftp resolved the remote path of a polled file from the name reported in the server directory listing without constraining it to the directory being polled, so a listing entry containing traversal segments could be moved outside ## { #CVE-2026-79984 }

CVE-2026-79984 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79984) [\[CVE json\]](./CVE-2026-79984.cve.json)

_Last updated: 2026-10-19T10:15:37.112Z_

### Affected

* Apache Camel from 4.18.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel Mina SFTP component.</p><p>This issue affects Apache Camel: from 4.18.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The Camel remote-file consumers poll a directory on a remote server and build the absolute remote path of each file by concatenating the configured directory with the file name reported in the server's directory listing. That concatenation (FtpUtils.absoluteFilePath and GenericFileConsumer) applied no lexical normalization and no check that the result stayed inside the directory being polled, and the resulting path became the operand for every subsequent remote operation on the file: retrieval (FtpOperations.retrieveFile / SftpOperations, reached from GenericFileConsumer where the retrieve name is taken verbatim from GenericFile.getAbsoluteFilePath), deletion when delete=true (GenericFileDeleteProcessStrategy), and renaming when move, preMove, moveFailed or readLock=rename is configured (GenericFileProcessStrategySupport and GenericFileRenameExclusiveReadLockStrategy). Neither isValidFile nor isMatched performed any containment check. A listing entry that is not a single path segment therefore resolved to a path outside the configured polling directory, causing Camel to read, delete or rename files outside it using the endpoint's own credentials. A listing name is not route-controlled data. It is supplied by the remote server, and the FTP control channel carries no integrity protection at all, so an on-path attacker can rewrite a LIST response without holding any credentials; a compromised, malicious or multi-tenant server, or a server backed by a virtual filesystem, can emit such a name directly. Retrieval is reachable in a default consumer configuration, since the remote consumers download every listed file; deletion and renaming additionally require one of the disposition options above, all of which are common. Escape from the directory Camel was configured to poll is unconditional, while escape from the server's own account boundary additionally depends on whether that server confines the account. The jailStartingDirectory option, which is documented as restricting Camel to the starting directory and is enabled by default, governed producer writes and, since the localWorkDirectory containment work, consumer downloads to the local work directory - but it did not constrain this remote operand, so its name and description claimed a boundary that was not enforced here. The same entry point had already been recognised on the local side: the localWorkDirectory download path was constrained so that a remote file name containing parent-directory segments could not resolve outside the local work directory. The remote operand was the remaining half of that surface. This artifact provides the mina-sftp scheme, an alternative SFTP implementation whose consumer derives from the same RemoteFileConsumer base class and therefore inherited the same unconstrained resolution.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.22.x releases stream should upgrade to 4.22.1. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. The 4.14.x stream reached end of life and does not receive this fix; users on it should move to a supported releases stream.</p>

### References
* https://camel.apache.org/security/CVE-2026-79984.html
* https://issues.apache.org/jira/browse/CAMEL-24487
* https://github.com/apache/camel/pull/25730
* https://github.com/apache/camel/pull/25745
* https://github.com/apache/camel/pull/25746
* https://github.com/apache/camel/pull/25747


### Credits
* Dilrevx, NSSL, SJTU (reporter)
* Andrea Cosentino (remediation developer)


## camel-ftp resolved the remote path of a polled file from the name reported in the server directory listing without constraining it to the directory being polled, so a listing entry containing traversal segments could be moved outside ## { #CVE-2026-79983 }

CVE-2026-79983 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-79983) [\[CVE json\]](./CVE-2026-79983.cve.json)

_Last updated: 2026-10-19T10:08:46.456Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Apache Camel FTP component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The Camel remote-file consumers poll a directory on a remote server and build the absolute remote path of each file by concatenating the configured directory with the file name reported in the server's directory listing. That concatenation (FtpUtils.absoluteFilePath and GenericFileConsumer) applied no lexical normalization and no check that the result stayed inside the directory being polled, and the resulting path became the operand for every subsequent remote operation on the file: retrieval (FtpOperations.retrieveFile / SftpOperations, reached from GenericFileConsumer where the retrieve name is taken verbatim from GenericFile.getAbsoluteFilePath), deletion when delete=true (GenericFileDeleteProcessStrategy), and renaming when move, preMove, moveFailed or readLock=rename is configured (GenericFileProcessStrategySupport and GenericFileRenameExclusiveReadLockStrategy). Neither isValidFile nor isMatched performed any containment check. A listing entry that is not a single path segment therefore resolved to a path outside the configured polling directory, causing Camel to read, delete or rename files outside it using the endpoint's own credentials. A listing name is not route-controlled data. It is supplied by the remote server, and the FTP control channel carries no integrity protection at all, so an on-path attacker can rewrite a LIST response without holding any credentials; a compromised, malicious or multi-tenant server, or a server backed by a virtual filesystem, can emit such a name directly. Retrieval is reachable in a default consumer configuration, since the remote consumers download every listed file; deletion and renaming additionally require one of the disposition options above, all of which are common. Escape from the directory Camel was configured to poll is unconditional, while escape from the server's own account boundary additionally depends on whether that server confines the account. The jailStartingDirectory option, which is documented as restricting Camel to the starting directory and is enabled by default, governed producer writes and, since the localWorkDirectory containment work, consumer downloads to the local work directory - but it did not constrain this remote operand, so its name and description claimed a boundary that was not enforced here. The same entry point had already been recognised on the local side: the localWorkDirectory download path was constrained so that a remote file name containing parent-directory segments could not resolve outside the local work directory. The remote operand was the remaining half of that surface. This artifact provides the ftp, ftps and sftp schemes, all of which are affected. The reporter demonstrated the issue end to end against an ftp endpoint, driving a Camel route with a malicious server whose LIST response named a file outside the polled directory.</p><p>Upgrade to Apache Camel 4.23.0, which fixes the issue. Users on the 4.22.x releases stream should upgrade to 4.22.1. Users on the 4.18.x LTS releases stream should upgrade to 4.18.5. The 4.14.x stream reached end of life and does not receive this fix; users on it should move to a supported releases stream.&nbsp;</p>

### References
* https://camel.apache.org/security/CVE-2026-79983.html
* https://issues.apache.org/jira/browse/CAMEL-24487
* https://github.com/apache/camel/pull/25730
* https://github.com/apache/camel/pull/25745
* https://github.com/apache/camel/pull/25746
* https://github.com/apache/camel/pull/25747


### Credits
* Dilrevx, NSSL, SJTU (reporter)
* Andrea Cosentino (remediation developer)


## Camel-Undertow: the endpoint discarded the undertow-specific header filter strategy in favour of the base HTTP one, so the undertow filtering never ran on endpoint-configured routes ## { #CVE-2026-78329 }

CVE-2026-78329 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78329) [\[CVE json\]](./CVE-2026-78329.cve.json) [\[OSV json\]](./CVE-2026-78329.osv.json)



_Last updated: 2026-08-24T16:22:14.568Z_

### Affected

* Apache Camel from 4.11.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Improper input validation vulnerability in Apache Camel Undertow component.</p><p>This issue affects Apache Camel: from 4.11.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>UndertowEndpoint defaulted its headerFilterStrategy field to the base HttpHeaderFilterStrategy and pushed that instance into the UndertowHttpBinding it creates lazily, overwriting the UndertowHeaderFilterStrategy that DefaultUndertowHttpBinding installs in its own constructor. Unless a deployment supplied a custom binding or an explicit headerFilterStrategy, the undertow-specific filtering therefore never executed on endpoint-configured routes: the strategy object was constructed and immediately replaced before it could be consulted. The consequence is that the legacy websocket. Exchange-header prefix was not filtered at the undertow transport boundary in either direction, so an undertow HTTP consumer mapped inbound wire headers of that form onto the Exchange, where an undertow WebSocket producer reads them as dispatch directives and can be made to deliver to a peer other than the one the route selected; and header names that undertow itself does not accept were mapped onto the Exchange rather than being skipped. Rest DSL consumers were never affected, because UndertowComponent assigns UndertowRestHeaderFilterStrategy explicitly, which extends the undertow strategy. This is not a regression of CVE-2025-30177: the base HttpHeaderFilterStrategy configures the inbound Camel-prefix filter itself, so the protection introduced by that advisory continued to work through the base class and was never lost. What the change did was leave the undertow strategy orphaned on the endpoint path, with the effect that two subsequent corrections written into it - one skipping header names undertow rejects, one filtering the legacy websocket. prefix in both directions - were applied to a class the endpoint no longer used and never took effect in the releases that shipped them.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, configure the strategy explicitly rather than relying on the default, for example by binding an UndertowHeaderFilterStrategy in the registry and referencing it on the endpoint as undertow:http://0.0.0.0:8080/foo?headerFilterStrategy=#myStrategy, and additionally strip the dispatch headers at the trust boundary with removeHeaders(“websocket.*”). Note a residual limitation that upgrading does not remove: the undertow component deliberately keeps the websocket. values as part of its externally visible API contract, and UndertowProducer reads them with in.getHeader, which does not consult a HeaderFilterStrategy at all. The restored filtering is therefore defence in depth at the undertow transport boundary only. A route that carries an untrusted message from a non-undertow consumer into an undertow producer is not protected by this fix and must strip those headers itself.</p>

### References
* https://camel.apache.org/security/CVE-2026-78329.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Barak Srour from Apiiro (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Camel-Spring-Redis Unfiltered Java Deserialization of Redis Payloads ## { #CVE-2026-78165 }

CVE-2026-78165 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78165) [\[CVE json\]](./CVE-2026-78165.cve.json)

_Last updated: 2026-10-19T10:08:16.093Z_

### Affected

* Apache Camel from 2.11.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Spring Redis component.</p><p>This issue affects Apache Camel: from 2.11.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>RedisConfiguration.getSerializer lazily built a bare JdkSerializationRedisSerializer whenever no serializer option was configured, and that instance was used for every read the component performs. Spring's implementation delegates through DeserializingConverter to DefaultDeserializer, which reads the bytes with a ConfigurableObjectInputStream and installs no java.io.ObjectInputFilter on the stream, so an arbitrary serialized class graph was materialised and its readObject method executed. RedisConsumer.setBody applied that serializer to the raw bytes of every message published to the subscribed channels, before the Exchange was constructed and therefore before any route logic could inspect the message, so an actor able to issue PUBLISH on a subscribed channel reached the deserialization sink directly. The same default serializer backed the RedisTemplate built by RedisConfiguration.createDefaultTemplate, so the producer read commands GET, HGET, HGETALL and HVALS deserialized whatever was stored in the Redis keyspace, and SpringRedisIdempotentRepository shared that template. Configuring a custom redisTemplate did not close the consumer path, because RedisConsumer.setBody reads getSerializer directly rather than the serializer attached to the template, so a deployment that had wired a String serializer into its own template remained exposed on the consumer side unless it also set the serializer option. The component never constructed a java.io.ObjectInputStream itself, which is why earlier passes over the Camel codebase for unfiltered Java deserialization did not reach it. The behaviour dates back to the introduction of the component, first released in 2.11.0, and was unchanged until this fix.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. For deployments that cannot upgrade immediately, set the JVM-wide jdk.serialFilter system property, which the affected code path honours because it reads through a java.io.ObjectInputStream, for example -Djdk.serialFilter=!java.net.**;java.**;javax.**;org.apache.camel.**;!* ; or set the serializer endpoint option to a serializer that does not use Java serialization, such as StringRedisSerializer, noting that this must be set as the serializer option and not only on a custom redisTemplate. As defence in depth, require authentication on the Redis instance and restrict which clients may publish to the subscribed channels, and do not expose a Redis instance consumed by Camel to untrusted networks.</p>

### References
* https://camel.apache.org/security/CVE-2026-78165.html
* https://issues.apache.org/jira/browse/CAMEL-24421
* https://github.com/apache/camel/pull/25587
* https://github.com/apache/camel/pull/25588
* https://github.com/apache/camel/pull/25589
* https://github.com/apache/camel/pull/25734


### Credits
* Leon Zlobecki (finder)
* Andrea Cosentino (remediation developer)


## HTTP producers resolve property placeholders in message-supplied URI override headers ## { #CVE-2026-78164 }

CVE-2026-78164 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78164) [\[CVE json\]](./CVE-2026-78164.cve.json)

_Last updated: 2026-10-19T10:07:38.792Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected
* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected
* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected
* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected
* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Improper Neutralization of Special Elements Used in a Template Engine and Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel HTTP, Netty HTTP, Undertow and Vert.x HTTP components.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The Camel HTTP producer families let an inbound message override the endpoint URI through the CamelHttpUri and CamelRestHttpUri headers, and then passed that message-supplied string through CamelContext.resolvePropertyPlaceholders() before using it. Property-placeholder resolution is a configuration-resolution facility, not a URI-parsing step: it reaches operating-system environment variables, JVM system properties, every PropertiesFunction registered on the classpath - including the AWS, Azure, GCP, HashiCorp, IBM, CyberArk and Kubernetes secret functions - and, through camel-bean, the invocation of a no-argument method on any bean in the registry. Applying it to Exchange content therefore turned a URI string into a configuration- and bean-evaluation context. A route author opted into none of this: a plain static to("http://backend/api") was sufficient. Seven call sites were affected: HttpHelper.createURL and HttpHelper.createMethod in camel-http-common, HttpMethodHelper.createMethod in camel-http, VertxHttpHelper.resolveHttpURI in camel-vertx-http, UndertowHelper.createURL and UndertowHelper.createMethod in camel-undertow, and NettyHttpHelper.createURL in camel-netty-http. The bridgeEndpoint option did not bound the exposure: it suppresses the CamelHttpUri override in the createURL family but not in the createMethod family, so a route using the documented bridging configuration still resolved placeholders taken from the header, and CamelRestHttpUri was consumed before any bridgeEndpoint check in all four components. Only camel-http offered an opt-out, skipControlHeaders, which defaults to false. Reaching the headers did not always require header injection, because several Camel HTTP consumers populate CamelHttpUri from the request line themselves as a documented reverse-proxy feature. An unresolvable placeholder additionally produced a RuntimeExchangeException whose message echoed the URI, which distinguishes a set from an unset configuration key even where no outbound request is made. The behaviour predates the 4.x line; it dates back to the camel-http4 and camel-netty4 components. This advisory continues the alignment CAMEL-24282 applied to the toD and enrich dynamic-URI EIPs in 4.22.0, extending the same build-time-resolution contract to the HTTP producer components.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. For deployments that cannot upgrade immediately, strip the override headers at the trust boundary before the producer with removeHeader("CamelHttpUri") and removeHeader("CamelRestHttpUri"), or set skipControlHeaders=true on camel-http endpoints, which is the only component offering that option. Note that bridgeEndpoint=true is not a workaround: it suppresses the header override when the outbound URL is built but not when the header is re-parsed for the query string. Percent-encoding the placeholder delimiters is likewise not a mitigation for camel-netty-http, whose binding decodes the request path before the value reaches the header, so proxy or WAF rules written against the raw delimiters do not help there. As defence in depth, ensure consumers exposed to untrusted senders apply a strict inbound HeaderFilterStrategy over the Camel namespace, and resolve secrets through a vault rather than through environment variables or system properties that a placeholder can name.</p>

### References
* https://camel.apache.org/security/CVE-2026-78164.html
* https://issues.apache.org/jira/browse/CAMEL-24418
* https://github.com/apache/camel/pull/25571
* https://github.com/apache/camel/commit/ba5aced7f6a1c38a963020575676ad4c76b492cf
* https://github.com/apache/camel/commit/9f8a185e315ce9e120889c4106be3dbf4688e507
* https://github.com/apache/camel/commit/7cec534c66969015d85e56631143174dd150ed94


### Credits
* 1428265354@qq.com (finder)
* Andrea Cosentino (remediation developer)


## Camel-Docling Unvalidated Message Body Input Source Enables Server-Side Request Forgery and Local File Disclosure ## { #CVE-2026-78163 }

CVE-2026-78163 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78163) [\[CVE json\]](./CVE-2026-78163.cve.json)

_Last updated: 2026-10-19T10:07:05.722Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Server-Side Request Forgery (SSRF), Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') and Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Docling component.</p><p>This issue affects Apache Camel: from 4.15.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>DoclingProducer decided what a String message body meant by inspecting its prefix. A body starting with http:// or https:// was handed to Docling as a remote URL to fetch, a body starting with / or containing a backslash was read from the local filesystem, and anything else was written to a temporary file and converted as document content. The mode was chosen implicitly and no endpoint option allowed a route author to pin the component to a single interpretation, so a route that means convert whatever text arrives in the body silently became a fetcher of remote resources or a reader of local files whenever the text happened to begin with one of those prefixes. The only guard applied to the derived value was a size check, and that check was wrapped in an existence test, so a path that resolved to nothing, or to a pseudo-file reporting a size of zero, passed without being checked at all. Five call sites reached the two sinks: the CLI mode appended the value as the final positional argument of the docling subprocess, and the docling-serve mode passed it either to HttpSource for the backend to fetch or to Files.readAllBytes so that the content could be base64-encoded and uploaded. Because the exchange body is never filtered by a HeaderFilterStrategy, unlike the Camel header namespace, a sender able to place text in a message that a route forwards into a docling endpoint could reach both sinks without any opt-in from the deployment.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. For deployments that cannot upgrade immediately, do not route message bodies that originate outside the deployment into a docling endpoint, and pass the document through a typed body such as File, byte[] or InputStream, or through the CamelDoclingInputFilePath header, so that the body is never subject to prefix interpretation.</p>

### References
* https://camel.apache.org/security/CVE-2026-78163.html
* https://issues.apache.org/jira/browse/CAMEL-24422
* https://github.com/apache/camel/pull/25596
* https://github.com/apache/camel/pull/25733
* https://github.com/apache/camel/pull/25744


### Credits
* Li Zhiyao (BUPT) (finder)
* Andrea Cosentino (remediation developer)


## Camel-Hazelcast Managed Instances Missing Java Deserialization Filter (Incomplete Fix for CVE-2026-43865) ## { #CVE-2026-78162 }

CVE-2026-78162 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-78162) [\[CVE json\]](./CVE-2026-78162.cve.json)

_Last updated: 2026-10-19T10:03:55.708Z_

### Affected

* Apache Camel from 4.0.0 before 4.18.5
* Apache Camel from 4.19.0 before 4.22.1
* Apache Camel at 4.18.5 unaffected
* Apache Camel at 4.22.1 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.18.5, from 4.19.0 before 4.22.1.</p><p>The camel-hazelcast component applies a default Hazelcast JavaSerializationFilterConfig to the instances it creates from its own configuration, a protection introduced by CVE-2026-43865. That change did not reach two of the configuration paths Camel builds itself, so those paths continued to create Hazelcast instances whose Java deserialization is unrestricted. ReplicatedHazelcastAggregationRepository extends HazelcastAggregationRepository but overrides doStart() without calling super.doStart(), keeping its own copy of the bootstrap block, and therefore never received the filter: a route using it without supplying a hazelcastInstance starts a Hazelcast member that deserializes values read from the backing ReplicatedMap with no class restriction. HazelcastDefaultComponent#getOrCreateHzClientInstance() builds its own ClientConfig when hazelcastMode=client is selected and neither a referenced ClientConfig nor hazelcastConfigUri is supplied, and likewise applied no filter, so client-mode endpoints behaved differently from node-mode endpoints for an otherwise identical configuration. In both cases an attacker able to publish into the Hazelcast cluster that the affected instance is attached to can cause a serialized Java object of their choosing to be deserialized inside Hazelcast's own serialization layer, before Camel processes the exchange, resulting in remote code execution. Hazelcast clusters have neither authentication nor TLS enabled by default. Selecting client mode is a topology choice rather than a security option, so neither path required the deployment to opt in to unsafe behaviour.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.1. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.5. The 4.14.x releases stream and earlier reached end of life before this issue was resolved and will not receive a fix, so deployments on those lines must move to a supported release. For deployments that cannot upgrade immediately, supply an explicit Hazelcast configuration carrying a JavaSerializationFilterConfig, or inject a pre-built HazelcastInstance, since a user-supplied configuration is never overwritten by Camel. Alternatively set the JVM-wide filter -Djdk.serialFilter=!java.net.;java.;javax.;org.apache.camel.;!* and enable Hazelcast cluster authentication and TLS to restrict who can reach the cluster.</p>

### References
* https://camel.apache.org/security/CVE-2026-78162.html
* https://issues.apache.org/jira/browse/CAMEL-24413
* https://issues.apache.org/jira/browse/CAMEL-24420
* https://github.com/apache/camel/pull/25566
* https://github.com/apache/camel/pull/25595
* https://github.com/apache/camel/pull/25599
* https://github.com/apache/camel/pull/25600
* https://camel.apache.org/security/CVE-2026-43865.html


### Credits
* cattier from TCBS (finder)
* Leon Zlobecki (finder)
* Andrea Cosentino (remediation developer)


## Camel-A2A Push Notification Webhook Guard Accepts IPv6 Unique Local Addresses Reached Through a Host Name ## { #CVE-2026-71569 }

CVE-2026-71569 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71569) [\[CVE json\]](./CVE-2026-71569.cve.json)

_Last updated: 2026-10-29T10:31:00.033Z_

### Affected

* Apache Camel from 4.21.0 before 4.22.2
* Apache Camel at 4.22.2 unaffected
* Apache Camel at 4.23.0 unaffected


### Description

<p>Server-Side Request Forgery (SSRF) vulnerability in Apache Camel A2A component.</p><p>This issue affects Apache Camel: from 4.21.0 before 4.22.2.</p><p>WebhookUrlValidator classified a push notification webhook host in two places that did not agree. A host written as an IP literal was matched against a list of string prefixes that named the IPv6 unique local range fc00::/7, while a host reached through a name was resolved and the resulting address classified with the InetAddress predicates isLoopbackAddress, isAnyLocalAddress, isLinkLocalAddress and isSiteLocalAddress. Those predicates do not cover the same ground as the prefix list: isSiteLocalAddress reports the deprecated fec0::/10 block and not the fc00::/7 unique local addresses that replaced it, and the JDK carries no predicate for them at all. The same address was therefore accepted or rejected depending on how it was written, and a webhook URL whose host name resolved into fc00::/7 passed a guard that refused the identical address given as a literal. PushNotificationDispatcher then sent the push notification to that address, together with any Authorization header carried in the same configuration, whose scheme and credentials the registering caller supplies. The webhook URL arrives as TaskPushNotificationConfig.url from the caller registering the push notification, so it is attacker-controlled, and allowLocalWebhookUrls is false by default, which is the configuration in which the guard is expected to hold. The response is not relayed back to the caller who registered the configuration, so what the gap yields is a blind outbound HTTPS request from the Camel process to an internal address the guard was written to refuse; reaching a service that way additionally requires that the name resolve into fc00::/7 in the target environment, that an HTTPS service be listening on that address, and that the TLS handshake succeed for the name being requested, which is why the severity is assessed medium. The same string pre-check was also wrong in the other direction: it matched the raw host string without first establishing that the host was an IP literal, so any name merely beginning with fc or fd, such as fcm.googleapis.com, was refused outright.</p><p>Users are recommended to upgrade to version 4.23.0, which fixes the issue. If users are on the 4.22.x releases stream, then they are suggested to upgrade to 4.22.2. The 4.21.x release line reached end of life before this issue was resolved and will not receive a fix, so deployments on it must move to a supported release. Both the literal and the resolved path now classify the address from its raw bytes with one shared classifier, which recognises fc00::/7 and the shared address space 100.64.0.0/10, as well as IPv4-compatible, NAT64 (64:ff9b::/96) and 6to4 (2002::/16) addresses whose embedded IPv4 address is not globally routable. For deployments that cannot upgrade immediately, place authentication in front of the A2A push notification configuration path so that the webhook URL does not arrive from an untrusted caller, and deny egress from the Camel process to fc00::/7 at the network level; where the deployment has no need of IPv6, starting the JVM with -Djava.net.preferIPv4Stack=true removes the address class the gap turns on. Note that allowLocalWebhookUrls=false is already the default and does not by itself close the gap.</p>

### References
* https://camel.apache.org/security/CVE-2026-71569.html
* https://issues.apache.org/jira/browse/CAMEL-24371
* https://github.com/apache/camel/pull/25406
* https://github.com/apache/camel/pull/26583


### Credits
* 2122295973@qq.com (finder)
* Andrea Cosentino (remediation developer)


## Camel-Atmosphere-Websocket: WebSocket dispatch header injection ## { #CVE-2026-71300 }

CVE-2026-71300 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-71300) [\[CVE json\]](./CVE-2026-71300.cve.json) [\[OSV json\]](./CVE-2026-71300.osv.json)



_Last updated: 2026-08-24T16:21:12.809Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Improper input validation vulnerability in Apache Camel Atmosphere Websocket component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>The camel-atmosphere-websocket producer selects which connected WebSocket peers a message is delivered to through Exchange headers, and the string values of those headers sat outside the Camel namespace: websocket.connectionKey and websocket.connectionKey.list, along with websocket.sendToAll, websocket.eventType and websocket.errorType. WebsocketEndpoint extends ServletEndpoint and so inherits HttpHeaderFilterStrategy, which filters only the Camel and camel prefixes; the dotted names therefore fell outside the filtered namespace and were admitted in both directions by every HTTP-family consumer. In a route bridging an HTTP consumer into an atmosphere-websocket producer, an external sender could supply the list header and take over the producer's dispatch decision. WebsocketProducer.process tests the list header before the single-key header, so an injected value discarded the recipient the route had selected: a notification intended for one connected client could be suppressed, or delivered instead to a different client whose connection key the sender knows. The header need not be a query parameter and need not be supplied as a list literally - Camel's HTTP binding promotes a repeated header name, and a bracketed value, to a List when mapping onto the Exchange - so an ordinary inbound HTTP header is sufficient to reach the list-valued branch. This is distinct from CVE-2026-55993, which concerns the consumer-side query-parameter path in the same component. The behaviour dates back to the introduction of these constants, first released in 2.17.0, and was unchanged until this fix.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, strip the dispatch headers at the trust boundary before the producer, for example with removeHeaders(“websocket.*”) placed between the HTTP consumer and the atmosphere-websocket producer. Note that the fix renames the header string values into the Camel namespace, which is a breaking change for routes that set them by literal string: routes referencing the WebsocketConstants fields symbolically are unaffected, and the change is documented in the upgrade guides. As defence in depth, do not bridge an untrusted HTTP consumer directly into a WebSocket producer whose dispatch is header-driven without stripping the dispatch namespace first.</p>

### References
* https://camel.apache.org/security/CVE-2026-71300.html


### Credits
* Barak Srour from Apiiro (finder)
* Andrea Cosentino (remediation developer)


## Camel-platform-http-main: when JWT authentication was configured with a keystore but no issuer or audience, the iss and aud claims were never validated, so any unexpired token signed by a trusted key was accepted ## { #CVE-2026-66908 }

CVE-2026-66908 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66908) [\[CVE json\]](./CVE-2026-66908.cve.json) [\[OSV json\]](./CVE-2026-66908.osv.json)



_Last updated: 2026-08-24T16:14:14.095Z_

### Affected

* Apache Camel from 4.8.0 before 4.22.0


### Description

<p>Improper Authentication vulnerability in Apache Camel Platform HTTP Main component.</p><p>This issue affects Apache Camel: from 4.8.0 before 4.22.0.</p><p>The camel-main embedded HTTP server can protect its endpoints with JWT authentication, configured through authenticationEnabled together with the JWT keystore properties. JWTAuthenticationConfigurer.buildJwtOptions returned null when neither jwtIssuer nor jwtAudience was configured, and the caller then skipped the JWTAuthOptions.setJWTOptions call entirely, so the Vert.x JWTAuth instance was built from the keystore alone. The result was that inbound tokens were checked only for signature and expiry: the iss and aud claims were not validated at all. Nothing signalled this - the server started normally and reported no warning - so a deployment configured the documented way silently enforced less than the operator believed it had enabled, and the component documentation itself presented signature and expiry checking as the default with issuer and audience as an optional extra. Both the application server and the management server were affected, because the omission was in each of the two configureAuthentication paths. Any unexpired token signed by any key the configured keystore trusts was therefore accepted, regardless of which issuer minted it or which audience it was intended for. How far that reaches depends on the trust set of the keystore: where the signing key belongs to a shared or multi-tenant identity provider, a token legitimately issued for an entirely different audience is accepted, while a keystore holding a dedicated signer narrows it to reuse of tokens minted for other services within the same trust domain. The jwtIssuer and jwtAudience options did not exist before 4.21.0, so on earlier releases there was no supported way to have these claims enforced at all.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. From 4.22.0 the server refuses to start when a JWT keystore is configured but neither jwtIssuer nor jwtAudience is set, naming the properties involved, and a deployment that genuinely wants signature and expiry validation only must say so explicitly with the new jwtAllowMissingIssuerAndAudience option, which defaults to false. This behaviour is fixed only on 4.22.0. The 4.14.9 and 4.18.4 releases do not change the default: they add the jwtIssuer and jwtAudience options so that operators on those maintenance lines can enforce the claims by configuration, and an installation that upgrades to 4.14.9 or 4.18.4 without also setting at least one of those two properties is still accepting any unexpired token signed by a trusted key. Users on 4.14.x or 4.18.x should therefore upgrade to 4.14.9 or 4.18.4 and then set jwtIssuer, jwtAudience, or both. Releases from 4.8.0 up to and including 4.21.x offer no way to enforce these claims and should be moved to a version that does. Independently of version, restrict the JWT keystore to the smallest possible trust set - ideally a signer dedicated to this service rather than a shared identity-provider key - and where a gateway already validates issuer and audience in front of the server, ensure it cannot be bypassed.</p><p>Notes:</p><p>The JIRA ticket:&nbsp;<a href="https://issues.apache.org/jira/browse/CAMEL-24281" rel="noopener nofollow noreferrer">https://issues.apache.org/jira/browse/CAMEL-24281</a>&nbsp;refers to the various commits that resolved the issue, and has more details.</p><p>The fail-closed guard could not be backported. The jwtIssuer and jwtAudience options were themselves only introduced in 4.21.0 by CAMEL-23525, so on camel-4.18.x and camel-4.14.x there was nothing an operator could set to satisfy the requirement and the guard would have broken every JWT deployment on those branches with no remedy available.&nbsp;</p>

### References
* https://camel.apache.org/security/CVE-2026-66908.html


### Credits
* n0mi1k (finder)
* Andrea Cosentino (remediation developer)


## Camel-Google-Storage: the consumer appended the remote object name to the configured downloadFileName directory without constraining the result ## { #CVE-2026-66907 }

CVE-2026-66907 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66907) [\[CVE json\]](./CVE-2026-66907.cve.json) [\[OSV json\]](./CVE-2026-66907.osv.json)



_Last updated: 2026-08-24T14:07:53.814Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Relative path traversal vulnerability in Apache Camel Google Storage component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>The camel-google-storage consumer downloads Google Cloud Storage objects to the local filesystem when the downloadFileName option is set. That option is documented as a folder or a filename, and when its value contains no expression token the consumer builds the local destination by appending the object name to it: evaluateFileExpression sets the Exchange file-name header to the remote object name and evaluates downloadFileName + "/${file:name}". The ${file:name} token returns the file-name header verbatim, unlike ${file:onlyname}, which applies FileUtil.stripPath to it. The resulting string was passed directly to new File(result) and blob.downloadTo(file.toPath()) with no lexical normalization and no check that the destination stayed inside the configured directory. The object name is not route-controlled data: the consumer lists the bucket, iterates every returned blob and creates one exchange per object from blob.getBlobId().getName() verbatim, and the filter option that could restrict those names is not applied at all unless it has been explicitly set. Google Cloud Storage object names are opaque UTF-8 keys that the service stores and lists exactly as written, with no server-side canonicalization, and a forward slash is only a display convention for pseudo-directories, so a key containing parent-directory segments survives round-tripping intact. An object name containing such segments therefore resolved to a location outside the configured downloadFileName directory, letting anyone able to influence the names present in the consumed bucket cause Camel to create or overwrite a file at a location of their choosing, with the privileges of the Camel process. Depending on what the process can write to, overwriting a file outside the download directory can escalate beyond the loss of integrity of that file. The downloadFileName option is an ordinary consumer parameter and carries no security marker, so nothing signalled to users that its value was not being enforced as a containment boundary. The defect is consumer-only; the producer has no download-to-file sink. Camel's other file-download consumers - camel-file, camel-ftp, camel-smb, camel-mina-sftp, camel-azure-files and the Azure Storage download paths - already constrained their local downloads to the configured directory using a path-segment boundary check; camel-google-storage was the remaining object-store download sink not covered by that work.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, set the filter option to a regular expression that accepts only simple single-segment object names, so that any name carrying a path separator or a parent-directory segment is excluded before an exchange is created; note that no filtering whatsoever is applied when the option is left unset, and that the expression is matched against the whole object name. Alternatively, give downloadFileName an explicit expression that does not carry the remote path through, for example one built on ${file:onlyname} rather than the implicit ${file:name}, keeping in mind that a downloadFileName containing an expression is treated as route-author-controlled and is not covered by the containment check added in the fix. As defence in depth, treat the object names in any externally writable bucket as untrusted input and do not derive local filesystem paths from them.</p>

### References
* https://camel.apache.org/security/CVE-2026-66907.html


### Credits
* n0mi1k (finder)
* Andrea Cosentino (remediation developer)


## Camel-Azure-Storage-Blob: the downloadBlobToFile operation built the local download target from the remote blob name without constraining it to the configured fileDir ## { #CVE-2026-66906 }

CVE-2026-66906 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-66906) [\[CVE json\]](./CVE-2026-66906.cve.json) [\[OSV json\]](./CVE-2026-66906.osv.json)



_Last updated: 2026-08-24T14:07:23.634Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Relative path traversal vulnerability in Apache Camel Azure Storage Blob component.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>The camel-azure-storage-blob component can download an Azure Storage blob to the local filesystem through its downloadBlobToFile operation, writing into the directory named by the fileDir endpoint option, which is documented as usable from both the producer and the consumer. BlobOperations.downloadBlobToFile built the local target by joining fileDir with the remote blob name exactly as the Azure SDK reported it (new File(fileDir, client.getBlobName())) and passed the result straight to the SDK download call, with no lexical normalization and no check that the resolved location stayed inside fileDir. The blob name is not route-controlled data: the consumer enumerates the container in BlobConsumer.createBatchExchangesFromContainer, which lists blobs and creates one exchange per entry from BlobItem.getName() verbatim, applying no name filtering by default. A blob name containing parent-directory segments therefore resolved to a location outside the configured fileDir, letting anyone able to influence the names present in the consumed container cause Camel to create or overwrite a file at a location of their choosing, with the privileges of the Camel process. Depending on what the process can write to, overwriting a file outside the download directory can escalate beyond the loss of integrity of that file. Azure Storage blob containers use a flat namespace in which the blob name is an opaque key, so a name carrying such segments is stored and listed as given. The fileDir option is an ordinary common-group configuration parameter and carries no security marker, so nothing signalled to users that its value was not being enforced as a containment boundary. Camel's other file-download consumers - camel-file, camel-ftp, camel-smb, camel-mina-sftp and camel-azure-files - already constrained their local downloads to the configured directory using a path-segment boundary check; the camel-azure-storage-blob download path was not covered by that work.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, constrain the names the consumer will act on using the regex endpoint option, which is applied to each listed blob name as a full-string match, so that only simple single-segment names are accepted and any name carrying a path separator or a parent-directory segment is filtered out before an exchange is created; the prefix option can additionally narrow the listing server-side, noting that when both are set regex takes priority and prefix is ignored. Alternatively, avoid the downloadBlobToFile operation on untrusted containers and write the payload from the route under a file name the route itself controls, rather than one taken from the remote listing. As defence in depth, treat the blob names in any externally writable container as untrusted input and do not derive local filesystem paths from them.</p>

### References
* https://camel.apache.org/security/CVE-2026-66906.html


### Credits
* Hiep Nguyen (finder)
* n0mi1k (finder)
* Andrea Cosentino (remediation developer)


## Camel-Knative: CloudEvent extension fields received in structured content mode were mapped onto message headers without applying any header filter strategy ## { #CVE-2026-63621 }

CVE-2026-63621 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63621) [\[CVE json\]](./CVE-2026-63621.cve.json) [\[OSV json\]](./CVE-2026-63621.osv.json)



_Last updated: 2026-08-24T14:06:32.101Z_

### Affected

* Apache Camel from 3.15.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Apache Camel Knative component</p>The Knative consumer in camel-knative maps inbound CloudEvent attributes onto Camel message headers. In binary content mode the HTTP-header path filters Camel-internal headers through KnativeHttpHeaderFilterStrategy, but in structured content mode (Content-Type application/cloudevents+json) the CloudEvent extension fields are read directly from the JSON body and every extension key is copied into the Exchange headers without applying any HeaderFilterStrategy (CloudEventProcessors, spec versions 1.0, 1.0.1 and 1.0.2). As a result, an unauthenticated attacker can inject Camel-internal headers (e.g. CamelHttpUri, CamelHttpPath, CamelFileName) via a structured-mode CloudEvent request, matched case-insensitively against Camel's header map. When a route forwards messages from a Knative consumer to a header-driven component such as camel-http or camel-file, the injected headers override configured values, enabling server-side request forgery (SSRF), path traversal or message-dispatch redirection depending on the route. This is an incomplete fix of the inbound header filtering previously added for the binary content-mode path, and is the same pattern addressed in camel-cxf/camel-knative (CVE-2026-47323), camel-undertow (CVE-2025-30177), the broader incoming-header filter (CVE-2025-27636 and CVE-2025-29891), and the non-HTTP strategies (CVE-2026-40453).<br><p>This issue affects Apache Camel: from 3.15.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.21.0.</p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.18.x LTS releases stream, then they are suggested to upgrade to 4.18.4. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. The non-LTS releases 4.15.0 through 4.17.0 and 4.19.0 through 4.21.0 are affected but do not receive a maintenance fix; users on those versions should upgrade to 4.18.4 or 4.22.0.

### References
* https://camel.apache.org/security/CVE-2026-63621.html


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Azure-Storage-DataLake: the downloadToFile operation built the local download target from the remote path name without constraining it to the configured fileDir ## { #CVE-2026-60093 }

CVE-2026-60093 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-60093) [\[CVE json\]](./CVE-2026-60093.cve.json) [\[OSV json\]](./CVE-2026-60093.osv.json)



_Last updated: 2026-08-24T14:06:02.406Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Relative path traversal vulnerability in Apache Camel Azure-Storage Datalake component</p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>The camel-azure-storage-datalake component can download an Azure Data Lake Storage Gen2 file to the local filesystem through its downloadToFile operation, writing into the directory named by the fileDir endpoint option. DataLakeFileOperations.downloadToFile built the local target by joining fileDir with the remote path name exactly as the Azure SDK reported it (new File(fileDir, fileClientWrapper.getFileName())) and passed the result straight to the SDK download call, with no lexical normalization and no check that the resolved location stayed inside fileDir. The remote name is not route-controlled data: the consumer enumerates the filesystem in DataLakeConsumer.createBatchExchangesFromPath, which lists paths and creates one exchange per entry from PathItem.getName() verbatim, applying no name filtering by default. A path name containing parent-directory segments therefore resolved to a location outside the configured fileDir, letting anyone able to influence the names present in the consumed Data Lake filesystem cause Camel to create or overwrite a file at a location of their choosing, with the privileges of the Camel process. Depending on what the process can write to, overwriting a file outside the download directory can escalate beyond the loss of integrity of that file. The fileDir option is an ordinary common-group configuration parameter and carries no security marker, so nothing signalled to users that its value was not being enforced as a containment boundary. Camel's other file-download consumers - camel-file, camel-ftp, camel-smb, camel-mina-sftp and camel-azure-files - already constrained their local downloads to the configured directory using a path-segment boundary check; the camel-azure-storage-datalake download path was not covered by that work.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, constrain the names the consumer will act on using the regex endpoint option, which is applied to each listed path name as a full-string match, so that only simple single-segment names are accepted and any name carrying a path separator or a parent-directory segment is filtered out before an exchange is created. Alternatively, avoid the downloadToFile operation on untrusted filesystems and write the payload from the route under a file name the route itself controls, rather than one taken from the remote listing. As defence in depth, treat the object names in any externally writable Data Lake filesystem as untrusted input and do not derive local filesystem paths from them.</p>

### References
* https://camel.apache.org/security/CVE-2026-60093.html


### Credits
* Hiep Nguyen (finder)
* n0mi1k (finder)
* Andrea Cosentino (remediation developer)


## Camel-Mail: the MimeMultipart data format copied MIME headers onto the Camel message without a header filter strategy when unmarshalling with headersInline enabled ## { #CVE-2026-59230 }

CVE-2026-59230 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-59230) [\[CVE json\]](./CVE-2026-59230.cve.json) [\[OSV json\]](./CVE-2026-59230.osv.json)



_Last updated: 2026-08-24T16:09:32.233Z_

### Affected

* Apache Camel from 2.17.0 before 4.14.9
* Apache Camel from 4.15.0 before 4.18.4
* Apache Camel from 4.19.0 before 4.22.0


### Description

<p>Improper input validation vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 2.17.0 before 4.14.9, from 4.15.0 before 4.18.4, from 4.19.0 before 4.22.0.</p><p>The camel-mail component ships a MimeMultipart data format that can unmarshal a MIME multipart message. When it is configured with headersInline set to true, the unmarshal path copies the MIME headers of the incoming message onto the Camel message: it enumerates every header that is not one of the three standard ones it generates itself - Message-ID, MIME-Version and Content-Type - and calls setHeader for each, applying no HeaderFilterStrategy. The names of those MIME headers come from the message being unmarshalled, so a sender able to influence the message could place a header whose name falls in the Camel-internal namespace and have it set on the Exchange. Camel components read control headers from that namespace to override their configured behaviour - the camel-sql producer, for instance, takes the statement to execute from a Camel header when one is present - so an injected header could redirect what a downstream step in the route does with data the route author never intended it to take from the message. Which sinks are reachable, and what the consequences are, depends entirely on what the route does after the unmarshal step. The camel-mail consumer already applied a header filter strategy on its own inbound path, so this was the parallel inbound path into the same component that the earlier hardening did not cover. The affected copy is reached only when headersInline is enabled, which is not the default: with the default setting the MIME headers are surfaced as attachments rather than as message headers, and are not affected. The behaviour dates back to the introduction of the data format in 2.17.0 and was present on every release line until this fix.</p><p>Users are recommended to upgrade to version 4.22.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.9. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.4. For deployments that cannot upgrade immediately, leave headersInline at its default of false where the inline headers are not needed, since the copy is only reached when it is enabled. Where it must stay enabled, strip Camel-internal headers immediately after the unmarshal step, for example with removeHeaders(“Camel*”) placed before any processor or producer that reads control headers, and do not unmarshal MIME content from an untrusted sender into a route that dispatches on header values. As defence in depth, treat the header names of any MIME message arriving from outside the trust boundary as untrusted input.</p>

### References
* https://camel.apache.org/security/CVE-2026-59230.html


### Credits
* Atuin - Automated Vulnerability Discovery Engine, anciety of Tencent Xuanwu Lab (finder)
* Andrea Cosentino (remediation developer)


## An inbound Camel-namespace filter was added to Sns2HeaderFilterStrategy to align it with sibling components ## { #CVE-2026-56140 }

CVE-2026-56140 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-56140) [\[CVE json\]](./CVE-2026-56140.cve.json) [\[OSV json\]](./CVE-2026-56140.osv.json)



_Last updated: 2026-07-06T08:15:59.205Z_

### Affected

* Apache Camel AWS2 SNS from 4.0.0 before 4.14.8
* Apache Camel AWS2 SNS from 4.15.0 before 4.18.3
* Apache Camel AWS2 SNS from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel AWS SNS component.<br></p><p>The camel-aws2-sns component filters Camel headers through a component-specific HeaderFilterStrategy, Sns2HeaderFilterStrategy. Like the sibling Sqs2HeaderFilterStrategy, it originally configured only an outbound filter (setOutFilterPattern, which blocks Camel*, breadcrumbId and org.apache.camel.* headers from being written out) and did not configure an inbound filter rule. For the related camel-aws2-sqs component this inbound gap was exploitable, because the Sqs2Consumer maps inbound SQS message attributes into the Camel Exchange via HeaderFilterStrategy.applyFilterToExternalHeaders, allowing a message sender to inject Camel control headers (tracked as CVE-2026-46456). camel-aws2-sns, by contrast, is producer-only: Sns2Endpoint does not support consumers (createConsumer throws UnsupportedOperationException, 'You cannot receive messages from this endpoint'), so no externally-supplied message attributes are ever mapped inbound into a Camel Exchange through SNS, and the missing inbound filter rule on Sns2HeaderFilterStrategy was therefore not reachable by an attacker. As part of the same fix (CAMEL-23506), an inbound filter rule (setInFilterStartsWith for the Camel namespace) was added to Sns2HeaderFilterStrategy so that its configuration matches the corrected Sqs2HeaderFilterStrategy and the other sibling strategies. This is a defense-in-depth alignment with no known exploit path in camel-aws2-sns.<br></p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>This is a defense-in-depth hardening change with no known exploit path in camel-aws2-sns, which is producer-only, so no urgent action or workaround is required. Users who want the aligned behaviour can upgrade to version 4.21.0, or to 4.14.8 on the 4.14.x LTS releases stream, or to 4.18.3 on the 4.18.x releases stream, which contain the change. As a general best practice, operators should continue to apply least-privilege IAM permissions on their SNS topics.</p>

### References
* https://camel.apache.org/security/CVE-2026-56140.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## The muteException consumer option defaulted to false, so a processing error returned the full Java stack trace in the HTTP response body, disclosing sensitive internal information to unauthenticated clients ## { #CVE-2026-56139 }

CVE-2026-56139 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-56139) [\[CVE json\]](./CVE-2026-56139.cve.json) [\[OSV json\]](./CVE-2026-56139.osv.json)



_Last updated: 2026-07-06T08:15:07.275Z_

### Affected

* Apache Camel Undertow from 4.0.0 before 4.14.8
* Apache Camel Undertow from 4.15.0 before 4.18.3
* Apache Camel Undertow from 4.19.0 before 4.21.0


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Undertow Component.</p>The camel-undertow HTTP server consumer exposes a muteException option that controls what is returned to the client when a route processing error occurs. This option defaulted to false, whereas the other Camel HTTP server components (camel-http / camel-jetty / camel-servlet and camel-platform-http) default it to true. With muteException=false, when a request triggers an exception during route processing the consumer writes the full Throwable stack trace into the HTTP response body as text/plain instead of returning an empty body. Any unauthenticated client that can reach the endpoint and cause a processing error - for example by sending a malformed request body, an invalid parameter, or otherwise triggering a route-internal failure - therefore receives a complete Java stack trace. Such a stack trace can disclose sensitive internal information, including credentials embedded in exception messages, internal host names and IP addresses, filesystem paths, dependency and version details, database and class names, and the application's internal structure, which an attacker can use to plan further attacks. In addition, for Rest DSL consumers the muteException option was not honoured at all: the RestUndertowHttpBinding was created with a hard-coded false, so the stack trace was returned even when muteException=true had been configured.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, set muteException=true explicitly on the camel-undertow consumer (for example undertow:<a target="_blank" rel="nofollow" href="http://0.0.0.0:8080/api?muteException=true">http://0.0.0.0:8080/api?muteException=true</a>, or globally via the camel.component.undertow.mute-exception=true property), so that processing errors no longer return the stack trace to the client; note that on affected releases this workaround does not cover Rest DSL consumers, whose binding ignores the option until the fix is applied.</p>

### References
* https://camel.apache.org/security/CVE-2026-56139.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## The inbound consumer maps externally-supplied Iggy message user-headers into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers - enabling control over internal behaviour ## { #CVE-2026-55994 }

CVE-2026-55994 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55994) [\[CVE json\]](./CVE-2026-55994.cve.json) [\[OSV json\]](./CVE-2026-55994.osv.json)



_Last updated: 2026-07-06T08:13:58.182Z_

### Affected

* Apache Camel Iggy from 4.17.0 before 4.18.3
* Apache Camel Iggy from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Exposure of Sensitive Information to an Unauthorized Actor, Server-Side Request Forgery (SSRF) vulnerability in Apache Camel in Iggy component.</p>The camel-iggy consumer mapped the user-headers of inbound Iggy messages into the Camel Exchange header map without applying any HeaderFilterStrategy (IggyFetchRecords copied the message user-headers straight into the Exchange). Because nothing blocked the Camel header namespace, an actor able to publish to the consumed Iggy stream/topic could set Camel-internal control headers - including CamelHttpUri (Exchange.HTTP_URI) - simply by supplying them as message user-headers. In a route where the Iggy consumer feeds a downstream HTTP producer, the injected CamelHttpUri redirects the server-side HTTP request to an attacker-chosen destination (server-side request forgery - for example to an internal service or a cloud metadata endpoint). In addition, the HTTP producer resolves Camel property placeholders on the resulting (attacker-controlled) URI, so placeholders embedded in the injected value - such as an environment-variable reference, an application property, or a vault reference - are resolved to their real values and sent to the attacker, disclosing environment variables, application properties and vault secrets.<br><p>This issue affects Apache Camel: from 4.17.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix adds a dedicated IggyHeaderFilterStrategy (and a headerFilterStrategy endpoint option) that filters the Camel header namespace case-insensitively on inbound mapping, so externally-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from the inbound message before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), restrict who can publish to the consumed Iggy stream/topic, and avoid bridging an untrusted consumer directly into an HTTP producer whose target URI can be driven from message headers.</p>

### References
* https://camel.apache.org/security/CVE-2026-55994.html


### Credits
* Kamalpreet Singh (finder)
* Andrea Cosentino (remediation reviewer)


## The inbound consumer maps externally-supplied WebSocket query parameters into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers - enabling influencing internal behaviour ## { #CVE-2026-55993 }

CVE-2026-55993 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-55993) [\[CVE json\]](./CVE-2026-55993.cve.json) [\[OSV json\]](./CVE-2026-55993.osv.json)



_Last updated: 2026-07-06T08:13:23.425Z_

### Affected

* Apache Camel Atmosphere Websocket from 4.0.0 before 4.14.8
* Apache Camel Atmosphere Websocket from 4.15.0 before 4.18.3
* Apache Camel Atmosphere Websocket from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Exposure of Sensitive Information to an Unauthorized Actor, Server-Side Request Forgery (SSRF) vulnerability in Apache Camel in Atmosphere Websocket Component.</p>The camel-atmosphere-websocket consumer mapped inbound WebSocket query parameters into the Camel Exchange header map without applying any HeaderFilterStrategy (WebsocketConsumer.sendEventNotification() iterates the query-string map collected in WebsocketConsumer.service() and copies each entry into the Exchange). Because nothing blocked the Camel header namespace, a client connecting to the WebSocket endpoint could set Camel-internal control headers - including CamelHttpUri (Exchange.HTTP_URI) - simply by supplying them as query parameters. In a route where the WebSocket consumer feeds a downstream HTTP producer, the injected CamelHttpUri redirects the server-side HTTP request to an attacker-chosen destination (server-side request forgery - for example to an internal service or a cloud metadata endpoint). In addition, the HTTP producer resolves Camel property placeholders on the resulting (attacker-controlled) URI, so placeholders embedded in the injected value - such as an environment-variable reference, an application property, or a vault reference - are resolved to their real values and sent to the attacker, disclosing environment variables, application properties and vault secrets. When the WebSocket endpoint is exposed without authentication, this is reachable by an unauthenticated remote attacker.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix makes the consumer apply the HeaderFilterStrategy it already inherits from the HTTP/servlet stack, filtering the Camel header namespace case-insensitively on inbound mapping, so externally-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from the inbound message before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), require authentication on the WebSocket endpoint, and avoid bridging an untrusted consumer directly into an HTTP producer whose target URI can be driven from message headers.</p>

### References
* https://camel.apache.org/security/CVE-2026-55993.html


### Credits
* Kamalpreet Singh (finder)
* Andrea Cosentino (remediation developer)


## KeycloakSecurityPolicy verifies the bearer access token only inside its role and permission checks, so in the default configuration the token is never verified and any non-null bearer value is accepted ## { #CVE-2026-53913 }

CVE-2026-53913 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-53913) [\[CVE json\]](./CVE-2026-53913.cve.json) [\[OSV json\]](./CVE-2026-53913.osv.json)



_Last updated: 2026-07-06T08:12:31.281Z_

### Affected

* Apache Camel Keycloak from 4.15.0 before 4.18.3
* Apache Camel Keycloak from 4.19.0 before 4.21.0


### Description

<p>Improper Authentication, Missing Authentication for Critical Function, Not Failing Securely ('Failing Open') vulnerability in Apache Camel Keycloak Component.</p>The KeycloakSecurityPolicy of camel-keycloak guards a route by running KeycloakSecurityProcessor.beforeProcess(), which performs three checks in sequence: it rejects a request that carries no access token, then - only if requiredRoles is non-empty - validates the roles, and - only if requiredPermissions is non-empty - validates the permissions. The actual cryptographic verification of the bearer access token (signature, issuer and expiry for a local JWT, or active-state and issuer for token introspection) is performed exclusively inside those role and permission checks. KeycloakSecurityPolicy defaults requiredRoles and requiredPermissions to empty - which is the documented 'Basic Setup' - so on a route configured that way the role and permission checks are skipped and the access token is therefore never verified. The token-presence check still rejects a missing token, but an invalid token is accepted: any non-null value in the Authorization: Bearer header - including an arbitrary string or a forged, unsigned JWT - passes the policy and the request reaches the protected route, with no signature, issuer or expiry check and no request to Keycloak. The token is read from the inbound request header because allowTokenFromHeader defaults to true. Because the normal reason to place a route behind this policy is that the route performs server-side work, the bypass results in unauthenticated access to that work; where the protected route forwards to a code-execution-capable producer, it can result in unauthenticated remote code execution. This defect is independent of CVE-2026-23552: that issue concerned the issuer claim and was fixed by adding a check inside the verification routine, but here the verification routine is not reached at all in the default configuration, so the defect remains.<br><p>This issue affects Apache Camel: from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, configure a non-empty requiredRoles or requiredPermissions on every KeycloakSecurityPolicy so that the token-verification path is exercised, set allowTokenFromHeader to false where the token is not expected from the request header, or perform token verification at the framework layer ahead of the policy.</p>

### References
* https://camel.apache.org/security/CVE-2026-53913.html


### Credits
* Lidor Ben Shitrit from Novee Security (finder)
* Andrea Cosentino (remediation developer)


## Camel-Netty-HTTP: The muteException consumer option defaulted to false, so a processing error returned the full Java stack trace in the HTTP response body, disclosing sensitive internal information to unauthenticated clients ## { #CVE-2026-49365 }

CVE-2026-49365 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49365) [\[CVE json\]](./CVE-2026-49365.cve.json) [\[OSV json\]](./CVE-2026-49365.osv.json)



_Last updated: 2026-07-05T11:49:54.080Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Generation of Error Message Containing Sensitive Information vulnerability in Apache Camel Netty HTTP component.</p>The camel-netty-http HTTP server consumer exposes a muteException option that controls what is returned to the client when a route processing error occurs. This option defaulted to false because the backing field was an uninitialised primitive boolean (Java's default of false), whereas the other Camel HTTP server components (camel-http / camel-jetty / camel-servlet and camel-platform-http) default it to true. With muteException=false, when a request triggers an exception during route processing the consumer writes the full Throwable stack trace into the HTTP response body as text/plain (via DefaultNettyHttpBinding) instead of returning an empty body. Any unauthenticated client that can reach the endpoint and cause a processing error - for example by sending a malformed request body, an invalid parameter, or otherwise triggering a route-internal failure - therefore receives a complete Java stack trace. Such a stack trace can disclose sensitive internal information, including credentials embedded in exception messages, internal host names and IP addresses, filesystem paths, dependency and version details, database and class names, and the application's internal structure, which an attacker can use to plan further attacks.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, set muteException=true explicitly on the camel-netty-http consumer (for example netty-http:<a target="_blank" rel="nofollow" href="http://0.0.0.0:8080/api?muteException=true">http://0.0.0.0:8080/api?muteException=true</a>, or globally via the camel.component.netty-http.configuration.mute-exception=true property), so that processing errors no longer return the stack trace to the client.</p>

### References
* https://camel.apache.org/security/CVE-2026-49365.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Non-Camel-prefixed Exchange header constants bypass the HTTP header filter, allowing an HTTP client to influence internal behaviour ## { #CVE-2026-49099 }

CVE-2026-49099 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49099) [\[CVE json\]](./CVE-2026-49099.cve.json) [\[OSV json\]](./CVE-2026-49099.osv.json)



_Last updated: 2026-07-06T08:11:29.239Z_

### Affected

* Apache Camel Salesforce from 4.0.0 before 4.14.8
* Apache Camel Salesforce from 4.15.0 before 4.18.3
* Apache Camel Salesforce from 4.19.0 before 4.21.0


### Description

<p>Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection'), Authorization Bypass Through User-Controlled Key vulnerability in Apache Camel Salesforce Component.</p>The camel-salesforce producer resolves its operation parameters - the SOQL query, the SOSL search, the target SObject name and id, the Apex REST URL and method, and the Apex query parameters - from Exchange message headers, reading the header in preference to the value configured on the endpoint (AbstractSalesforceProcessor.getParameter() reads the header first and uses the endpoint configuration only as a fallback). The control-header constants in SalesforceEndpointConfig (for example SOBJECT_QUERY = sObjectQuery, SOBJECT_SEARCH = sObjectSearch, SOBJECT_NAME = sObjectName, SOBJECT_ID = sObjectId, APEX_URL = apexUrl, APEX_METHOD = apexMethod, and the apexQueryParam. prefix) used plain, non-Camel-prefixed values. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a salesforce: producer, any HTTP client could therefore set these headers and override what the route intended - supplying its own SOQL query or SOSL search to read data from any SObject the connected Salesforce user can access, overriding the target SObject name and id for CRUD operations, or redirecting an Apex REST call to a different endpoint and HTTP method (including destructive methods) with injected query parameters. All such operations run with the full permissions of the Salesforce connected (integration) user, which is typically broad. No credentials are required from the attacker when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that set Salesforce operation parameters via the raw header names must use the CamelSalesforce* names (for example CamelSalesforceSObjectQuery and CamelSalesforceApexUrl) instead of the old sObject* / apex* values; the endpoint-option spelling is unchanged. For deployments that cannot upgrade immediately, strip the Salesforce control headers from any untrusted ingress before the salesforce: producer (for example removeHeaders('sObject*') and removeHeaders('apex*') at the start of the route), and set the query, SObject and Apex parameters from a trusted source.</p>

### References
* https://camel.apache.org/security/CVE-2026-49099.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Camel-Kafka: The kafka.OVERRIDE_TOPIC (and other kafka.*) Exchange header constants used non-Camel-prefixed names that bypass the upstream HTTP header filter, allowing an HTTP client to redirect Kafka messages to an arbitrary topic ## { #CVE-2026-49098 }

CVE-2026-49098 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49098) [\[CVE json\]](./CVE-2026-49098.cve.json) [\[OSV json\]](./CVE-2026-49098.osv.json)



_Last updated: 2026-07-05T11:51:10.500Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Apache Camel Kafka Component.</p>The camel-kafka producer can override its configured target topic at runtime from the kafka.OVERRIDE_TOPIC Exchange header: KafkaProducer.evaluateTopic() returns the header value in preference to the topic configured on the endpoint. The control-header constants in KafkaConstants (for example OVERRIDE_TOPIC = kafka.OVERRIDE_TOPIC, OVERRIDE_TIMESTAMP = kafka.OVERRIDE_TIMESTAMP, PARTITION_KEY = kafka.PARTITION_KEY) used plain, non-Camel-prefixed values. camel-kafka's own KafkaHeaderFilterStrategy does filter the kafka.* namespace, but only on the Kafka-to-Exchange serialization boundary (reading Kafka record headers into the Exchange, and writing Exchange headers into a Kafka record); it does not apply to headers that arrive from an upstream consumer in a multi-component route. The upstream HTTP consumer uses HttpHeaderFilterStrategy, which blocks only the Camel / camel namespace, so a kafka.* header passes through unfiltered. As a result, in a route that bridges an HTTP consumer (for example platform-http) into a kafka: producer, any HTTP client could set the kafka.OVERRIDE_TOPIC header and cause the message to be published to an arbitrary Kafka topic instead of the configured one - redirecting it to a sensitive internal topic, or injecting attacker-crafted messages into a topic consumed by a critical downstream service. The related kafka.OVERRIDE_TIMESTAMP and kafka.PARTITION_KEY headers could likewise be injected to backdate messages or target specific partitions. No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that set or read Kafka headers via the raw header names must use the CamelKafka* names (for example CamelKafkaOverrideTopic and CamelKafkaTopic) instead of the old kafka.* values. For deployments that cannot upgrade immediately, strip the kafka.* headers from any untrusted ingress before the kafka: producer (for example removeHeaders('kafka.*') at the start of the route), and set the target topic from a trusted source.</p>

### References
* https://camel.apache.org/security/CVE-2026-49098.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Camel-IRC: The irc.sendTo (and other irc.*) Exchange header constants used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to redirect outgoing IRC messages to arbitrary channels or users ## { #CVE-2026-49097 }

CVE-2026-49097 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49097) [\[CVE json\]](./CVE-2026-49097.cve.json) [\[OSV json\]](./CVE-2026-49097.osv.json)



_Last updated: 2026-07-05T11:51:47.659Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Apache Camel IRC component.</p>The camel-irc producer chooses the destination of an outgoing IRC message from the irc.sendTo Exchange header (the constant IrcConstants.IRC_SEND_TO, value irc.sendTo); when that header is present it overrides the channel list configured on the endpoint, and the message is sent only to the specified destination. This and the component's other control headers (irc.target, irc.messageType, irc.user.*, irc.num, irc.value) used plain, non-Camel-prefixed values. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into an irc: producer, any HTTP client could therefore set the irc.sendTo header and redirect a message that the route intended for a configured channel to an arbitrary IRC channel or user - exfiltrating the message content to an attacker-chosen nickname, leaking it into a public channel, or delivering messages that appear to come from the bot. No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that set IRC headers via the raw header names must use the CamelIrc* names (for example CamelIrcSendTo) instead of the old irc.* values. For deployments that cannot upgrade immediately, strip the irc.* headers from any untrusted ingress before the irc: producer (for example removeHeaders('irc.*') at the start of the route), and set the IRC destination from a trusted source.</p>

### References
* https://camel.apache.org/security/CVE-2026-49097.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Pub/Sub consumer copied the inbound CloudEvent's pub/sub-name and topic into producer-direction routing headers, allowing an actor who can publish to the subscribed topic to influence internal behaviour ## { #CVE-2026-49086 }

CVE-2026-49086 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49086) [\[CVE json\]](./CVE-2026-49086.cve.json) [\[OSV json\]](./CVE-2026-49086.osv.json)



_Last updated: 2026-07-06T08:10:05.908Z_

### Affected

* Apache Camel Dapr from 4.12.0 before 4.14.8
* Apache Camel Dapr from 4.15.0 before 4.18.3
* Apache Camel Dapr from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Unintended Proxy or Intermediary ('Confused Deputy') vulnerability in Apache Camel DAPR component.</p>The camel-dapr Dapr Pub/Sub consumer (DaprPubSubConsumer) copied two fields from each inbound CloudEvent - its Pub/Sub component name and its topic - into the CamelDaprPubSubName and CamelDaprTopic Exchange headers. These two headers are producer-direction routing headers: when the route republishes through a Dapr producer, DaprConfigurationOptionsProxy reads them back and prefers them over the destination configured on the endpoint. As a result, in a route that consumes from one Dapr Pub/Sub topic and republishes to another (for example from('dapr-pubsub:p:t').to('dapr-pubsub:p:other')), an actor able to publish a message to the subscribed topic could set the CloudEvent's pub/sub-name and topic to values of their choosing and cause the re-published message to be delivered to an arbitrary Dapr Pub/Sub component and topic instead of the configured destination - redirecting or exfiltrating the message and bypassing the route's intended routing and any topic-level access controls in the underlying broker. Exploitation requires the ability to publish to the topic the route subscribes to; no other authentication or user interaction is needed.<br><p>This issue affects Apache Camel: from 4.12.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, remove the CamelDaprPubSubName and CamelDaprTopic headers from the Exchange between the Dapr consumer and any Dapr producer in the route (for example removeHeaders('CamelDaprPubSubName', 'CamelDaprTopic')), and restrict who can publish to the subscribed Dapr Pub/Sub topic so that only trusted producers can send to it.</p>

### References
* https://camel.apache.org/security/CVE-2026-49086.html


### Credits
* Leon Zlobecki (finder)
* Andrea Cosentino (remediation developer)


## langchain4j-tools: filter tool argument headers against declared parameters ## { #CVE-2026-49042 }

CVE-2026-49042 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-49042) [\[CVE json\]](./CVE-2026-49042.cve.json) [\[OSV json\]](./CVE-2026-49042.osv.json)



_Last updated: 2026-07-06T09:25:44.186Z_

### Affected

* Apache Camel from 4.8.0 through 4.18.2
* Apache Camel from 4.19.0 through 4.20.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 4.8.0 through 4.18.2, from 4.19.0 through 4.20.0.</p><p>Users are recommended to upgrade to version 4.18.3, 4.21.0, which fixes the issue.</p><br>

### References
* https://camel.apache.org/security/CVE-2026-49042.html


### Credits
* Yu Bao - yubao@paypal.com, who works for paypal.com. (reporter)


## A set of non-Camel-prefixed Exchange header constants bypass the HTTP header filter, allowing an HTTP client to drive arbitrary JIRA issue operations using the endpoint's configured credentials ## { #CVE-2026-48206 }

CVE-2026-48206 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48206) [\[CVE json\]](./CVE-2026-48206.cve.json) [\[OSV json\]](./CVE-2026-48206.osv.json)



_Last updated: 2026-07-06T08:09:07.730Z_

### Affected

* Apache Camel JIRA from 4.0.0 before 4.14.8
* Apache Camel JIRA from 4.15.0 before 4.18.3
* Apache Camel JIRA from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Authorization Bypass Through User-Controlled Key vulnerability in Apache Camel JIRA component.</p>The camel-jira producers read their operation parameters - the issue key, project key, transition id, summary, type, assignee, components, watchers, link type, work-log minutes and others - from Exchange message headers. The header constants defined in JiraConstants (for example ISSUE_KEY = IssueKey, ISSUE_PROJECT_KEY = ProjectKey, ISSUE_TRANSITION_ID = IssueTransitionId, LINK_TYPE = linkType) used plain, non-Camel-prefixed values. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a jira: producer, any HTTP client could therefore supply these headers and override the values the route intended, driving JIRA operations against the configured JIRA instance with the endpoint's configured service-account credentials - for example deleting or transitioning an arbitrary issue (via IssueKey / IssueTransitionId), creating an issue in a different project (via ProjectKey), modifying issue fields, adding or removing watchers, or logging work. The operations are bounded by what the configured service account is permitted to do. No credentials are required from the attacker when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that drive JIRA operations via the raw header names must use the CamelJira* names (for example CamelJiraIssueKey) instead of the old values. For deployments that cannot upgrade immediately, strip the camel-jira control headers from any untrusted ingress before the jira: producer (for example removing the IssueKey, ProjectKey, IssueTransitionId and related headers at the start of the route), and set the required JIRA operation parameters from a trusted source.</p>

### References
* https://camel.apache.org/security/CVE-2026-48206.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## The dns.* and term Exchange header constants used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to influence internal behaviour ## { #CVE-2026-48205 }

CVE-2026-48205 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48205) [\[CVE json\]](./CVE-2026-48205.cve.json) [\[OSV json\]](./CVE-2026-48205.osv.json)



_Last updated: 2026-07-06T08:08:18.509Z_

### Affected

* Apache Camel DNS from 4.0.0 before 4.14.8
* Apache Camel DNS from 4.15.0 before 4.18.3
* Apache Camel DNS from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Server-Side Request Forgery (SSRF) vulnerability in Apache Camel DNS component.</p>The camel-dns producers read DNS operation parameters - the resolver to query, the name or domain to look up, the record type and class, and the search term - from Exchange message headers whose constant values (DnsConstants.DNS_SERVER, DNS_NAME, DNS_DOMAIN, DNS_TYPE, DNS_CLASS, TERM) were the plain strings dns.server, dns.name, dns.domain, dns.type, dns.class and term. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a dns: producer, any HTTP client could therefore set the dns.server header to make the dig producer build a SimpleResolver pointing at an attacker-controlled DNS server - a server-side request forgery via DNS, through which the attacker observes the queried name and can return poisoned responses - and set the dns.name / dns.domain headers to resolve arbitrary internal hostnames, disclosing whether they exist (internal network reconnaissance). No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that drive DNS operations via the raw header names must use CamelDnsServer / CamelDnsName / CamelDnsDomain / CamelDnsType / CamelDnsClass / CamelDnsTerm instead of the dns.* / term names. For deployments that cannot upgrade immediately, strip the dns.* and term headers from any untrusted ingress before the dns: producer, and set the DNS server and lookup parameters from a trusted source in the route.</p>

### References
* https://camel.apache.org/security/CVE-2026-48205.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Camel-MongoDB-GridFS: The gridfs.* control headers used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to switch the GridFS operation - including destructive file deletion - in the default configuration ## { #CVE-2026-48204 }

CVE-2026-48204 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48204) [\[CVE json\]](./CVE-2026-48204.cve.json) [\[OSV json\]](./CVE-2026-48204.osv.json)



_Last updated: 2026-07-05T11:54:33.844Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Improper Access Control vulnerability in Apache Camel in Camel Mongodb Gridfs component.</p>The camel-mongodb-gridfs producer selects the GridFS operation to perform from the gridfs.operation Exchange header when the endpoint's operation parameter is not set - which is the default. The control-header constants (GridFsConstants.GRIDFS_OPERATION, GRIDFS_OBJECT_ID, GRIDFS_METADATA, GRIDFS_CHUNKSIZE, GRIDFS_FILE_ID_PRODUCED) were the plain strings gridfs.operation, gridfs.objectid, gridfs.metadata, gridfs.chunksize and gridfs.fileid. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a mongodb-gridfs: producer with no explicit operation, any HTTP client could therefore set the gridfs.operation header to override the route's intended operation - switching, for example, a file upload to remove (deleting a file identified by the attacker-supplied gridfs.objectid), listAll (enumerating every file in the bucket) or findOne (reading a file) - and supply a gridfs.metadata value that is parsed as a MongoDB document, enabling NoSQL operator injection. No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that drive GridFS operations or metadata via the raw header names must use CamelGridFsOperation / CamelGridFsObjectId / CamelGridFsMetadata / CamelGridFsChunkSize / CamelGridFsFileId instead of the gridfs.* names. For deployments that cannot upgrade immediately, set an explicit operation on the mongodb-gridfs: endpoint so the operation is not taken from a header, and strip the gridfs.* headers from any untrusted ingress before the producer.</p>

### References
* https://camel.apache.org/security/CVE-2026-48204.html


### Credits
* Yu Bao from PayPal (finder)
* Andrea Cosentino (remediation developer)


## Camel-Solr: The SolrParam. and SolrField. Exchange header prefixes used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to inject Solr query parameters (server-side request forgery) and document fields ## { #CVE-2026-48203 }

CVE-2026-48203 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-48203) [\[CVE json\]](./CVE-2026-48203.cve.json) [\[OSV json\]](./CVE-2026-48203.osv.json)



_Last updated: 2026-07-05T11:55:11.904Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection'), Improper Input Validation, Server-Side Request Forgery (SSRF) vulnerability in Apache Camel Solr component.</p>The camel-solr producer copies Exchange message headers whose names begin with the SolrParam. prefix into the parameters of the Solr request, and headers whose names begin with the SolrField. prefix into the fields of the indexed Solr document. The prefix constants (SolrConstants.HEADER_PARAM_PREFIX / HEADER_FIELD_PREFIX) were the plain strings SolrParam. / SolrField.. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a solr: producer, any HTTP client could therefore set SolrParam.* headers to inject arbitrary Solr request parameters - including shards or stream.url, which cause the Solr server to issue server-side requests to an attacker-chosen URL (server-side request forgery, for example to an internal service or a cloud metadata endpoint), or qt to reach administrative request handlers - and set SolrField.* headers to inject arbitrary fields into indexed documents. No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that set Solr parameters or fields via the raw header prefixes must use CamelSolrParam. / CamelSolrField. instead of SolrParam. / SolrField.. For deployments that cannot upgrade immediately, strip the SolrParam.* and SolrField.* headers from any untrusted ingress before the solr: producer, and set the required Solr parameters and fields from a trusted source in the route.</p>

### References
* http://camel.apache.org/security/CVE-2026-48203.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino (remediation developer)


## Camel-CXF Message Header Injection via Missing Inbound Filtering ## { #CVE-2026-47323 }

CVE-2026-47323 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-47323) [\[CVE json\]](./CVE-2026-47323.cve.json) [\[OSV json\]](./CVE-2026-47323.osv.json)



_Last updated: 2026-05-19T12:25:47.873Z_

### Affected

* Apache Camel from 3.18.0 before 4.14.6
* Apache Camel from 4.15.0 before 4.18.2


### Description

<p><span style="background-color: rgb(255, 255, 255);">Camel-CXF and Camel-Knative Message Header Injection via Missing Inbound Filtering</span></p><p><span style="background-color: rgb(255, 255, 255);">The CXF and Knative HeaderFilterStrategy implementations (CxfRsHeaderFilterStrategy in camel-cxf-rest, CxfHeaderFilterStrategy in camel-cxf-transport, and KnativeHttpHeaderFilterStrategy in camel-knative-http) only filter outbound Camel-internal headers via setOutFilterStartsWith, while not configuring inbound filtering via setInFilterStartsWith. As a result, an unauthenticated attacker can inject Camel-internal headers (e.g. CamelExecCommandExecutable, CamelFileName) via HTTP requests to CXF-RS or CXF-SOAP endpoints. When a route forwards messages from these endpoints to header-driven components such as camel-exec or camel-file, the injected headers override configured values, enabling remote code execution or arbitrary file writes. This is the same pattern that was previously addressed in camel-undertow (CVE-2025-30177), the broader incoming-header filter (CVE-2025-27636 and CVE-2025-29891), and non-HTTP strategies (CVE-2026-40453).<br></span></p><p>This issue affects Apache Camel: from 3.18.0 before 4.14.6, from 4.15.0 before 4.18.2.</p><p><span style="background-color: rgb(255, 255, 255);">Users are recommended to upgrade to version 4.19.0, which fixes the issue. If users are on the 4.18.x LTS releases stream, then they are suggested to upgrade to 4.18.2. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.6.</span></p>

### References
* https://camel.apache.org/security/CVE-2026-47323.html


### Credits
* Quac Tran (finder)


## The inbound consumer maps externally-supplied WebSocket query and path parameters into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers ## { #CVE-2026-46726 }

CVE-2026-46726 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46726) [\[CVE json\]](./CVE-2026-46726.cve.json) [\[OSV json\]](./CVE-2026-46726.osv.json)



_Last updated: 2026-07-06T08:05:38.812Z_

### Affected

* Apache Camel Vertx Websocket from 4.0.0 before 4.14.8
* Apache Camel Vertx Websocket from 4.15.0 before 4.18.3
* Apache Camel Vertx Websocket from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Exposure of Sensitive Information to an Unauthorized Actor, Server-Side Request Forgery (SSRF) vulnerability in Apache Camel in Vertx Websocket component.</p>The camel-vertx-websocket consumer mapped inbound WebSocket query and path parameters into the Camel Exchange header map without applying any HeaderFilterStrategy (VertxWebsocketConsumer.populateExchangeHeaders()). Because nothing blocked the Camel header namespace, a client connecting to the WebSocket endpoint could set Camel-internal control headers - including CamelHttpUri (Exchange.HTTP_URI) - simply by supplying them as query parameters. In a route where the WebSocket consumer feeds a downstream HTTP producer, the injected CamelHttpUri redirects the server-side HTTP request to an attacker-chosen destination (server-side request forgery - for example to an internal service or a cloud metadata endpoint). In addition, the HTTP producer resolves Camel property placeholders on the resulting (attacker-controlled) URI, so placeholders embedded in the injected value - such as an environment-variable reference, an application property, or a vault reference - are resolved to their real values and sent to the attacker, disclosing environment variables, application properties and vault secrets. When the WebSocket endpoint is exposed without authentication, this is reachable by an unauthenticated remote attacker.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix makes the affected consumers apply a HeaderFilterStrategy that filters the Camel header namespace case-insensitively on inbound mapping, so externally-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from the inbound message before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), require authentication on the WebSocket endpoint, and avoid bridging an untrusted consumer directly into an HTTP producer whose target URI can be driven from message headers.</p>

### References
* https://camel.apache.org/security/CVE-2026-46726.html


### Credits
* Kamalpreet Singh (finder)
* Andrea Cosentino (remediation developer)


## Camel-CXF: The SOAP operation-selection headers used non-Camel-prefixed names (operationName, operationNamespace) that bypass the HTTP header filter, allowing an HTTP client to redirect the invoked SOAP operation ## { #CVE-2026-46592 }

CVE-2026-46592 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46592) [\[CVE json\]](./CVE-2026-46592.cve.json) [\[OSV json\]](./CVE-2026-46592.osv.json)



_Last updated: 2026-07-05T11:56:44.036Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Unintended Proxy or Intermediary ('Confused Deputy') vulnerability in Apache Camel CXF SOAP component.</p>The camel-cxf producer selects which SOAP operation to invoke on the backend service from the operationName (and operationNamespace) Exchange header, whose constant values (CxfConstants.OPERATION_NAME / OPERATION_NAMESPACE) were the plain strings operationName / operationNamespace. Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that bridges an HTTP consumer (for example platform-http) into a cxf: producer, any HTTP client could therefore set the operationName header and have CxfProducer resolve and invoke a different WSDL operation than the route intended - for example replacing a read operation with a destructive one - against the backend SOAP service (a confused-deputy redirection). The constant is defined in the shared camel-cxf-common module, so the same non-prefixed names also applied to camel-cxfrs. No credentials are required when the bridging consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, the operation-selection headers are named CamelCxfOperationName / CamelCxfOperationNamespace and are filtered at transport boundaries; see the 4.21 upgrade guide for the cross-transport carrier-header pattern. For deployments that cannot upgrade immediately, do not select the CXF operation from untrusted input: strip the operationName and operationNamespace headers from any untrusted ingress before the cxf: producer and set the operation from a trusted source in the route.<br></p>

### References
* https://camel.apache.org/security/CVE-2026-46592.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino (remediation developer)


## Camel-Neo4j: JSON property names from the CamelNeo4jMatchProperties header are interpolated into the Cypher WHERE clause without validation, allowing Cypher injection (incomplete remediation of CVE-2025-66169) ## { #CVE-2026-46591 }

CVE-2026-46591 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46591) [\[CVE json\]](./CVE-2026-46591.cve.json) [\[OSV json\]](./CVE-2026-46591.osv.json)



_Last updated: 2026-07-05T11:57:19.664Z_

### Affected

* Apache Camel from 4.10.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Neutralization of Special Elements in Data Query Logic vulnerability in Apache Camel Neo4J component.</p>The camel-neo4j producer builds the Cypher WHERE clause for its match/retrieve and delete operations from the CamelNeo4jMatchProperties map. CVE-2025-66169 addressed Cypher injection through the property values by binding them as query parameters ($paramN), but the property names (the JSON keys of that map) were still concatenated into the query string verbatim in Neo4jProducer.retrieveNodes() and deleteNode(). A property name containing Cypher syntax therefore alters the structure of the executed query. Where a route maps untrusted input into the CamelNeo4jMatchProperties map - for example by passing a request body as the match map, or from a consumer that does not filter inbound Camel* headers - an attacker who controls the JSON key names can inject arbitrary Cypher and read, modify or delete any node or relationship in the Neo4j database. The CamelNeo4jMatchProperties header is itself Camel-prefixed and is filtered by the HTTP header-filter strategy, so a plain HTTP client cannot set it directly; the issue is reachable through routes that deliberately or inadvertently carry untrusted data into that header.<br><p>This issue affects Apache Camel: from 4.10.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, do not populate the CamelNeo4jMatchProperties map from untrusted input: validate or allow-list the property names (for example against ^[A-Za-z_][A-Za-z0-9_]*$) before the Neo4j producer, and ensure that any consumer feeding such a route filters inbound Camel* / camel* headers so the match header cannot be supplied by an external sender.</p>

### References
* https://camel.apache.org/security/CVE-2026-46591.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino (remediation developer)


## Camel-PQC: The HashiCorp Vault and AWS Secrets Manager key-lifecycle managers deserialize persisted key metadata with java.io.ObjectInputStream and no ObjectInputFilter (incomplete remediation of CVE-2026-40048) ## { #CVE-2026-46590 }

CVE-2026-46590 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46590) [\[CVE json\]](./CVE-2026-46590.cve.json) [\[OSV json\]](./CVE-2026-46590.osv.json)



_Last updated: 2026-07-05T11:58:05.374Z_

### Affected

* Apache Camel from 4.18.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel PQC component.</p>The camel-pqc component persists post-quantum key metadata (KeyMetadata) through pluggable KeyLifecycleManager implementations. HashicorpVaultKeyLifecycleManager and AwsSecretsManagerKeyLifecycleManager read that metadata back from the configured secret backend by deserializing a Base64-wrapped value with a raw java.io.ObjectInputStream.readObject() and no ObjectInputFilter or class allow-list; the cast to KeyMetadata happens only after readObject() returns, so any readObject() side effects in a crafted object run before the type check. The same unfiltered legacy-migration read also remained in FileBasedKeyLifecycleManager (for the stored KeyPair and KeyMetadata). A principal who can write to the operator-controlled backend that holds these values - the HashiCorp Vault KV path, or the AWS Secrets Manager secret (requiring a Vault token or secretsmanager:PutSecretValue) - could store a crafted serialized object that is deserialized during normal key-lifecycle operations, potentially leading to code execution in the context of the application that manages the keys. This is an incomplete-remediation follow-on to CVE-2026-40048 (CAMEL-23200), which changed FileBasedKeyLifecycleManager to store metadata as JSON / PKCS#8 / X.509 but did not add an ObjectInputFilter, did not cover the Vault and AWS sibling managers, and left FileBasedKeyLifecycleManager's own legacy-migration deserialization unfiltered.<br><p>This issue affects Apache Camel: from 4.18.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.18.x LTS releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, restrict write access to the key backend so that only the application's own identity can write the camel-pqc secrets (least-privilege HashiCorp Vault policies and secretsmanager:PutSecretValue IAM), and keep the PQC key material in a backend separate from any data that less-trusted principals can write.</p>

### References
* https://camel.apache.org/security/CVE-2026-46590.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino (remediation developer)


## CouchDB: Non-Camel-prefixed Exchange headers bypass HeaderFilterStrategy allowing operation override from untrusted input ## { #CVE-2026-46588 }

CVE-2026-46588 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46588) [\[CVE json\]](./CVE-2026-46588.cve.json) [\[OSV json\]](./CVE-2026-46588.osv.json)



_Last updated: 2026-07-06T09:25:34.812Z_

### Affected

* Apache Camel through 4.14.7
* Apache Camel from 4.15.0 through 4.18.2
* Apache Camel from 4.19.0 through 4.20.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: through 4.14.7, from 4.15.0 through 4.18.2, from 4.19.0 through 4.20.0.</p><p>Users are recommended to upgrade to version 4.14.8, 4.18.3, 4.21.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-46588.html


### Credits
* Yu Bao - yubao@paypal.com, who works for paypal.com. (reporter)


## Couchbase: Non-Camel-prefixed Exchange headers bypass HeaderFilterStrategy allowing operation override from untrusted input ## { #CVE-2026-46587 }

CVE-2026-46587 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46587) [\[CVE json\]](./CVE-2026-46587.cve.json) [\[OSV json\]](./CVE-2026-46587.osv.json)



_Last updated: 2026-07-06T09:25:19.132Z_

### Affected

* Apache Camel through 4.14.7
* Apache Camel from 4.15.0 through 4.18.2
* Apache Camel from 4.19.0 through 4.20.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: through 4.14.7, from 4.15.0 through 4.18.2, from 4.19.0 through 4.20.0.</p><p>Users are recommended to upgrade to version 4.14.8, 4.18.3, 4.21.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-46587.html


### Credits
* Yu Bao - yubao@paypal.com, who works for paypal.com. (reporter)


## The query control headers used non-Camel-prefixed names (QUERY, RETURN_LUCENE_DOCS) that bypass the HTTP header filter, allowing an HTTP client to inject the full-text search query ## { #CVE-2026-46585 }

CVE-2026-46585 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46585) [\[CVE json\]](./CVE-2026-46585.cve.json) [\[OSV json\]](./CVE-2026-46585.osv.json)



_Last updated: 2026-07-06T08:03:14.855Z_

### Affected

* Apache Camel Lucene from 4.0.0 before 4.14.8
* Apache Camel Lucene from 4.15.0 before 4.18.3
* Apache Camel Lucene from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Authorization Bypass Through User-Controlled Key vulnerability in Apache Camel Lucene Component.</p>The camel-lucene producer reads the search phrase from an Exchange header (LuceneConstants.HEADER_QUERY) whose value was the plain string QUERY (and RETURN_LUCENE_DOCS for HEADER_RETURN_LUCENE_DOCS). Because these names do not start with the Camel / camel prefix, HttpHeaderFilterStrategy - which blocks only the Camel header namespace on the HTTP boundary - let them pass from an inbound HTTP request straight into the Exchange. In a route that exposes a Lucene query operation behind an HTTP consumer (for example platform-http), any HTTP client could therefore set the QUERY header and have its value executed against the full-text index, overriding the query the route intended to run. Depending on what is indexed, this allows reading documents the request should not have access to (for example a match-all query returns the entire index, or the route's intended per-user filter can be replaced), and expensive regular-expression queries can consume significant CPU. No credentials are required when the HTTP consumer is unauthenticated.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, routes that set the query via the raw header name must use CamelLuceneQuery (and CamelLuceneReturnLuceneDocs) instead of QUERY / RETURN_LUCENE_DOCS. For deployments that cannot upgrade immediately, strip the attacker-controllable headers before the Lucene producer and set the query from a trusted source (for example removeHeader('QUERY') and removeHeader('RETURN_LUCENE_DOCS'), then setHeader('QUERY', constant(...)) at the start of the route).</p>

### References
* https://camel.apache.org/security/CVE-2026-46585.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino (remediation developer)


## The mail producer applied attacker-supplied message headers as JavaMail session properties, allowing an attacker to influence SMTP parameters ## { #CVE-2026-46584 }

CVE-2026-46584 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46584) [\[CVE json\]](./CVE-2026-46584.cve.json) [\[OSV json\]](./CVE-2026-46584.osv.json)



_Last updated: 2026-07-06T08:02:36.402Z_

### Affected

* Apache Camel Mail from 4.0.0 before 4.14.8
* Apache Camel Mail from 4.15.0 before 4.18.3
* Apache Camel Mail from 4.19.0 before r


### Description

<p>Improper Input Validation, Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel Mail Component.</p>The camel-mail producer (MailProducer.getSender) scanned the outgoing Exchange for message headers in the mail.smtp. / mail.smtps. namespace and, when any were present, built a per-message JavaMail sender with those values applied as JavaMail session properties, overriding the endpoint configuration. This namespace is Camel-internal - only MailProducer interprets it - and was not blocked by any HeaderFilterStrategy, so the values could originate from any inbound protocol (for example platform-http query parameters or request headers, or JMS / Kafka messages from untrusted producers) that feeds a route ending in an smtp / smtps producer without an intervening removeHeaders. The maximal impact is version-dependent: on releases before 4.19.0, setting mail.smtp.host redirects the SMTP connection to a server under the attacker's control, and because the producer then authenticates with the endpoint's configured username and password those credentials are transmitted to the attacker; on 4.19.0 and later the producer connects to the endpoint's configured host explicitly, so the reachable impact is limited to weakening transport security (for example mail.smtp.ssl.trust, mail.smtp.starttls.enable or mail.smtp.socks.host) and interception of the outgoing message rather than host redirect. Exploitation requires a route that channels untrusted input into the mail producer without stripping the namespace.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, the per-message override is disabled by default; enable it only on trusted endpoints with useJavaMailSessionPropertiesFromHeaders=true. For deployments that cannot upgrade immediately, strip the namespace before the mail producer with removeHeaders('mail.smtp.*') and removeHeaders('mail.smtps.*') between any untrusted ingress and the smtp / smtps producer. Even with the opt-in enabled, route authors should still strip the namespace on any path that carries untrusted input.</p>

### References
* https://camel.apache.org/security/CVE-2026-46584.html


### Credits
* Yu Bao from PayPal (finder)


## Camel-NATS: Inbound NATS message headers are mapped into the Exchange without a configured HeaderFilterStrategy, allowing a client that can publish to the subject to inject Camel control headers ## { #CVE-2026-46457 }

CVE-2026-46457 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46457) [\[CVE json\]](./CVE-2026-46457.cve.json) [\[OSV json\]](./CVE-2026-46457.osv.json)



_Last updated: 2026-07-05T12:00:52.558Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel NATS component.</p>The camel-nats component maps inbound NATS message headers into the Camel Exchange but defaulted its headerFilterStrategy to a bare new DefaultHeaderFilterStrategy() with no inbound rules configured (NatsConfiguration). With no inFilter, inFilterPattern or inFilterStartsWith set, DefaultHeaderFilterStrategy.applyFilterToExternalHeaders returns not filtered for every header name, so NatsConsumer copies every NATS message header - including Camel-internal control headers such as CamelHttpUri, CamelFileName or CamelSqlQuery - unmodified onto the Camel message. A client able to publish to the consumed NATS subject can therefore inject arbitrary Camel control headers that influence the behaviour of downstream producers in the route (for example redirecting an HTTP producer, changing a file name, or overriding a query); the injected headers also persist across internal direct, seda and vm hops. The concrete downstream impact depends on which producers the route uses. NATS message headers require NATS 2.2 or later, and the issue is reachable without credentials when the NATS server is configured without authentication (the NATS server default).<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix makes camel-nats default to a dedicated NatsHeaderFilterStrategy that filters the Camel header namespace case-insensitively on inbound mapping, so client-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from inbound NATS messages before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), and enable authentication on the NATS server so that only trusted clients can publish to the consumed subject.</p>

### References
* https://camel.apache.org/security/CVE-2026-46457.html


### Credits
* Yu Bao from PayPal (finder)


## Camel-AWS2-SQS: Inbound message attributes are mapped into the Exchange without an inbound HeaderFilterStrategy, allowing a message sender to inject Camel control headers ## { #CVE-2026-46456 }

CVE-2026-46456 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46456) [\[CVE json\]](./CVE-2026-46456.cve.json) [\[OSV json\]](./CVE-2026-46456.osv.json)



_Last updated: 2026-07-05T12:01:36.500Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel AWS2-SQS Component.<br></p><p>The camel-aws2-sqs component map inbound message attributes into the Camel Exchange through a component-specific HeaderFilterStrategy. Sqs2HeaderFilterStrategy configured only an outbound filter (setOutFilterPattern, which blocks Camel*, breadcrumbId and org.apache.camel.* headers being written to the broker) but did not configure an inbound filter. As a result, when Sqs2Consumer copies each SQS MessageAttribute into the Exchange via HeaderFilterStrategy.applyFilterToExternalHeaders, DefaultHeaderFilterStrategy applied no inbound rule and treated every header name as not filtered - including Camel-internal control headers such as CamelHttpUri, CamelFileName or CamelSqlQuery - copying them unmodified onto the Camel message. Any principal able to send messages to the consumed SQS queue (for example a cross-account sender or a lower-privileged in-account component holding sqs:SendMessage) could therefore set arbitrary Camel control headers that influence the behaviour of downstream producers in the route (for example redirecting an HTTP producer, changing a file name, or overriding a query); the injected headers also persist across internal direct, seda and vm hops. The concrete downstream impact depends on which producers the route uses.<br></p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix adds an inbound HeaderFilterStrategy rule to Sqs2HeaderFilterStrategy that filters the Camel header namespace case-insensitively on inbound mapping, so sender-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from inbound messages before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), and restrict who may send to the consumed SQS queue by applying least-privilege sqs:SendMessage permissions on the queue resource policy.</p>

### References
* https://camel.apache.org/security/CVE-2026-46456.html


### Credits
* Yu Bao from Paypal (finder)


## Camel-Keycloak: The access-token validity window is not verified because the IS_ACTIVE check is missing from the TokenVerifier, allowing expired tokens to be accepted ## { #CVE-2026-46455 }

CVE-2026-46455 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46455) [\[CVE json\]](./CVE-2026-46455.cve.json) [\[OSV json\]](./CVE-2026-46455.osv.json)



_Last updated: 2026-07-05T12:02:14.819Z_

### Affected

* Apache Camel from 4.18.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Insufficient Session Expiration vulnerability in Apache Camel Keycloak Component.</p>The camel-keycloak security helper KeycloakSecurityHelper.parseAndVerifyAccessToken builds a Keycloak TokenVerifier using withChecks(...) with only the subject-exists check and the realm-URL (issuer) check. Keycloak's TokenVerifier.withChecks(...) appends to an initially empty check list - the upstream default checks are installed only when withDefaultChecks() is called - so the built-in IS_ACTIVE predicate, which validates the token's exp (expiration) and nbf (not-before) claims, is never applied. As a result the helper verifies the token signature, subject and issuer but does not enforce the token's validity window: an access token that is expired, or not yet valid, is accepted as valid. Routes that rely on this helper to authenticate inbound requests therefore accept access tokens that are outside their intended lifetime.<br><p>This issue affects Apache Camel: from 4.18.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix makes KeycloakSecurityHelper.parseAndVerifyAccessToken include the TokenVerifier.IS_ACTIVE check so that expired or not-yet-valid access tokens are rejected, aligning the helper with Keycloak's default check set. For deployments that cannot upgrade immediately, enforce token expiration outside the helper - for example validate the access token's exp/nbf claims in the route before trusting it, keep Keycloak access-token lifetimes short, and ensure any upstream gateway or resource server also validates the token validity window.</p>

### References
* https://camel.apache.org/security/CVE-2026-46455.html


### Credits
* Yu Bao from Paypal (finder)
* Andrea Cosentino from Apache Software Foundation (finder)


## Camel-Cometd: Inbound Bayeux message headers are mapped into the Exchange without a HeaderFilterStrategy, allowing unauthenticated clients to inject Camel control headers ## { #CVE-2026-46454 }

CVE-2026-46454 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46454) [\[CVE json\]](./CVE-2026-46454.cve.json) [\[OSV json\]](./CVE-2026-46454.osv.json)



_Last updated: 2026-07-05T12:02:45.108Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation vulnerability in Apache Camel Cometd Component.</p>The camel-cometd component maps inbound Bayeux (CometD) message headers into the Camel Exchange without applying a HeaderFilterStrategy. CometdBinding.populateExchangeFromMessage copies the entire ext.CamelHeaders map supplied by the CometD client directly onto the Camel message (message.setHeaders), so any header name - including Camel-internal control headers such as CamelHttpUri, CamelFileName or CamelJmsDestinationName - is accepted unmodified. Because a CometdComponent installs no Bayeux SecurityPolicy by default, any client that can complete the Bayeux handshake against the CometD endpoint can publish such a message without authentication. An attacker can therefore inject arbitrary Camel control headers that influence the behaviour of downstream producers in the route (for example redirecting an HTTP producer, changing a file name, or overriding a JMS destination); the injected headers also persist across internal direct, seda and vm hops. The concrete downstream impact depends on which producers the route uses.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix implements a HeaderFilterStrategy in the camel-cometd binding (a long-standing TODO in the code) that filters the Camel header namespace case-insensitively on inbound mapping, so client-supplied Camel* / camel* headers are no longer copied into the Exchange. For deployments that cannot upgrade immediately, strip the Camel control headers from inbound CometD messages before they reach any downstream producer (for example removeHeaders('Camel*') and removeHeaders('camel*') at the start of the route), and install an explicit Bayeux SecurityPolicy on the CometdComponent so that only authenticated clients can publish.</p>

### References
* https://camel.apache.org/security/CVE-2026-46454.html


### Credits
* Yu Bao from Paypal (finder)


## Camel-Elasticsearch-Rest-Client: Exchange header constants without the Camel prefix bypass inbound HTTP header filtering, allowing untrusted clients to override the Elasticsearch query and operation ## { #CVE-2026-46453 }

CVE-2026-46453 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-46453) [\[CVE json\]](./CVE-2026-46453.cve.json) [\[OSV json\]](./CVE-2026-46453.osv.json)



_Last updated: 2026-12-14T15:54:59.267Z_

### Affected

* Apache Camel from 4.3.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Improper Input Validation, Authorization Bypass Through User-Controlled Key vulnerability in Apache Camel ElasticSearch Rest Client.</p>The camel-elasticsearch-rest-client component reads several Exchange headers to control its behaviour - SEARCH_QUERY (an advanced query body), OPERATION (which Elasticsearch operation to run), INDEX_NAME, INDEX_SETTINGS and ID. The string values of these header constants, defined in ElasticSearchRestClientConstant, are plain unprefixed names ('SEARCH_QUERY', 'OPERATION', 'INDEX_NAME', 'INDEX_SETTINGS', 'ID') rather than the 'Camel'-prefixed names used by every other Camel component (for example CamelSqlQuery, CamelMongoDbCriteria, CamelCqlQuery). Camel's inbound HTTP header filter, HttpHeaderFilterStrategy, blocks only header names that begin with 'Camel' or 'camel'. Because the Elasticsearch header names do not carry that prefix, they pass through the inbound filter unchanged. When a Camel route exposes an HTTP entry point (for example platform-http) in front of an elasticsearch-rest-client producer, an untrusted HTTP client can set these headers directly on its request and override the query and operation that the route author configured: reading every document in the index (SEARCH_QUERY with a match_all query), deleting documents (OPERATION set to Delete together with ID), or exfiltrating selected fields. No credentials are required and the producer reads the headers unconditionally.<br><p>This issue affects Apache Camel: from 4.3.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix renames the camel-elasticsearch-rest-client Exchange header constant string values (ID, SEARCH_QUERY, INDEX_SETTINGS, INDEX_NAME, OPERATION) to carry the Camel prefix (CamelElasticsearchId, CamelElasticsearchSearchQuery, CamelElasticsearchIndexSettings, CamelElasticsearchIndexName, CamelElasticsearchOperation) so that they are blocked by the inbound HttpHeaderFilterStrategy; the Java field names are unchanged. For deployments that cannot upgrade immediately, strip the affected headers from untrusted inbound messages before they reach the producer (for example removeHeader('SEARCH_QUERY'), removeHeader('OPERATION'), removeHeader('INDEX_NAME'), removeHeader('INDEX_SETTINGS') and removeHeader('ID') in front of the elasticsearch-rest-client endpoint), or apply a custom HeaderFilterStrategy that blocks these names.</p>

### References
* https://camel.apache.org/security/CVE-2026-46453.html


### Credits
* Yu Bao from Paypal (finder)


## Camel K Cross-Namespace Build Deputy Attack ## { #CVE-2026-45760 }

CVE-2026-45760 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-45760) [\[CVE json\]](./CVE-2026-45760.cve.json) [\[OSV json\]](./CVE-2026-45760.osv.json)



_Last updated: 2026-05-21T11:43:39.236Z_

### Affected

* Apache Camel K from 2.0.0 before 2.8.1
* Apache Camel K from 2.9.0 before 2.9.2
* Apache Camel K from 2.10.0 before 2.10.1


### Description

<p>(Externally Controlled Reference to a Resource in Another Sphere), (Authorization Bypass Through User-Controlled Key) vulnerability in Apache Camel K. Authorized users in a Kubernetes namespace can create a Build resource, controlling the Pod generation in a namespace of their choice, including the operator namespace.</p><p>This issue affects Apache Camel K: from 2.0.0 before 2.8.1, from 2.9.0 before 2.9.2, from 2.10.0 before 2.10.1.</p><p>Users are recommended to upgrade to version 2.10.1 (or 2.8.1 or 2.9.2), which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-45760.html


### Credits
* @j311yl0v3u (2439839508@qq.com) (finder)
* @b0b0haha (603571786@qq.com) (finder)


## Camel-PQC: The AWS Secrets Manager key-lifecycle manager deserializes persisted key metadata with java.io.ObjectInputStream and no ObjectInputFilter ## { #CVE-2026-43867 }

CVE-2026-43867 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43867) [\[CVE json\]](./CVE-2026-43867.cve.json) [\[OSV json\]](./CVE-2026-43867.osv.json)



_Last updated: 2026-07-06T08:15:07.227Z_

### Affected

* Apache Camel from 4.18.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel PQC Component.</p><span style="background-color: rgb(255, 255, 255);">The camel-pqc component persists post-quantum key metadata (KeyMetadata) through pluggable KeyLifecycleManager implementations. AwsSecretsManagerKeyLifecycleManager.deserializeMetadata() reads that metadata back from the configured AWS Secrets Manager secret by Base64-decoding the stored value and deserializing it with a raw java.io.ObjectInputStream.readObject() and no ObjectInputFilter or class allow-list; the cast to KeyMetadata happens only after readObject() returns, so any readObject() side effects in a crafted object run before the type check. A principal who can write to the AWS Secrets Manager secret that holds this metadata (requiring secretsmanager:PutSecretValue on that secret) could store a crafted serialized object that is deserialized during normal key-lifecycle operations, potentially leading to code execution in the context of the application that manages the keys. This is the same underlying defect, in the same code path and remediated by the same fix, as CVE-2026-46590, which was reported independently and additionally covers the HashiCorp Vault and file-based sibling managers; both are incomplete-remediation follow-ons to CVE-2026-40048 (CAMEL-23200).</span><br><p>This issue affects Apache Camel: from 4.18.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p><span style="background-color: rgb(255, 255, 255);">Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.18.x LTS releases stream, then they are suggested to upgrade to 4.18.3. For deployments that cannot upgrade immediately, restrict write access to the AWS Secrets Manager secret that holds the camel-pqc key metadata so that only the application’s own identity holds secretsmanager:PutSecretValue on it (least-privilege IAM), and keep the PQC key material in a secret separate from any data that less-trusted principals can write.</span></p>

### References
* https://camel.apache.org/security/CVE-2026-43867.html


### Credits
* Venkatraman Kumar from Securin (finder)
* Andrea Cosentino (remediation developer)


## Camel JMS - CVE-2026-40860 fix bypass via DefaultExchangeHolder ## { #CVE-2026-43866 }

CVE-2026-43866 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43866) [\[CVE json\]](./CVE-2026-43866.cve.json) [\[OSV json\]](./CVE-2026-43866.osv.json)



_Last updated: 2026-07-06T07:24:17.611Z_

### Affected

* Apache Camel from 3.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0
* Apache Camel from 3.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel, Apache Camel JMS component.</p><span style="background-color: rgb(255, 255, 255);">JmsBinding.extractBodyFromJms() in camel-jms - and the equivalent JmsBinding in camel-sjms - deserializes the payload of an incoming JMS ObjectMessage via jakarta.jms.ObjectMessage.getObject() whenever the mapJmsMessage option is enabled (the default) and Camel acts as a JMS consumer. The CVE-2026-40860 hardening added a post-deserialization class check that rejects classes outside the default allow-list java.**;javax.**;org.apache.camel.**;!*. However org.apache.camel.support.DefaultExchangeHolder itself lives in the allow-listed org.apache.camel.** namespace, so an ObjectMessage whose top-level object is a DefaultExchangeHolder passes the check. The receiving side then calls DefaultExchangeHolder.unmarshal() on it without requiring the transferExchange option to be enabled - an asymmetric trust boundary, since the sending side gates ObjectMessage and transferExchange handling but the receiving side did not - writing every non-null field of the holder into the Exchange: the message body, the IN and OUT headers, the exchange properties, the variables, the exchange id and the exception. An attacker who can publish an ObjectMessage to a queue or topic consumed by an affected Camel application can therefore inject arbitrary Exchange state using only universally-trusted java.lang and java.util types, with no deserialization gadget chain required, to manipulate routing and headers, exchange properties and error handling. The same handling applies to camel-sjms and camel-sjms2, and to the JMS-family components built on JmsComponent and JmsBinding: camel-amqp, camel-activemq and camel-activemq6. This is a bypass of the CVE-2026-40860 fix rather than a flaw in it.</span><br><p>This issue affects Apache Camel: from 3.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0; Apache Camel: from 3.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><span style="background-color: rgb(255, 255, 255);">Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, JMS ObjectMessage handling is disabled by default in camel-jms, camel-sjms and the JMS-family components (a new objectMessageEnabled option defaults to false at the component and endpoint level), so an incoming ObjectMessage - including a DefaultExchangeHolder payload - is no longer deserialized unless the option is explicitly enabled; only set objectMessageEnabled=true when the consumed JMS destination is fed exclusively by trusted producers. For deployments that cannot upgrade immediately, restrict publish access to the queues and topics consumed by Camel to trusted producers via JMS broker authorization, and do not expose JMS consumers that map ObjectMessage bodies to untrusted networks; a JMS-provider deserialization allow-list does not mitigate this specific bypass because the crafted payload uses only universally-trusted classes.</span><br>

### References
* https://camel.apache.org/security/CVE-2026-43866.html


### Credits
* gaorenyusi (finder)
* Andrea Cosentino (remediation developer)


## Camel-Hazelcast: Unsafe Java deserialization in default-configured managed Hazelcast instances enables remote code execution ## { #CVE-2026-43865 }

CVE-2026-43865 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43865) [\[CVE json\]](./CVE-2026-43865.cve.json) [\[OSV json\]](./CVE-2026-43865.osv.json)



_Last updated: 2026-07-05T12:04:39.086Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel Hazelcast component.</p>The camel-hazelcast component creates and manages Hazelcast instances using a default configuration that applies no Java deserialization filter. When Camel builds the Hazelcast Config itself - that is, when no user-supplied HazelcastInstance, hazelcastConfigUri, or referenced Config bean is provided - neither Hazelcast's JavaSerializationFilterConfig nor a Camel-side ObjectInputFilter is configured, so objects received over the Hazelcast cluster protocol are deserialized inside Hazelcast's own serialization layer (ObjectInputStream.readObject) before Camel ever processes them. An attacker who can join or otherwise reach the Hazelcast cluster can publish a crafted serialized Java object that is then deserialized on every Camel node, resulting in remote code execution. The exposure is present by default and requires no opt-in endpoint configuration: any route using a hazelcast consumer (hazelcast-topic, hazelcast-queue, hazelcast-seda, hazelcast-map, hazelcast-multimap, hazelcast-replicatedmap, hazelcast-list, hazelcast-set), as well as the HazelcastAggregationRepository and HazelcastIdempotentRepository, is affected whenever the managed instance is created from Camel's default configuration.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to version 4.21.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. The fix makes Camel apply a default Hazelcast JavaSerializationFilterConfig (whitelisting the java., javax. and org.apache.camel. class-name prefixes and blacklisting java.net.) to instances it creates from its own default configuration, while leaving any user-supplied Config or HazelcastInstance untouched. For deployments that cannot upgrade immediately, configure a deserialization filter on the Hazelcast instance (Hazelcast JavaSerializationFilterConfig, or the JVM-wide system property -Djdk.serialFilter=!java.net.**;java.**;javax.**;org.apache.camel.**;!*) and enable Hazelcast cluster authentication and TLS to restrict who can reach the cluster.</p>

### References
* https://camel.apache.org/security/CVE-2026-43865.html


### Credits
* gaorenyusi (finder)


## Permissive default ObjectInputFilter pattern admits java.net.** and enables DNS-based information disclosure ## { #CVE-2026-42527 }

CVE-2026-42527 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42527) [\[CVE json\]](./CVE-2026-42527.cve.json) [\[OSV json\]](./CVE-2026-42527.osv.json)



_Last updated: 2026-07-05T12:05:31.946Z_

### Affected

* Apache Camel from 4.14.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.21.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel.</p>The default ObjectInputFilter pattern shipped with several Apache Camel components for defense-in-depth deserialization filtering ('java.**;javax.**;org.apache.camel.**;!*', or the no-'javax.**' variant in the aggregation-repository components) uses a recursive 'java.**' glob that admits classes whose hashCode/equals/readObject methods perform network I/O, notably java.net.URL and java.net.InetAddress. When an attacker can deliver a Java-serialized payload to an affected Camel consumer, deserialization of a HashMap (or any collection that calls hashCode on its elements) containing java.net.URL keys causes the JVM to issue DNS queries to the attacker-supplied host during the deserialization side-effect. The class-level filter check passes because the resulting object's class (HashMap) is allow-listed; the DNS query is observable on an attacker-controlled DNS server, providing an out-of-band side channel. The exposure is highest on the camel-jms family because JmsBinding.extractBodyFromJms invokes ObjectMessage.getObject() unconditionally when mapJmsMessage=true (default). Affected components: camel-jms, camel-sjms, camel-amqp, camel-mina, camel-netty, camel-netty-http, camel-vertx-http, camel-infinispan, and the aggregation repository components camel-leveldb, camel-cassandraql, camel-consul, camel-sql (JDBC aggregation repository).<br><p>This issue affects Apache Camel: from 4.14.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.21.0.</p><p>Users are recommended to upgrade to a version that contains the CAMEL-23372 fix once available: 4.21.0 for the 4.21.x line, 4.18.3 for the 4.18.x line, and 4.14.8 for the 4.14.x line. For deployments that cannot upgrade immediately, configure a JMS-provider-side allow-list (Apache ActiveMQ Artemis 'deserializationAllowList' / 'deserializationDenyList', Apache ActiveMQ Classic 'org.apache.activemq.SERIALIZABLE_PACKAGES') as the primary mitigation, and/or override the in-code default via the endpoint-level 'deserializationFilter' option or the JVM-wide '-Djdk.serialFilter' system property with an explicit deny: '!java.net.**;java.**;javax.**;org.apache.camel.**;!*' (or '!java.net.**;java.**;org.apache.camel.**;!*' for the aggregation-repository components, which do not include javax.**).</p>

### References
* https://camel.apache.org/security/CVE-2026-42527.html


### Credits
* Venkatraman Kumar from Securin (finder)
* Yu Bao from Paypal (finder)


## Unsafe Deserialization of JMS ObjectMessage in camel-jms, camel-sjms, camel-sjms2 and camel-amqp ## { #CVE-2026-40860 }

CVE-2026-40860 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40860) [\[CVE json\]](./CVE-2026-40860.cve.json) [\[OSV json\]](./CVE-2026-40860.osv.json)



_Last updated: 2026-04-27T08:03:17.126Z_

### Affected

* Apache Camel from 3.0.0 before 4.14.7
* Apache Camel from 4.15.0 before 4.18.2
* Apache Camel from 4.19.0 before 4.20.0


### Description

<p>JmsBinding.extractBodyFromJms() in camel-jms, and the equivalent JmsBinding class in camel-sjms, deserialized the payload of incoming JMS ObjectMessage values via javax.jms.ObjectMessage.getObject() without applying any ObjectInputFilter, class allowlist or class denylist. Because this code path is reached whenever the mapJmsMessage option is enabled (the default) and Camel acts as a JMS consumer, an attacker able to publish a crafted ObjectMessage to a queue or topic consumed by a Camel application could achieve remote code execution when a deserialization gadget chain was present on the classpath. The same handling was reached transitively through camel-sjms2 (whose Sjms2Endpoint extends SjmsEndpoint) and through camel-amqp (whose AMQPJmsBinding extends JmsBinding), and by other JMS-family components built on JmsComponent such as camel-activemq and camel-activemq6.</p><p>This issue affects Apache Camel: from 3.0.0 before 4.14.7, from 4.15.0 before 4.18.2, from 4.19.0 before 4.20.0.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.7. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.2.</p>

### References
* https://camel.apache.org/security/CVE-2026-40860.html


### Credits
* Venkatraman Kumar from Securin (finder)


## Camel-Vertx-Http: Unsafe Java deserialization of HTTP response bodies via a raw ObjectInputStream when transferException is enabled ## { #CVE-2026-40859 }

CVE-2026-40859 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40859) [\[CVE json\]](./CVE-2026-40859.cve.json) [\[OSV json\]](./CVE-2026-40859.osv.json)



_Last updated: 2026-07-05T12:06:34.457Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.8
* Apache Camel from 4.15.0 before 4.18.3
* Apache Camel from 4.19.0 before 4.20.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel.</p>The camel-vertx-http component deserializes HTTP response bodies carrying the Content-Type application/x-java-serialized-object using a raw java.io.ObjectInputStream, without applying any ObjectInputFilter (VertxHttpHelper.deserializeJavaObjectFromStream) This deserialization path is reached only when the producer endpoint is configured with transferException=true (or the component-level allowJavaSerializedObject=true) and throwExceptionOnFailure is left at its default value of true; in that case a backend HTTP response with a 5xx status and the application/x-java-serialized-object content type has its body deserialized with no class restrictions. An attacker who controls the backend the Camel producer talks to - through a man-in-the-middle position on an unencrypted (plain HTTP) connection, or by compromising the backend service - can return a crafted serialized Java object and, if a suitable gadget chain is present on the classpath, achieve remote code execution on the Camel application host. The path is not reachable in the default configuration, where transferException is false.<br><p>This issue affects Apache Camel: from 4.0.0 before 4.14.8, from 4.15.0 before 4.18.3, from 4.19.0 before 4.20.0.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.8. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.3. After upgrading, the deserialization performed by both helper utilities is constrained by a default ObjectInputFilter (allow-list java.**;javax.**;org.apache.camel.**;!*), which can be customised through the new deserializationFilter endpoint option or the JVM-wide -Djdk.serialFilter system property. For deployments that cannot upgrade immediately: do not enable transferException=true (or allowJavaSerializedObject=true) on producers that talk to untrusted or network-reachable backends; ensure producer connections use TLS (https) so that a response cannot be substituted by a man-in-the-middle; and, where the option is required, set an explicit -Djdk.serialFilter allow-list (for example java.**;org.apache.camel.**;!*) to constrain deserialization.</p>

### References
* https://camel.apache.org/security/CVE-2026-40859.html


### Credits
* Venkatraman Kumar from Securin (finder)


## Camel-Infinispan: Unsafe Deserialization in Remote Aggregation Repository ## { #CVE-2026-40858 }

CVE-2026-40858 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40858) [\[CVE json\]](./CVE-2026-40858.cve.json) [\[OSV json\]](./CVE-2026-40858.osv.json)



_Last updated: 2026-04-27T09:38:53.977Z_

### Affected

* Apache Camel from 4.0.0 before 4.14.7
* Apache Camel from 4.15.0 before 4.18.2
* Apache Camel from 4.19.0 before 4.20.0


### Description

<p>The camel-infinispan component's ProtoStream-based remote aggregation repository deserializes data read from a remote Infinispan cache using java.io.ObjectInputStream without applying any ObjectInputFilter. An attacker who can write to the Infinispan cache used by a Camel application can inject a crafted serialized Java object that, when read during normal aggregation repository operations such as get or recover, results in arbitrary code execution in the context of the application.</p><p>This issue affects Apache Camel: from 4.0.0 before 4.14.7, from 4.15.0 before 4.18.2, from 4.19.0 before 4.20.0.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.7. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.2.</p><p>The JIRA ticket: <a target="_blank" rel="nofollow" href="https://issues.apache.org/jira/browse/CAMEL-23322">https://issues.apache.org/jira/browse/CAMEL-23322</a> refers to the various commits that resolved the issue, and have more details. This issue follows the same class of vulnerability previously addressed in CVE-2024-22369, CVE-2024-23114 and CVE-2026-25747.<br></p>

### References
* https://camel.apache.org/security/CVE-2026-40858.html


### Credits
* Feng Ning from Innora Pte. Ltd. (finder)


## Unsafe Deserialization in MinaConverter.toObjectInput() via TCP/UDP ## { #CVE-2026-40473 }

CVE-2026-40473 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40473) [\[CVE json\]](./CVE-2026-40473.cve.json) [\[OSV json\]](./CVE-2026-40473.osv.json)



_Last updated: 2026-04-27T07:51:56.460Z_

### Affected

* Apache Camel Mina from 3.0.0 before 4.14.6
* Apache Camel Mina from 4.15.0 before 4.18.2
* Apache Camel Mina from 4.19.0 before 4.20.0


### Description

<p>The camel-mina component's MinaConverter.toObjectInput(IoBuffer) type converter wraps an IoBuffer in a java.io.ObjectInputStream without applying any ObjectInputFilter or class-loading restrictions. When a Camel route uses camel-mina as a TCP or UDP consumer and requests conversion to ObjectInput (for example via getBody(ObjectInput.class) or @Body ObjectInput), an attacker sending a crafted serialized Java object over the network to the MINA consumer port can trigger arbitrary code execution in the context of the application during readObject().</p><p>This issue affects Apache Camel: from 3.0.0 before 4.14.6, from 4.15.0 before 4.18.2, from 4.19.0 before 4.20.0.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.6. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.2.</p>

### References
* https://camel.apache.org/security/CVE-2026-40473.html


### Credits
* Venkatraman Kumar from Securin (finder)


## Incomplete fix for CVE-2025-27636 in non-HTTP HeaderFilterStrategies (camel-jms, camel-sjms, camel-coap, camel-google-pubsub) allows case-variant header injection ## { #CVE-2026-40453 }

CVE-2026-40453 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40453) [\[CVE json\]](./CVE-2026-40453.cve.json) [\[OSV json\]](./CVE-2026-40453.osv.json)



_Last updated: 2026-04-27T08:23:18.588Z_

### Affected

* Apache Camel JMS from 3.0.0 before 4.14.6
* Apache Camel JMS from 4.15.0 before 4.18.2
* Apache Camel JMS from 4.19.0 before 4.20.0
* Apache Camel CoAP from 3.0.0 before 4.14.6
* Apache Camel CoAP from 4.15.0 before 4.18.2
* Apache Camel CoAP from 4.19.0 before 4.20.0
* Apache Camel Google PubSub from 3.0.0 before 4.14.6
* Apache Camel Google PubSub from 4.15.0 before 4.18.2
* Apache Camel Google PubSub from 4.19.0 before 4.20.0


### Description

<p>The fix for CVE-2025-27636 added setLowerCase(true) to HttpHeaderFilterStrategy so that case-variant header names such as 'CAmelExecCommandExecutable' are filtered out alongside 'CamelExecCommandExecutable'. The same setLowerCase(true) call was not applied to five non-HTTP HeaderFilterStrategy implementations: JmsHeaderFilterStrategy and ClassicJmsHeaderFilterStrategy in camel-jms, SjmsHeaderFilterStrategy in camel-sjms, CoAPHeaderFilterStrategy in camel-coap, and GooglePubsubHeaderFilterStrategy in camel-google-pubsub. Because those strategies use case-sensitive String.startsWith('Camel'/'camel') filtering while the Camel Exchange stores headers in a case-insensitive map, an attacker with JMS (or equivalent) producer access to the broker consumed by a Camel route can inject case-variant Camel internal headers, which are then resolved by downstream components such as camel-exec and camel-file using their canonical casing. This enables remote code execution and arbitrary file write on routes that forward JMS messages to header-driven components.</p><p>This issue affects Apache Camel: from 3.0.0 before 4.14.6, from 4.15.0 before 4.18.2, from 4.19.0 before 4.20.0.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.6. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.2.</p>

### References
* https://camel.apache.org/security/CVE-2026-40453.html


### Credits
* Saroj Khadka (finder)


## Unsafe Deserialization from FileBasedKeyLifecycleManager ## { #CVE-2026-40048 }

CVE-2026-40048 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40048) [\[CVE json\]](./CVE-2026-40048.cve.json) [\[OSV json\]](./CVE-2026-40048.osv.json)



_Last updated: 2026-04-27T07:53:48.505Z_

### Affected

* Apache Camel PQC from 4.19.0 before 4.20.0
* Apache Camel PQC from 4.18.0 before 4.18.2


### Description

<p>The Camel-PQC FileBasedKeyLifecycleManager class deserializes the contents of `&lt;keyId&gt;.key` files in the configured key directory using java.io.ObjectInputStream without applying any ObjectInputFilter or class-loading restrictions. The cast to `java.security.KeyPair` is evaluated only after `readObject()` has already returned, so any `readObject()` side effects in the deserialized object run before the type check. An attacker who can write to the key directory used by a Camel application — for example through a path traversal into the directory, misconfigured filesystem permissions on the volume where keys are stored, a compromised key provisioning pipeline, or a symlink attack — can place a crafted serialized Java object that, when deserialized during normal key lifecycle operations, results in arbitrary code execution in the context of the application.</p><p>This issue affects Apache Camel: from 4.19.0 before 4.20.0, from 4.18.0 before 4.18.2.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue by replacing java.io.ObjectInputStream-based key and metadata storage with standard PKCS#8 (private key) / X.509 SubjectPublicKeyInfo (public key) Base64 JSON encoding. For users on the 4.18.x LTS releases stream, upgrade to 4.18.2.</p>

### References
* https://camel.apache.org/security/CVE-2026-40048.html


### Credits
* Andrea Cosentino from ASF (finder)
* Venkatraman Kumar from Securin (finder)


## Camel-Docling: Insufficient validation of custom CLI arguments enables argument injection and path traversal in DoclingProducer ## { #CVE-2026-40047 }

CVE-2026-40047 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40047) [\[CVE json\]](./CVE-2026-40047.cve.json) [\[OSV json\]](./CVE-2026-40047.osv.json)



_Last updated: 2026-07-05T12:07:12.860Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.3


### Description

<p>Improper Neutralization of Argument Delimiters in a Command ('Argument Injection') vulnerability in Apache Camel Docling component.</p>The camel-docling component invokes the external `docling` command-line tool by assembling an argument list in DoclingProducer and executing it through java.lang.ProcessBuilder. Custom CLI arguments supplied through the `CamelDoclingCustomArguments` exchange header (a List&lt;String&gt;) were appended to that argument list with insufficient validation: the original implementation relied on a denylist of disallowed flags and only rejected path values that contained a literal `../` sequence. As a result, a Camel route that forwards externally-influenced data into the `CamelDoclingCustomArguments` header (or into the path-bearing headers used to build the invocation) could cause the producer to pass unrecognized or unintended `docling` CLI flags to the subprocess, and could supply path-like argument values that resolved outside the intended directory through traversal sequences not caught by the literal `../` check. Because Camel itself builds the `docling` invocation from these values, the component is responsible for constraining them, and the weak validation allowed CLI-argument injection and directory traversal in the arguments passed to the external tool. The invocation uses the list-based form of ProcessBuilder, so a shell does not interpret the argument values; OS command injection through shell metacharacters was not possible, and the metacharacter rejection added by the fix is defense-in-depth.<br><p>This issue affects Apache Camel: from 4.15.0 before 4.18.3.</p><p>Users are recommended to upgrade to a release that contains the CAMEL-23212 fix. On the mainline the fix is included from Apache Camel 4.19.0 (and later releases such as 4.20.0). For users on the 4.18.x LTS releases stream, upgrade to 4.18.3. The fix replaces the denylist with a strict allowlist of recognized `docling` CLI flags (rejecting any unrecognized flag, and rejecting producer-managed flags such as the output-directory flags), defensively rejects shell metacharacters in argument values, and normalizes path-like values with Path.normalize() before validating them so that traversal sequences which bypass a literal `../` check are detected. As defence in depth, route authors should avoid mapping untrusted message content into the `CamelDoclingCustomArguments` header and the path-bearing headers, and should strip Camel-internal headers from messages that arrive from untrusted producers.</p>

### References
* https://camel.apache.org/security/CVE-2026-40047.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Authentication Bypass on Non-Root Context Paths in camel main runtime ## { #CVE-2026-40022 }

CVE-2026-40022 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40022) [\[CVE json\]](./CVE-2026-40022.cve.json) [\[OSV json\]](./CVE-2026-40022.osv.json)



_Last updated: 2026-04-27T09:40:26.613Z_

### Affected

* Apache Camel Platform HTTP Main from 4.14.1 before 4.14.6
* Apache Camel Platform HTTP Main from 4.18.0 before 4.18.2


### Description

<p>When authentication is enabled on the Apache Camel embedded HTTP server or embedded management server (camel-platform-http-main) and a non-root context path such as /api or /admin is configured via camel.server.path or camel.management.path, the BasicAuthenticationConfigurer and JWTAuthenticationConfigurer classes derive the authentication path from properties.getPath() when camel.server.authenticationPath / camel.management.authenticationPath is not explicitly set. Combined with the Vert.x sub-router mounting model - the sub-router is mounted at _path_* and the authentication handler is registered inside the sub-router at the resolved path - this causes the authentication handler to match only the exact configured context path, not its subpaths. Unauthenticated requests to subpaths such as /api/_route_ or /admin/observe/info therefore reach protected business routes and management endpoints without being challenged for credentials. The /observe/info endpoint can disclose runtime metadata such as the user, working directory, home directory, process ID, JVM and operating system information.</p><p>This issue affects Apache Camel: from 4.14.1 before 4.14.6, from 4.18.0 before 4.18.2.</p><p>Users are recommended to upgrade to version 4.20.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, they are suggested to upgrade to 4.14.6. If users are on the 4.18.x LTS releases stream, they are suggested to upgrade to 4.18.2.</p>

### References
* https://camel.apache.org/security/CVE-2026-40022.html


### Credits
* Jihang Yu (finder)


## Inbound Header Filter Missing in MailHeaderFilterStrategy Allows Remote Code Execution via MIME Header Injection (CVE-2025-30177 Variant) ## { #CVE-2026-33454 }

CVE-2026-33454 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33454) [\[CVE json\]](./CVE-2026-33454.cve.json) [\[OSV json\]](./CVE-2026-33454.osv.json)



_Last updated: 2026-04-27T09:42:29.897Z_

### Affected

* Apache Camel from 3.0.0 before 4.14.6
* Apache Camel from 4.15.0 before 4.18.1


### Description

<p>The Camel-Mail component is vulnerable to Camel message header injection. The custom header filter strategy used by the component (MailHeaderFilterStrategy) only filters the 'out' direction via setOutFilterStartsWith, while it does not configure the 'in' direction via setInFilterStartsWith. As a result, when a Camel application consumes mail through camel-mail (for example via from(\"imap://...\") or from(\"pop3://...\")) the inbound filter check is skipped and Camel-prefixed MIME headers are mapped unfiltered into the Exchange. An attacker who can deliver an email to a mailbox monitored by such a consumer can inject Camel-specific headers that, for some Camel components downstream of the mail consumer (such as camel-bean, camel-exec, or camel-sql), can alter the behaviour of the route. This is the same pattern that was previously addressed in camel-undertow (CVE-2025-30177) and the broader incoming-header filter (CVE-2025-27636 and CVE-2025-29891).</p><p>This issue affects Apache Camel: from 3.0.0 before 4.14.6, from 4.15.0 before 4.18.1.</p><p>Users are recommended to upgrade to version 4.19.0, which fixes the issue. If users are on the 4.18.x LTS releases stream, then they are suggested to upgrade to 4.18.1. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.6.</p>

### References
* https://camel.apache.org/security/CVE-2026-33454.html


### Credits
* Hyunwoo Kim (@v4bel) (finder)


## CoAP URI Query Parameter to Exchange Header Injection in camel-coap Allows Single-Packet Pre-Auth Remote Code Execution ## { #CVE-2026-33453 }

CVE-2026-33453 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-33453) [\[CVE json\]](./CVE-2026-33453.cve.json) [\[OSV json\]](./CVE-2026-33453.osv.json)



_Last updated: 2026-04-27T09:58:44.714Z_

### Affected

* Apache Camel from 4.14.0 through 4.14.5
* Apache Camel from 4.18.0 before 4.18.1
* Apache Camel at 4.19.0


### Description

<p></p><p>Improperly Controlled Modification of Dynamically-Determined Object Attributes vulnerability in Apache Camel Camel-Coap component.</p><p>Apache Camel's camel-coap component is vulnerable to Camel message header injection, leading to remote code execution when routes forward CoAP requests to header-sensitive producers (e.g. camel-exec)</p>The camel-coap component maps incoming CoAP request URI query parameters directly into Camel Exchange In message headers without applying any HeaderFilterStrategy.  &nbsp; <br>Specifically, CamelCoapResource.handleRequest() iterates over OptionSet.getUriQuery() and calls camelExchange.getIn().setHeader(...) for every query parameter. CoAPEndpoint extends DefaultEndpoint rather than DefaultHeaderFilterStrategyEndpoint, and CoAPComponent does not implement HeaderFilterStrategyComponent; the component contains no references to HeaderFilterStrategy at all.<br><br>As a result, an unauthenticated attacker who can send a single CoAP UDP packet to a Camel route consuming from coap:// can inject arbitrary Camel internal headers (those prefixed with Camel*) into the Exchange. When the route delivers the message to a header-sensitive producer such as camel-exec, camel-sql, camel-bean, camel-file, or template components (camel-freemarker, camel-velocity), the injected headers can alter the producer's behavior. In the case of camel-exec, the CamelExecCommandExecutable and CamelExecCommandArgs headers override the executable and arguments configured on the endpoint, resulting in arbitrary OS command execution under the privileges of the Camel process.<br><br>The producer's output is written back to the Exchange body and returned in the CoAP response payload by CamelCoapResource, giving the attacker an interactive RCE channel without any need for out-of-band exfiltration.<br>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  <br>Exploitation prerequisites are minimal: a single unauthenticated UDP datagram to the CoAP port (default 5683). CoAP (RFC 7252) has no built-in authentication, and DTLS is optional and disabled by default. Because the protocol is UDP-based, HTTP-layer WAF/IDS controls do not apply.<br><p>This issue affects Apache Camel: from 4.14.0 through 4.14.5, from 4.18.0 before 4.18.1, 4.19.0.</p><p>Users are recommended to upgrade to version 4.18.1 or 4.19.0, fixing the issue.</p><p></p>

### References
* https://camel.apache.org/security/CVE-2026-33453.html


### Credits
* Hyunwoo Kim (@v4bel) (finder)


## Unsafe Java deserialization in camel-consul ConsulRegistry allows arbitrary code execution via malicious values read from the Consul KV store ## { #CVE-2026-27172 }

CVE-2026-27172 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-27172) [\[CVE json\]](./CVE-2026-27172.cve.json) [\[OSV json\]](./CVE-2026-27172.osv.json)



_Last updated: 2026-04-27T09:59:44.109Z_

### Affected

* Apache Camel from 3.0.0 before 4.14.6
* Apache Camel from 4.15.0 before 4.18.1


### Description

<p>The ConsulRegistry in the camel-consul component (class org.apache.camel.component.consul.ConsulRegistry and its inner ConsulRegistryUtils.deserialize method) read Java-serialized values from the Consul KV store and passed them to ObjectInputStream.readObject() without configuring an ObjectInputFilter. An attacker who can write to the Consul KV store backing a Camel ConsulRegistry instance could inject a malicious serialized Java object that is deserialized the next time Camel performs a lookup against that registry, leading to arbitrary code execution in the Camel process. The issue mirrors the class of vulnerability already addressed for other Camel components in CVE-2024-22369, CVE-2024-23114 and CVE-2026-25747, and was overlooked during the original remediation of those CVEs.</p><p>This issue affects Apache Camel: from 3.0.0 before 4.14.6, from 4.15.0 before 4.18.1.</p><p>Users are recommended to upgrade to version 4.19.0, which fixes the issue. If users are on the 4.14.x LTS releases stream, then they are suggested to upgrade to 4.14.6. If users are on the 4.18.x releases stream, then they are suggested to upgrade to 4.18.1.</p>

### References
* https://camel.apache.org/security/CVE-2026-27172.html


### Credits
* Andrea Cosentino from Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (remediation developer)


## Deserialization of Untrusted Data in Camel LevelDB ## { #CVE-2026-25747 }

CVE-2026-25747 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-25747) [\[CVE json\]](./CVE-2026-25747.cve.json) [\[OSV json\]](./CVE-2026-25747.osv.json)



_Last updated: 2026-04-03T14:58:52.459Z_

### Affected

* Apache Camel LevelDB from 3.0.0 before 4.10.9
* Apache Camel LevelDB from 4.14.0 before 4.14.5
* Apache Camel LevelDB from 4.15.0 before 4.18.0


### Description

<p>Deserialization of Untrusted Data vulnerability in Apache Camel LevelDB component.</p><span style="background-color: rgb(255, 255, 255);">The Camel-LevelDB DefaultLevelDBSerializer class deserializes data read from the LevelDB aggregation repository using java.io.ObjectInputStream without applying any ObjectInputFilter or class-loading restrictions. An attacker who can write to the LevelDB database files used by a Camel application can inject a crafted serialized Java object that, when deserialized during normal aggregation repository operations, results in arbitrary code execution in the context of the application.</span><br><p>This issue affects Apache Camel: from 4.10.0 before 4.10.8, from 4.14.0 before 4.14.5, from 4.15.0 before 4.18.0.</p><p>Users are recommended to upgrade to version 4.18.0, which fixes the issue. For the 4.10.x LTS releases, users are recommended to upgrade to 4.10.9, while for 4.14.x LTS releases, users are recommended to upgrade to 4.14.5</p>

### References
* https://github.com/oscerd/CVE-2026-25747
* https://camel.apache.org/security/CVE-2026-25747.html


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Camel-Keycloak: Cross-Realm Token Acceptance Bypass in KeycloakSecurityPolicy ## { #CVE-2026-23552 }

CVE-2026-23552 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-23552) [\[CVE json\]](./CVE-2026-23552.cve.json) [\[OSV json\]](./CVE-2026-23552.osv.json)



_Last updated: 2026-02-22T15:55:13.482Z_

### Affected

* Apache Camel from 4.15.0 before 4.18.0


### Description

<p>Cross-Realm Token Acceptance Bypass in KeycloakSecurityPolicy Apache Camel Keycloak component.&nbsp;</p><span style="background-color: rgb(255, 255, 255);"><span style="background-color: rgb(255, 255, 255);">The Camel-Keycloak KeycloakSecurityPolicy does not validate the iss (issuer) claim of JWT tokens against the configured realm. A token issued by one Keycloak realm is silently accepted by a policy configured for a completely different realm, breaking tenant isolation.</span></span><br><p>This issue affects Apache Camel: from 4.15.0 before 4.18.0.</p><p>Users are recommended to upgrade to version 4.18.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2026-23552.html
* https://github.com/oscerd/CVE-2026-23552


### Credits
* Andrea Cosentino (finder)
* Andrea Cosentino (remediation developer)


## Cypher injection vulnerability in Camel-Neo4j component ## { #CVE-2025-66169 }

CVE-2025-66169 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-66169) [\[CVE json\]](./CVE-2025-66169.cve.json) [\[OSV json\]](./CVE-2025-66169.osv.json)



_Last updated: 2026-01-14T11:45:34.042Z_

### Affected

* Apache Camel Neo4j from 4.10.0 before 4.10.8
* Apache Camel Neo4j from 4.14.0 before 4.14.3
* Apache Camel Neo4j from 4.15.0 before 4.17.0


### Description

<p>Cypher Injection vulnerability in Apache Camel camel-neo4j component.</p><p>This issue affects Apache Camel: from 4.10.0 before 4.10.8, from 4.14.0 before 4.14.3, from 4.15.0 before 4.17.0</p><p><span style="background-color: rgb(255, 255, 255);">Users are recommended to upgrade to version 4.10.8 for 4.10.x LTS and 4.14.3 for 4.14.x LTS and 4.17.0.</span></p>

### References
* https://camel.apache.org/security/CVE-2025-66169.html


### Credits
* Ya0H4cker (finder)


## Camel-Undertow Message Header Injection via Improper Filtering ## { #CVE-2025-30177 }

CVE-2025-30177 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-30177) [\[CVE json\]](./CVE-2025-30177.cve.json) [\[OSV json\]](./CVE-2025-30177.osv.json)



_Last updated: 2025-04-01T16:32:28.939Z_

### Affected

* Apache Camel from 4.10.0 before 4.10.3
* Apache Camel from 4.8.0 before 4.8.6


### Description

<p>Bypass/Injection vulnerability in Apache Camel in Camel-Undertow component under particular conditions.</p><p>This issue affects Apache Camel: from 4.10.0 before 4.10.3, from 4.8.0 before 4.8.6.</p>Users are recommended to upgrade to version 4.10.3 for 4.10.x LTS and 4.8.6 for 4.8.x LTS.<br><br><div>Camel undertow component is vulnerable to Camel message header injection, in particular the custom header filter strategy used by the component only filter the "out" direction, while it doesn't filter the "in" direction.</div><br>This allows an attacker to include Camel specific headers that for some Camel components can alter the behaviour such as the camel-bean component, or the camel-exec component.<br><br>

### References
* https://camel.apache.org/security/CVE-2025-27636.html
* https://camel.apache.org/security/CVE-2025-29891.html
* https://lists.apache.org/thread/dj79zdgw01j337lr9gvyy4sv8xfyw8py
* https://camel.apache.org/security/CVE-2025-30177.html


### Credits
* Mark Thorson of AT&T (finder)
* Mark Thorson of AT&T (reporter)


## Camel Message Header Injection through request parameters ## { #CVE-2025-29891 }

CVE-2025-29891 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-29891) [\[CVE json\]](./CVE-2025-29891.cve.json) [\[OSV json\]](./CVE-2025-29891.osv.json)



_Last updated: 2025-03-13T08:19:35.754Z_

### Affected

* Apache Camel from 4.10.0 before 4.10.2
* Apache Camel from 4.8.0 before 4.8.5
* Apache Camel from 3.10.0 before 3.22.4


### Description

<p>Bypass/Injection vulnerability in Apache Camel.</p><p>This issue affects Apache Camel: from 4.10.0 before 4.10.2, from 4.8.0 before 4.8.5, from 3.10.0 before 3.22.4.</p><p>Users are recommended to upgrade to version 4.10.2 for 4.10.x LTS, 4.8.5 for 4.8.x LTS and 3.22.4 for 3.x releases.</p><p>This vulnerability is present in Camel's default incoming header filter, that allows an attacker to include Camel specific headers that for some Camel components can alter the behaviours such as the camel-bean component, or the camel-exec component.</p><p>If you have Camel applications that are directly connected to the internet via HTTP, then an attacker&nbsp;<span style="background-color: rgb(255, 255, 255);">could include parameters in the HTTP requests that are sent to the Camel application that get translated into headers.</span>&nbsp;</p><p>The headers could be both provided as request parameters for an HTTP methods invocation or as part of the payload of the HTTP methods invocation.</p><p><span style="background-color: var(--wht);">All the known Camel HTTP component such as camel-servlet, camel-jetty, camel-undertow, camel-platform-http, and camel-netty-http would be vulnerable out of the box.</span></p><span style="background-color: rgb(255, 255, 255);">This CVE is related to the CVE-2025-27636: while they have the same root cause and are fixed with the same fix, CVE-2025-27636 was assumed to only be exploitable if an attacker could add malicious HTTP headers, while we have now determined that it is also exploitable via HTTP parameters. Like in CVE-2025-27636, exploitation is only possible if the Camel route uses particular vulnerable components.</span><p></p>

### References
* https://camel.apache.org/security/CVE-2025-27636.html
* https://camel.apache.org/security/CVE-2025-29891.html


### Credits
* Citi Cyber Security Operations (finder)
* Akamai Security Intelligence Group (SIG) (reporter)
* Mark Thorson of AT&T (finder)
* Mark Thorson of AT&T (reporter)


## Camel Message Header Injection via Improper Filtering ## { #CVE-2025-27636 }

CVE-2025-27636 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2025-27636) [\[CVE json\]](./CVE-2025-27636.cve.json) [\[OSV json\]](./CVE-2025-27636.osv.json)



_Last updated: 2025-03-17T14:20:17.925Z_

### Affected

* Apache Camel from 4.10.0 before 4.10.2
* Apache Camel from 4.8.0 before 4.8.5
* Apache Camel from 3.10.0 before 3.22.4


### Description

<p>Bypass/Injection vulnerability in Apache Camel components under particular conditions.</p><p>This issue affects Apache Camel: from 4.10.0 through &lt;= 4.10.1, from 4.8.0 through &lt;= 4.8.4, from 3.10.0 through &lt;= 3.22.3.</p><p>Users are recommended to upgrade to version 4.10.2 for 4.10.x LTS, 4.8.5 for 4.8.x LTS and 3.22.4 for 3.x releases.</p><div></div><div>This vulnerability is present in Camel's default incoming header filter, that allows an attacker to include Camel specific</div><div>headers that for some Camel components can alter the behaviours such as the camel-bean component, to call another method</div><div>on the bean, than was coded in the application. In the camel-jms component, then a malicious header can be used to send</div><div>the message to another queue (on the same broker) than was coded in the application. This could also be seen by using the camel-exec component</div><div><br></div><div>The attacker would need to inject custom headers, such as HTTP protocols. So if you have Camel applications that are</div><div>directly connected to the internet via HTTP, then an attacker could include malicious HTTP headers in the HTTP requests</div><div>that are send to the Camel application.</div><div><br></div>All the known Camel HTTP component such as camel-servlet, camel-jetty, camel-undertow, camel-platform-http, and camel-netty-http would be vulnerable out of the box.<br><br>In these conditions an attacker could be able to forge a Camel header name and make the bean component invoking other methods in the same bean.<br><br><div>In terms of usage of the default header filter strategy the list of components using that is: <br></div><div><div><ul><li>camel-activemq</li><li>camel-activemq6</li><li>camel-amqp</li><li>camel-aws2-sqs</li><li>camel-azure-servicebus</li><li>camel-cxf-rest</li><li>camel-cxf-soap</li><li>camel-http</li><li>camel-jetty</li><li>camel-jms</li><li>camel-kafka</li><li>camel-knative</li><li>camel-mail</li><li>camel-nats</li><li>camel-netty-http</li><li>camel-platform-http</li><li>camel-rest</li><li>camel-sjms</li><li>camel-spring-rabbitmq</li><li>camel-stomp</li><li>camel-tahu</li><li>camel-undertow</li><li>camel-xmpp</li></ul></div></div><div>The vulnerability arises due to a bug in the default filtering mechanism that only blocks headers starting with "Camel", "camel", or "org.apache.camel.".&nbsp;</div><br><div><span style="background-color: var(--wht);">Mitigation:&nbsp;</span>You can easily work around this in your Camel applications by removing the&nbsp;headers in your Camel routes. There are many ways of doing this, also&nbsp;globally or per route. This means you could use the removeHeaders EIP, to filter out anything like "cAmel, cAMEL" etc, or in general everything not starting with "Camel", "camel" or "org.apache.camel.".&nbsp;<br></div><br>

### References
* https://lists.apache.org/thread/l3zcg3vts88bmc7w8172wkgw610y693z
* https://issues.apache.org/jira/browse/CAMEL-21828
* https://camel.apache.org/security/CVE-2025-27636.html


### Credits
* Mark Thorson (finder)


## Camel-CassandraQL: Unsafe Deserialization from CassandraAggregationRepository ## { #CVE-2024-23114 }

CVE-2024-23114 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-23114) [\[CVE json\]](./CVE-2024-23114.cve.json) [\[OSV json\]](./CVE-2024-23114.osv.json)



_Last updated: 2024-02-20T14:59:36.356Z_

### Affected

* Apache Camel from 3.0.0 before 3.21.4
* Apache Camel from 3.22.0 before 3.22.1
* Apache Camel from 4.0.0 before 4.0.4
* Apache Camel from 4.1.0 before 4.4.0


### Description

Deserialization of Untrusted Data vulnerability in Apache Camel CassandraQL Component AggregationRepository which is vulnerable to unsafe deserialization. Under specific conditions it is possible to deserialize malicious payload.<p>This issue affects Apache Camel: from 3.0.0 before 3.21.4, from 3.22.0 before 3.22.1, from 4.0.0 before 4.0.4, from 4.1.0 before 4.4.0.</p><p>Users are recommended to upgrade to version 4.4.0, which fixes the issue.&nbsp;If users are on the 4.0.x LTS releases stream, then they are suggested to upgrade to 4.0.4. If users are on 3.x, they are suggested to move to 3.21.4 or 3.22.1</p>

### References
* https://camel.apache.org/security/CVE-2024-23114.html


### Credits
* Federico Mariani From Apache Software Foundation (finder)
* Andrea Cosentino from Apache Software Foundation (finder)


## Apache Camel issue on ExchangeCreatedEvent ## { #CVE-2024-22371 }

CVE-2024-22371 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-22371) [\[CVE json\]](./CVE-2024-22371.cve.json)

_Last updated: 2024-02-26T09:22:36.071Z_

### Affected

* Apache Camel from 1.x through 1.6.0 unaffected
* Apache Camel from 3.21.x through 3.21.3
* Apache Camel from 3.22.x through 3.22.0
* Apache Camel from 4.0.x through 4.0.3
* Apache Camel from 4.x through 4.3.0


### Description

Exposure of sensitive data by by crafting a malicious EventFactory and providing a custom ExchangeCreatedEvent that exposes sensitive data. Vulnerability in Apache Camel.<p>This issue affects Apache Camel: from 3.21.X through 3.21.3, from 3.22.X through 3.22.0, from 4.0.X through 4.0.3, from 4.X through 4.3.0.</p><p>Users are recommended to upgrade to version 3.21.4, 3.22.1, 4.0.4 or 4.4.0, which fixes the issue.</p>

### References
* https://camel.apache.org/security/CVE-2024-22371.html


### Credits
* Otavio Rodolfo Piske from the Apache Software Foundation (finder)


## Camel-SQL: Unsafe Deserialization from JDBCAggregationRepository ## { #CVE-2024-22369 }

CVE-2024-22369 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2024-22369) [\[CVE json\]](./CVE-2024-22369.cve.json) [\[OSV json\]](./CVE-2024-22369.osv.json)



_Last updated: 2024-02-20T15:01:05.582Z_

### Affected

* Apache Camel from 3.0.0 before 3.21.4
* Apache Camel from 3.22.0 before 3.22.1
* Apache Camel from 4.0.0 before 4.0.4
* Apache Camel from 4.1.0 before 4.4.0


### Description

Deserialization of Untrusted Data vulnerability in Apache Camel SQL Component<p>This issue affects Apache Camel: from 3.0.0 before 3.21.4, from 3.22.0 before 3.22.1, from 4.0.0 before 4.0.4, from 4.1.0 before 4.4.0.</p><p>Users are recommended to upgrade to version 4.4.0, which fixes the issue. If users are on the 4.0.x LTS releases stream, then they are suggested to upgrade to 4.0.4. If users are on 3.x, they are suggested to move to 3.21.4 or 3.22.1</p>

### References
* https://lists.apache.org/thread/3dko781dy2gy5l3fs48p56fgp429yb0f
* https://camel.apache.org/security/CVE-2024-22369.html


### Credits
* Ziyang Chen from HuaWei Open Source Management Center (finder)
* Pingtao Wei from HuaWei Open Source Management Center (finder)
* Haoran Zhi from HuaWei Open Source Management Center (finder)


## Temporary file information disclosure in Camel-Jira ## { #CVE-2023-34442 }

CVE-2023-34442 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2023-34442) [\[CVE json\]](./CVE-2023-34442.cve.json) [\[OSV json\]](./CVE-2023-34442.osv.json)



_Last updated: 2023-07-10T09:31:01.757Z_

### Affected

* Apache Camel JIRA from 3.x through <=3.14.8
* Apache Camel JIRA from 3.18.x through <=3.18.7
* Apache Camel JIRA from 3.20.x through <= 3.20.5
* Apache Camel JIRA from 4.x through <= 4.0.0-M3


### Description

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Software Foundation Apache Camel.<p>This issue affects Apache Camel: from 3.X through &lt;=3.14.8, from 3.18.X through &lt;=3.18.7, from 3.20.X through &lt;= 3.20.5, from 4.X through &lt;= 4.0.0-M3.</p><span style="background-color: rgb(255, 255, 255);">Users should upgrade to 3.14.9, 3.18.8, 3.20.6 or 3.21.0 and for users on Camel 4.x update to 4.0.0-M1</span><br>

### References
* https://lists.apache.org/thread/x4vy2hhbltb1xrvy1g6m8hpjgj2k7wgh


### Credits
* Jonathan Leitschuh of the Open Source Security Foundation: Project Alpha-Omega (reporter)
